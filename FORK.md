# cmey's pinned build of ib-gateway-docker

A fork of [gnzsnz/ib-gateway-docker](https://github.com/gnzsnz/ib-gateway-docker), based on upstream
commit `88b149d` (stable 10.50.1j, IBC 3.24.2). Only `stable/Dockerfile` (gateway, linux/amd64 and linux/arm64) is built here.

## What differs from upstream

- **Pinned hashes in the Dockerfile.** The IB Gateway installer and the IBC zip must match a SHA-256 written in
  `stable/Dockerfile`. Upstream downloads the `.sha256` next to the installer from its own GitHub release, which
  only catches a broken download, not a swapped file. IBC had no checksum at all upstream.
- **IBKR first.** The installer is tried straight from IBKR's download server, then from the gnzsnz mirror. The
  build log says which one matched (`cmey: IB Gateway installer from IBKR matches the pinned SHA-256` proves
  the pinned hash is IBKR's own file).
- **Base image pinned by digest** (`ubuntu:26.04@sha256:...`).
- **No sudo.** Upstream gives the `ibgateway` user passwordless sudo; the gateway scripts never use it.
- **One workflow**, `.github/workflows/build-pinned.yml`: builds natively on amd64 and arm64 runners and pushes one multi-arch `ghcr.io/cmey/ib-gateway:<version>-<commit>`
  and prints the digest in the run summary. Actions are pinned to commit SHAs. Upstream's workflows (auto
  releases, auto PRs, scheduled rebuilds) are removed, so nothing changes unless you push.

## One-time setup

GitHub disables Actions on a fork until you turn them on: Actions tab, "I understand my workflows, go ahead
and enable them". The package `ghcr.io/cmey/ib-gateway` is created on the first run; check under the repo's
Packages that it is public (or keep it private and `docker login ghcr.io` on the VPS).

## Updating to a new IB Gateway / IBC version

1. On a branch, `git fetch upstream && git merge upstream/master` and open a PR to review it (expect a conflict in `stable/Dockerfile`: keep this
   repo's structure and take upstream's new `IB_GATEWAY_VERSION` / `IBC_VERSION`). Read the upstream diff of
   `image-files/scripts/` and `image-files/config/` before merging. New
   upstream workflow files come in with the merge: delete them unless you want them.
2. Get the new hashes: `sha256sum` of `ibgateway-stable-standalone-linux-x64.sh` and `-linux-arm.sh` downloaded from IBKR
   (https://download2.interactivebrokers.com/installers/ibgateway/stable-standalone/ibgateway-stable-standalone-linux-x64.sh)
   and of `IBCLinux-<version>.zip` from https://github.com/IbcAlpha/IBC/releases.
3. Put them in `IB_GATEWAY_SHA256_X64`, `IB_GATEWAY_SHA256_ARM` and `IBC_SHA256`, push to `master`, and copy the new digest from the
   workflow summary into `deploy/docker-compose.yml` in cmey/trading.
