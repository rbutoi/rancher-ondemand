# rancher-ondemand

Rancher Desktop's VM holds gigabytes of RAM whether or not anything is using it. This starts
Rancher Desktop when a docker client connects and quits it once nothing has used it for a while.

- **Start on demand.** launchd holds a socket, `~/.rd/ondemand.sock`. The first connection after
  a quit starts Rancher Desktop, and the client waits (about 20–40 seconds) instead of failing
  with `no such file or directory`. Later connections cost an `accept`, a `connect` and two copy
  loops: no probe, no parsing, about 0.06 ms.
- **Quit when idle.** 30 minutes after the last connection, one check looks for anything still
  using Rancher. If nothing is, it runs `rdctl shutdown`. There is no polling loop.

macOS only. One binary under 500 KB, no dependencies, under 1 MB of RAM.

*Not affiliated with the Rancher Desktop project.*

## Install

Needs [Rancher Desktop](https://rancherdesktop.io) with the dockerd (moby) engine, started at
least once so that `~/.rd` exists, and Rust 1.85 or later.

```sh
cargo install --git https://github.com/rbutoi/rancher-ondemand
curl -fsSL https://raw.githubusercontent.com/rbutoi/rancher-ondemand/main/launchd/io.github.rbutoi.rancher-ondemand.plist.in |
  sed "s|@HOME@|$HOME|g; s|@BIN@|$HOME/.cargo/bin/rancher-ondemand|" \
  > ~/Library/LaunchAgents/io.github.rbutoi.rancher-ondemand.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/io.github.rbutoi.rancher-ondemand.plist
```

Then point docker at the socket, in your shell's startup file:

```sh
export DOCKER_HOST=unix://$HOME/.rd/ondemand.sock      # bash, zsh
set -gx DOCKER_HOST unix://$HOME/.rd/ondemand.sock     # fish
```

`DOCKER_HOST` outranks `docker context`, so it also reaches clients that ignore contexts (act,
testcontainers, editor plugins). A client that does not inherit it uses the context, which is the
real socket and does not start Rancher Desktop.

To uninstall, run `launchctl bootout gui/$(id -u)/io.github.rbutoi.rancher-ondemand` and delete
the plist and the binary.

## What counts as in use

`rancher-ondemand --check` runs the same checks once, prints every reason Rancher Desktop is in
use, and quits nothing. Rancher Desktop is idle only if all of these hold:

1. No docker CLI is running (`docker`, `docker-compose`, `docker-buildx`, `nerdctl`). This catches
   a build in progress, which leaves no container and no event until it finishes.
2. No workload container is running. Kubernetes system pods (`kube-system`) and `buildx_buildkit_*`
   builders are not workloads: they run all the time.
3. No workload docker event in the last 30 minutes.
4. The VM's 5-minute load average is below 1.0.

Anything unexpected, such as a daemon that does not answer, counts as in use. Time is measured on
the monotonic clock, which stops while the Mac sleeps, so a closed lid is not idleness.

Set `RANCHER_IDLE_SECS` (default `1800`) in the plist's `EnvironmentVariables` to change the
window. The plist template shows where.

## Limits

- Anything that polls docker every few minutes brings Rancher Desktop back after each quit. The
  log, `~/Library/Logs/rancher-ondemand.log`, names the process behind every cold start.
- A cold start takes as long as Rancher Desktop takes to boot, and a client that gives up sooner
  fails as it would against a stopped daemon.
- The proxy is a byte pipe, so hijacked streams (`docker run -it`, `exec`, BuildKit) work as on the
  real socket, and half-closes are passed on. About one connection in two thousand does not see
  the daemon's close until the client closes first. A plain relay shows the same, and it only
  matters to a client that reads until EOF.

## Alternatives

Checked in December 2026. Nothing I found fronts Rancher Desktop with a launchd-held socket.

- **Rancher Desktop itself** has no setting that stops it when idle or starts it on demand, as far as
  I can tell from its preferences and the [`rdctl` reference](https://docs.rancherdesktop.io/references/rdctl-command-reference/).
- **Docker Desktop's [Resource Saver](https://docs.docker.com/desktop/use-desktop/resource-saver)**
  stops its VM after a period with no containers. It is built in and only for Docker Desktop.
- **[ColimaBar](https://github.com/imohitkr/colima-bar)** is a menu-bar app for Colima that starts
  the VM when a docker command runs and can stop it when idle. It is a GUI app, and only for Colima.
- **[siesta](https://github.com/marianposaceanu/siesta)**
  ([write-up](https://ark.marianposaceanu.com/idle-colima-vm-memory-macos)) is a Swift tool that a
  launchd agent runs every hour. It stops a Colima profile that has no running container, no other
  process on its docker socket and no `colima ssh` session. It never starts one.
- **Podman** on Linux can start `podman system service` through systemd socket activation, and the
  service can exit after a [timeout](https://docs.podman.io/en/latest/markdown/podman-system-service.1.html).
  I found no equivalent for `podman machine` on macOS.

This tool differs in two ways. It sits in front of an existing Rancher Desktop install, so
nothing changes in how Rancher is set up. And the start and the stop are one resident program,
so there is no schedule to tune and nothing else to install.

## Development

```sh
cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
```

## License

[MIT](LICENSE)
