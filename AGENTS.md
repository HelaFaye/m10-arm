# Agent Instructions

## Working method
- Read this file, the README, contribution/build instructions, and relevant source before editing. Trace the actual call path and data flow; do not infer behavior from filenames or old notes alone.
- Check the current branch, worktree status, diff, remotes, and submodules before changing anything. Preserve existing user edits and uncommitted work; never reset, clean, force-push, or overwrite it to make a task easier.
- Make small, reviewable changes. Prefer short sequential shell commands whose failures remain visible; do not use `set -e`, `exec`, or `exit` to bundle multi-step work.
- Distinguish implemented behavior from plans, guesses, and unverified device behavior.

## Plans, progress, and handoffs
- For substantial or multi-step work, keep the repository's plan, progress log, and engineering handoff current. Read them before work, update them as decisions or evidence change, and update relevant documents at the end of each work session.
- Record what changed, why, exact verification performed (commands and CI run links when available), results, remaining gaps, and next actionable steps. Do not mark work complete merely because code was written.
- Reuse the existing documentation structure. Create a new plan/progress/handoff document only when the work warrants a durable record; avoid duplicate or stale status documents.

## Verification and claims
- Before claiming success, inspect the diff and run the narrowest relevant tests, then broader build/integration checks affected by the change. Check formatting, generated outputs, and CI results where applicable.
- Add deterministic regression tests for bugs. Prefer fixtures and mocks; do not turn a test into a destructive or live-device operation.
- State exactly what passed, what failed, what was skipped, and what remains unverified. A host test, mock, or emulator result is not proof of physical-device behavior.

## Automation and upstream work
- Put repeatable, deterministic checks in CI when practical, extending existing workflows rather than adding redundant jobs.
- When a change fixes an upstream defect, inspect the current upstream implementation and contribution rules. Keep local changes separable, preserve attribution and license notices, and send a focused upstream fix or backport when useful. Do not blindly merge upstream or overwrite project-specific work.

## Project-specific guidance
This repository patches the proprietary NVIDIA 580.95.05 ARM64 driver installer for Tesla M10 on RK3588/Orange Pi 5 Plus and prepares CUDA/llama.cpp paths. The README explicitly marks real MI10/M10 hardware execution as unverified.

- Read `README.md`, patch scripts, credits, and `docs/PROXMOX.md` before modifying kernel-interface patches. Record the exact installer version and SHA-256; reject unexpected inputs rather than applying patches by fuzzy matching.
- Do not copy NVIDIA proprietary source or binary payloads into this repository. The user supplies the installer locally; patch only the intended extracted working copy and keep generated artifacts out of commits.
- Validate patch application, source context, Linux ARM64 compilation, and scripts on CI/cross-build hosts. QEMU may validate generic ARM64 userspace or kernel behavior only; it does not emulate the proprietary M10 GPU or prove cache-coherency correctness on RK3588.
- Mark M10/RK3588 operation, GPU visibility, CUDA, and inference as unverified until tested on the actual card and board. Preserve logs and exact kernel/driver/toolchain versions for that bench run.

## Regular upstream and dependency review

This repository adapts upstream kernel/driver fixes and builds against external Linux and NVIDIA interfaces.
- At the start of work touching an integration, check the authoritative upstream repository, supported development branch, recent commits, tags/releases, changelog, and relevant security advisories.
- While the integration remains active, repeat this review at least monthly and before releases or major integration milestones. Record the review date, exact upstream refs/versions, relevant changes, and whether each was adopted, deferred, or rejected with a reason.
- Check for upstream fixes to known local issues, API/ABI changes, compatibility breaks, and security fixes. Do not assume a locally pinned version is current merely because it builds.
- Compare changes before adopting them. Prefer narrow, reproducible updates or backports over blind merges. Preserve local modifications, patch provenance, hashes, attribution, and license notices.
- Run the upstream component's applicable tests and this repository's integration tests after updates. Keep version pins when a newer revision is not yet validated, and explain why.
- Contribute generally useful fixes to the project that owns the defect when appropriate; link the upstream issue, PR, or commit in the local progress/handoff record.
