# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Freefall is a voice and screen agent: a Python **brain** plans, and a per-OS **client** captures the screen, reads accessibility, and posts input. macOS client = Swift (`app/`); Windows and Linux clients = Rust (`clients/`). They talk over one WebSocket protocol (`protocol/freefall-protocol.v1.json`).

Remotes: `origin` = `TerminatedProcess/freefall` (owner's copy), `upstream` = `walidboulanouar/freefall` (author). Work lives on `mryan` (tracks `origin/mryan`); `main` is a mirror of `upstream/main`, never commit to it. Never push to `upstream`. Upstream ports outside PRs rather than merging them (CONTRIBUTING.md).

## Commands

```bash
make venv                                   # .venv with -e '.[dev]' (tests only; never touches the installed app's brain)
.venv/bin/python -m pytest                  # all brain tests (offline)
.venv/bin/python -m pytest tests/test_providers.py::test_name   # one test
make test-clients                           # every Rust client test, incl. end-to-end against the real brain + fake model
cargo test --locked --manifest-path clients/Cargo.toml -p freefall-linux   # one crate
make test-protocol                          # schema vs brain, Swift and Rust (Swift part is macOS-only)
make fmt                                    # ruff fix + ruff format + cargo fmt
make ci                                     # the merge gate: lint, schema, python+coverage, rust clippy, swift, security
make demo                                   # dry run with the scripted fake model, no key
make brain                                  # brain on ws://127.0.0.1:8765/v1/session
```

- Swift (`make test-macos`, `app/scripts/test.sh --filter X`) builds on macOS only.
- CI tools are pinned and checksum-verified into `.tools/` by `scripts/ci/tools.sh` (`make tools`). Rust must be the pinned toolchain **1.98.1** from rustup (plus `x86_64-pc-windows-msvc` target for `ci-rust` / `make check-windows`), not a system cargo.
- Coverage floor (`COV_FLOOR` in Makefile) is enforced on macOS only. Raise it when coverage rises, never lower it.
- mypy is report-only (`make ci-types`). Ruff: line length 120, rules in `pyproject.toml`.
- pytest uses `--basetemp .scratch/pytest-tmp` in CI; scratch output goes in `.scratch/`.

## Architecture

Flow: screen stream (change-gated) + voice → **decision model** (fast yes/no: for me? done? risky?) → **planner model** writes one command per line → each line is streamed through the **safety gate** → **executor** posts input → fresh frames return. The command grammar is in README "Command grammar".

`src/freefall/` key packages:
- `cli.py` — entry point (`freefall run|serve|doctor|replay|bench|models|notes|mcp|speech-model`).
- `server/` — WebSocket session server the clients connect to (`freefall serve`); `brain/loop.py` is the planning loop.
- `providers/` — planner model adapters, plain httpx, registered in `providers/__init__.py` (`VENDORS`); key env defaults in `config.py` (`DEFAULT_KEY_ENVS`). Interface: `providers/base.py`.
- `decide/` — decision models implementing `decide/base.py`'s `Decider`; `local.py` is the offline fallback.
- `live/` — Live mode: one realtime multimodal model with `act/find/check/say/task` tools, same gate.
- `safety/` — gate, kill switch (Esc twice), egress/consent. `act/executor.py` is the only path to injected input.
- `capture/`, `audio/`, `act/` — platform seams (Quartz/AX on macOS, Win32 in `act/windows.py`, `_win32.py`).
- `instant.py` — requests matched without a model (scroll, next tab, open X), still through the gate.
- Config: any `Config` field can be set as `FREEFALL_<FIELD>`; keys are read from env at call time, never written to disk.

`clients/` Rust workspace (layout in `clients/MONOREPO.md`): `protocol` (wire types), `core` (session, safety, privacy, fakes), `windows`, `linux`, and the in-progress Rust brain under `brain/` (`pycompat`, `gate`, `lines`).

**Parity rule:** the Rust gate and line parser are checked against fixtures generated from the Python ones (`make test-gate-parity`, `make test-lines-parity`). Safety changes land in Python first; regenerate the fixture, and list cases where Python is now stricter in `clients/brain/gate/tests/pending_rust.json` with the PR number.

**Protocol changes:** edit `protocol/freefall-protocol.v1.json` first, then the brain, then clients; `make test-protocol`.

## Rules (from CONTRIBUTING.md)

1. Tests stay offline: no network, no real screen capture or input. Use `providers/fake.py`, `decide/fake.py`, `httpx.MockTransport`, synthetic frames; client tests use the OS fakes. Local test servers bind loopback only.
2. Dry-run is the default. Anything that injects input goes through `act/executor.py`, the safety gate and the kill switch. Guide mode never acts.
3. No vendor SDKs — providers use httpx directly, set `self.timing`, never put keys in errors.
4. No remote telemetry. Local JSONL under `runs/` only.
5. Pin exact versions for every dependency (Python `==`, Cargo `=x.y.z`, `--locked`), with a reason.
6. Win32 calls stay behind platform checks. A test that can't pass on Windows is skipped **by name** in `tests/conftest.py` with reason and issue, never the whole job.
7. Workflow policy (`make ci-workflows`): no `pull_request_target`, actions pinned by full SHA, read-only token, timeout on every job, no `continue-on-error`.

Adding a provider: `providers/<vendor>.py` with `create(model, config)`, register in `VENDORS`, add key env in `DEFAULT_KEY_ENVS`, add a mocked streaming test in `tests/test_providers.py`. Adding a decider: implement `Decider` in `decide/<name>.py` with `create(spec_rest, config)`, register in `decide/__init__.py`.

Style: Python 3.11+, type hints, small modules, docstrings that say why.
