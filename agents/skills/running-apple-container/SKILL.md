---
name: running-apple-container
description: "Runs code in isolated Linux containers via Apple Container CLI on macOS — for untrusted code, specific runtimes, or clean-room builds that need hardware-level isolation. Trigger only when user explicitly says \"running apple container\" or \"/running-apple-container\"."
disable-model-invocation: true
---

# Running Apple Container

Execute and verify code inside Apple Container Linux VMs on macOS. Each container runs in its own lightweight VM via Virtualization.framework — hardware-level isolation, not just permission restrictions.

## Before you start

### Run `container` commands outside the Claude Code sandbox

Every `container` subcommand talks to the `container-apiserver` launchd service over XPC. The Claude Code Bash sandbox (macOS Seatbelt) blocks that connection, so inside it the commands fail with `Operation not permitted`, and `container <subcommand> --help` silently falls back to the top-level help. Run `container` commands with `dangerouslyDisableSandbox: true` from the first call instead of retrying after a failure. Only `container --version` works inside the sandbox, because it never contacts the service.

Running outside the sandbox removes the harness's protection for that command, so the container's own boundary is what protects the host. This is why the read-only mounts, non-root user, and no-credential-mount rules below matter.

### Check the CLI and the services

```bash
container --version          # CLI installed?
container ls                 # services reachable?
```

Use `container ls` rather than `container system status` to check the services. Claude Code's shell runs in launchd's `Background` session, and from there `system status` reports `apiserver is not running and not registered with launchd` (JSON: `"unregistered"`) even while the services are running and other commands work.

- If `container` is not found, stop and tell the user to install it from https://github.com/apple/container.
- If `container ls` fails because it cannot reach the API server, start the services before any other command:

  ```bash
  container system start --enable-kernel-install
  ```

  Without `--enable-kernel-install`, the first start waits for an interactive `[Y/n]` prompt to download the default Linux kernel, which hangs a non-interactive shell. The services keep running in the background after this, so later sessions usually skip this step.

## When to use this vs. built-in sandbox mode

The built-in sandbox mode restricts the agent harness's tool permissions — it is fast, zero-setup, and sufficient for preventing accidental writes. Apple Container provides a full Linux VM boundary and is the right choice when the code itself is the threat, not the agent's tools.

| Scenario | Use | Why |
|----------|-----|-----|
| Prevent accidental file writes during normal Claude work | **Sandbox mode** | Zero-setup harness-level restriction |
| Run LLM-generated code that could be malicious | **Apple Container** | Hardware-level VM isolation; host untouched |
| Install untrusted dependencies (`npm install`, `pip install`) | **Apple Container** | Package install scripts run arbitrary code |
| Test with a specific runtime version (Node 22, Python 3.13) | **Apple Container** | Pin exact image; no host version manager needed |
| Clean-room build verification | **Apple Container** | Fresh filesystem every run; no implicit host state |
| Run Linux-specific tools on macOS | **Apple Container** | Native Linux VM via Virtualization.framework |
| Quick script that only reads/writes within the project | **Sandbox mode** or plain | Container startup overhead not worth it |

## Image selection

Pick the smallest image that satisfies the runtime requirement:

| Runtime | Image | Notes |
|---------|-------|-------|
| Shell / general | `alpine:latest` | ~7 MB, musl libc, `apk add` for extras |
| Shell (glibc) | `ubuntu:latest` | ~30 MB, when musl compatibility is a concern |
| Node.js | `node:alpine` | Use `node:slim` if glibc is needed |
| Python | `python:slim` | Slim variant saves ~800 MB vs full |
| Go | `golang:alpine` | Includes `go build` |
| Rust | `rust:slim` | Includes `cargo` |
| Ruby | `ruby:slim` | Includes `gem` |
| Multi-language | Custom Dockerfile | Build with `container build` (see "Build verification") |

When unsure, start with `alpine:latest` and install what you need via `apk add`. Use version-pinned tags (e.g., `node:22-alpine`) only when the project specifies a required version.

## Ephemeral run (default workflow)

Run code once and discard the container. The most common pattern — use for verifying generated code, running tests, or checking builds.

```bash
container run --rm \
  -u "$(id -u):$(id -g)" \
  -v "$(pwd)":"$(pwd)":ro \
  -w "$(pwd)" \
  <image> \
  <command>
```

- `--rm` — auto-remove when the container exits
- `-u "$(id -u):$(id -g)"` — run as the host user, not root (the container default is root)
- `-v <host>:<container>:ro` — bind-mount read-only
- `-w` — set working directory inside the container

When the command needs to write output files, mount a separate output directory read-write while keeping source read-only:

```bash
mkdir -p tmp/container-output
container run --rm \
  -u "$(id -u):$(id -g)" \
  -v "$(pwd)":"$(pwd)":ro \
  -v "$(pwd)/tmp/container-output":/output \
  -w "$(pwd)" \
  <image> \
  sh -c '<command> && cp result /output/'
```

Always capture stdout, stderr, and exit code:

```bash
container run --rm \
  -u "$(id -u):$(id -g)" \
  -v "$(pwd)":"$(pwd)":ro \
  -w "$(pwd)" \
  <image> \
  sh -c '<command>' 2>&1
echo "Exit code: $?"
```

## Other workflows

The patterns below change less often than their exact syntax does, so this section gives the intent and the safety points, and leaves the commands to the command reference (see "Command reference"). Look up the subcommands you need there before writing the command, rather than guessing flags from Docker habits — the two CLIs differ in places.

### Persistent dev container

Keep a named container running (`run -d --name ...`) when setup is slow or you need several rounds of `exec`.

- Mount the source `:ro` as in "Ephemeral run", and give writable output its own directory under `tmp/` (for example `tmp/container-work` mounted at `/work`). If the task really needs to write to the repo (iterative edits), get the user's consent before dropping `:ro`.
- Use `exec -u root` only for package installs; run the code itself as the host user.
- Stop and delete the container when you finish. Named containers are not removed automatically, so this is the step that tends to be forgotten.

### Build verification

Check that a project builds from scratch with `container build`, then run its tests in the built image.

- Put any Dockerfile you write in `tmp/`, not in the repo.
- Delete the image after the check (`container image rm <tag>`). Build images often take several GB and accumulate quickly.

### Container machine

Use `container machine` for a long-lived development VM that keeps its state between sessions.

- Always pass `--home-mount` explicitly. The default is `rw`, which mounts the whole host home directory into the VM.
- Use `--home-mount none` for untrusted code. Even `ro` exposes `~/.ssh`, `~/.aws`, and other credentials, so reserve it for trusted code that needs to read host files.
- Stop and delete the machine when the user no longer needs it.

## Command reference

Look up exact flags here instead of relying on memory or on this skill, because the CLI changes between releases.

1. **`container help <subcommand>`** (for example `container help run`, `container help machine create`). This always matches the installed CLI and needs no network. Run it outside the sandbox: inside it, the subcommand help silently falls back to the top-level help.
2. **The official docs at the tag matching `container --version`**, when you need explanations or examples beyond the help text. Replace `<version>` with that version so the docs do not describe features newer than the installed CLI:
   - `https://github.com/apple/container/blob/<version>/docs/command-reference.md` — every subcommand and its options
   - `https://github.com/apple/container/blob/<version>/docs/container-machine.md` — container machines
   - `https://github.com/apple/container/blob/<version>/docs/how-to.md` — common tasks

The docs explain how to use the CLI, not how to use it safely: their examples often run as root or mount directories read-write. Apply the Hard Rules below on top of whatever the docs show.

## Reporting results

After every container execution, report:

1. **Image** used
2. **Command** executed
3. **Exit code** — 0 = success, non-zero = failure
4. **stdout** — the command's standard output
5. **stderr** — error messages and warnings
6. **Cleanup** — confirm the container was removed. `--rm` removes it asynchronously, so `container ls -a` may still show it as `stopped` for a moment right after the run; check again before removing it by hand.

## Hard Rules

- **Read-only mounts by default.** Always mount project source with `:ro` unless the task explicitly requires write access. When write access is needed, mount only the specific output directory as read-write.
- **Always `--rm` for ephemeral runs.** Never leave disposable containers behind. Named persistent containers are the only exception.
- **Run as non-root by default.** `container run` defaults to root (uid=0). Always pass `-u "$(id -u):$(id -g)"` for user code. Use `-u root` only for package installation inside the container.
- **Never expose network without user consent.** Inbound: do not use `-p` (publish ports) unless the user asks. Outbound: containers have network access by default — be aware that untrusted code can exfiltrate mounted source. Avoid mounting sensitive files when running untrusted code with network access.
- **Temporary files go in `tmp/` under cwd.** Build contexts, Dockerfiles, and output directories belong there — never in `/tmp`.
- **Never mount credential directories into untrusted containers.** `~/.ssh`, `~/.aws`, `~/.config/gcloud`, and similar are off-limits — even read-only. For container machines, use `--home-mount none` with untrusted code.
- **Clean up images after build verification.** Run `container image rm <tag>` after ephemeral build-and-test cycles to avoid accumulating multi-GB images.
- **Verify the CLI and services first.** If the CLI is missing, stop and tell the user. If the services are stopped, start them (see "Before you start").
- **Clean up on failure.** If a run fails or is interrupted, check `container ls -a` and remove stale containers before proceeding.
