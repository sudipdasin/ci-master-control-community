# CI Master Control — Community

## Online AppVeyor bridge checkpoint — 2026-11-28

Owner-device authenticated status and artifact listing passed for public SysPulse build 55182273, job x9aa28pb549q80tc. A separate Cloudflare Workers Free read-only monitor is configured with encrypted account token, hourly UTC cron and persistent logs. First scheduled cloud invocation and exact deployed code readback pending; no laptop process is needed for scheduled execution. This monitors one historical pinned build; no automatic fleet enrollment, build submission or artifact byte download. Community remains local/read-only, no private controller code or credentials shipped. See [public SysPulse setup](https://github.com/sudipdasin/SysPulse/blob/integration/alpha39/docs/ALPHA39_APPVEYOR_BUILD_SETUP.md). No paid infrastructure, TinyFish, GitHub Actions or CircleCI; keep tokens out of Git and chat.

[Project-specific setup and boundaries](docs/APPVEYOR_ONBOARDING.md).


## AppVeyor onboarding status (28 November 2026)

AppVeyor is an approved free public-repository build route; this Community repository is a rollout candidate, **not yet enrolled or built** under AppVeyor. SysPulse has a verified hosted build; see the [public setup and evidence](https://github.com/sudipdasin/SysPulse/blob/integration/alpha39/docs/ALPHA39_APPVEYOR_BUILD_SETUP.md) for the pattern. GitHub Actions and CircleCI execution are prohibited; historical release/test references are archival. The Community preview remains local/read-only; no AppVeyor API client has been shipped here, and no private controller source is included. See [provider setup boundaries](docs/APPVEYOR_ONBOARDING.md).


[![Latest release](https://img.shields.io/badge/Download-Latest%20Release-orange)](https://github.com/sudipdasin/ci-master-control-community/releases)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

> **Public alpha v0.1.0-alpha.3 is available.** Experimental local-first CI monitoring preview; not production-ready.

<!-- LATEST-RELEASE:START -->
## Latest published release: v0.1.0-alpha.3
**[Release notes and downloads](https://github.com/sudipdasin/ci-master-control-community/releases/tag/v0.1.0-alpha.3)** · Prerelease

| Asset | Download |
| --- | --- |
| `ci-master-control-community-v0.1.0-alpha.3-linux-source.zip` | [Download](https://github.com/sudipdasin/ci-master-control-community/releases/download/v0.1.0-alpha.3/ci-master-control-community-v0.1.0-alpha.3-linux-source.zip) |
| `ci-master-control-community_0.1.0-alpha.3_all.deb` | [Download](https://github.com/sudipdasin/ci-master-control-community/releases/download/v0.1.0-alpha.3/ci-master-control-community_0.1.0-alpha.3_all.deb) |
<!-- LATEST-RELEASE:END -->

Python 3.10+ is required. The application is an experimental localhost-only preview, not a standalone native binary. Do not expose port 8787 publicly.

### Install the Debian package

```sh
sudo apt install ./ci-master-control-community_0.1.0-alpha.3_all.deb
ci-master-control-community
```

### Install from the source ZIP

Extract the ZIP, enter its top-level directory, then run:

```sh
sh install.sh
python3 "$HOME/.local/share/ci-master-control-community/scripts/demo_server.py"
```

Open **http://127.0.0.1:8787/** on the same machine. Synthetic sample data is displayed by default.

[Read the alpha release guide](docs/ALPHA_RELEASE.md).

## What works in the alpha

- Localhost-only preview dashboard with synthetic sample projects.
- Optional **read-only CircleCI monitoring** for explicitly authorized repositories.
- Recent pipeline/workflow statuses and historical failure detection.
- Read-only CLI inspector; no automatic repairs, CI reruns, merges, or deployments.
- Local installation and non-destructive uninstall helper.

**Verification:** Alpha 3 passed its GitHub Actions source validation, Python tests, ZIP installation smoke test, extracted Debian dashboard health/inventory checks, and release asset publication. The overall workflow ended in failure at the separate post-release homepage synchronization step; the publication and package checks succeeded. Full system-wide installation and multi-distribution VM compatibility remain unverified.

### Optional live monitoring (experimental)

The dashboard starts with live monitoring **disabled**. Supply a server-side CircleCI API token via a local secret manager and an allowlist of repositories you own or are authorized to monitor:

```sh
# Set CIRCLECI_TOKEN securely in the environment first.
CI_COMMUNITY_REPOS=your-org/your-repo python3 scripts/demo_server.py
```

Do not place tokens in source control, browser URLs, screenshots, or shell history. The server stays on `127.0.0.1`. See [read-only integration notes](docs/CIRCLECI_READONLY.md).

### Tests

```sh
python3 -m compileall -q scripts tests
python3 -m unittest discover -s tests -v
```

## Editions and development

- **Community** (this public repository): free Apache-2.0 monitoring, safe diagnostics and human approval. See [roadmap](docs/ROADMAP.md).
- **Pro** (future private edition): optional advanced analysis and integrations. Synchronization, when implemented, flows **Community → Pro** only.
- **Private operations:** Existing private controller repositories, their history, credentials and inventories are not included.

## Security and privacy

Never commit credentials, private CI logs, real customer configuration or sensitive project information. External CI responses are untrusted. **Do not expose this alpha server on a public interface or through a public port forward**; it has no internet-facing authentication. See [security policy](SECURITY.md).

## Contributing and license

Licensed under the [Apache License 2.0](LICENSE). [Contributions](CONTRIBUTING.md) and bug reports are welcome. The current release is an **early alpha**, not a production or beta release.
