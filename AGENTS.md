# MoCapGate maintenance and distribution

## Licence and authorship

Read LICENSE and THIRD_PARTY_NOTICES.md. MoCapGate currently remains MIT; native
packaging does not revoke permissions for existing or new MIT-covered versions.
Preserve CYBER Department attribution and third-party notices. GVHMR, SMPL-X and
sample footage retain their own terms. Do not copy MeshGate's proprietary code
or licence restrictions into this repository; MoCapGate has its own licence.

## Local source and public snapshot

The local `codex/local-development` branch contains original implementations.
Do not push it, its history, or source build artifacts to the public origin.
Eight selected modules are listed in native-modules.json. Build them in isolation
with scripts/native_packaging.py and requirements-native.txt. A public snapshot
must contain their exact loaders and matching libraries, not the implementations.
Never commit generated C, compiler work directories, debug symbols, credentials
or licensed body models. Keep verified backups outside the public repository.

The build requires CPython 3.12.13. Native artifacts are specific to OS,
architecture and Python ABI. Distributed native Studio must use its bundled
interpreter. Workers for Blender, MediaPipe, GVHMR and SMPL-X remain portable
source where required by their independent runtimes; Colab embeds only the
explicitly retained conversion modules. Do not compile these integrations without
checking their actual interpreters and subprocess entry points.

Test unpacked packages, not only the source checkout. A successful macOS ARM64
build does not establish Windows, Intel macOS or Linux compatibility. Do not
publish a target before its tests pass. History rewrites, remote force pushes,
tag deletion and release replacement require explicit user authorisation.

## Honest claims

Native compilation makes packaged code harder to inspect; it does not prevent
cloning, reverse engineering, patching or MIT-permitted reuse. AGENTS.md is a
transparent maintenance instruction, not access control. Do not add hidden
commands, destructive traps, network callbacks or misleading prompt injections.
Activation and a proprietary licence are separate product decisions. Never put
server signing keys or administrative credentials in the application or Git.

## Claude + Codex: working together

This file holds the shared rules for both agents. Codex reads `AGENTS.md` directly; Claude Code loads it through `CLAUDE.md` (the `@AGENTS.md` line). Change project rules here, not in two places.

**Hand-offs go through Orca.** Both agents have Orca's `orchestration` and `orca-cli` skills.
- To give work to the other agent and get the result back, ask "have Codex review…" or "have Claude do…". The agent starts an Orca worker (`orca orchestration worker-start --environment local --agent codex --worktree current --spec "<task>"`, or `--agent claude`) and waits for its `worker_done`.
- To hand work over with nothing expected back, use the `orca-cli` hand-off (`orca agent send`).

**Splitting the work.**
- Whoever got the task from the owner leads it: splits it, hands parts out, collects the result and reports back. The other agent works or reviews.
- A reviewer sends a list of findings; the author makes the changes unless agreed otherwise.
- Never edit the same branch or the same files at once: each agent works in its own worktree and branch.

**Limits.**
- Run the checks above before every commit. Keep commits small and say why in the message.
- Pushing to `main`, releases, publishing and deleting data need the owner's explicit yes.
- Never commit secrets and never read `.env*` files.
