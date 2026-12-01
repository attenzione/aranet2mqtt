# Changelog

Newest first, one section per day.

## 2026-12-01

- dprint's plugins are now npm devDependencies instead of URLs in `dprint.jsonc`, so Dependabot updates them along with the other development tools. They are the same versions as before, so the formatting doesn't change, and `pnpm format` no longer downloads them from plugins.dprint.dev.
- The code, configuration and docs are formatted with [dprint](https://dprint.dev), using its standard settings except for single quotes in TypeScript (JSX attributes keep double quotes): TypeScript, JSON, Markdown, CSS, HTML and YAML. `pnpm format` formats everything, and CI fails a pull request with an unformatted file (`pnpm format:check`).
- CI on main also builds the Docker image for arm64 now, on an arm runner, and saves its layer cache, so the Publish workflow has a cache for both platforms. Until now only amd64 had one: for 0.3.2, the arm64 build took about 5 minutes and compiled the `aranet` CLI from scratch, while amd64 took 37 seconds. Pull requests still build amd64 only. The README's Release steps now say to wait for CI on main before pushing the tag.
- The web UI is served with @fastify/static 11.0.0 instead of 10.1.12, a major version. Nothing changes for users: on a local run with the fake sensors, the page, its script and its stylesheet load, and a missing file gets a 404.
- The development tools moved to Vite 8.4.0, Vitest 5.1.2 and Node's type definitions 26.6.11. None of them is in the Docker image.
- The Docker image compiles the upstream `aranet` CLI with Rust 1.100 instead of 1.99. CI built and smoke-tested the image.

## 2026-11-30

- The project and the Docker image build with pnpm 12 (12.23.0) instead of 11.22.0. `pnpm-lock.yaml` now also pins pnpm itself, with integrity hashes.

## 2026-11-27

- The Docker image is also published to GitHub's container registry as `ghcr.io/attenzione/aranet2mqtt`, with the same tags and platforms as on Docker Hub. It has no anonymous pull limits and needs no Docker Hub account.
- The Docker image is based on Alpine instead of Debian bookworm, and npm, npx, corepack and yarn are removed from it (the app never runs them). Docker Scout's count for the arm64 image drops from 13 high, 20 medium and 42 low to 1 high: musl, fixed upstream in 1.2.6-r6 but not yet in Alpine 3.24's repository; the next image build after it lands picks it up. Tested on the Pi: both sensors read over Bluetooth and published to MQTT.
- The Docker image is published to Docker Hub as `axeriano/aranet2mqtt`, for arm64 and amd64, whenever a version tag (`v1.2.3`) is pushed: tagged `1.2.3`, `1.2` and `latest`. amd64 is new; until now the image was built for arm64 only. The tag must be `v` plus the `version` in `package.json`, or the Publish workflow stops; the README's new Release section has the steps. The README's `docker run` and Compose examples use the published image instead of a locally built `aranet2mqtt:<version>`; building it yourself still works.

## 2026-11-26

- The repository has a Sponsor button: GitHub Sponsors and Ko-fi.
- The Docker image runs Node 26 (LTS) instead of Node 22, which reaches end of life in April 2027. CI tests on Node 26 too.
- CI on pull requests (drafts skipped until marked ready for review): lint, typecheck, tests and build, and the Docker image is built and smoke-tested. Dependabot also keeps the workflow's actions current.
- Dependabot checks the npm packages and the Docker base images weekly.
- The web UI no longer has a password, and `ARANET2MQTT_PASSWORD` is ignored. Like Zigbee2MQTT's frontend, access control belongs in front of the port (a reverse proxy with authentication, a firewall).
- The sensor's CO₂ light is published as Zigbee2MQTT's `air_quality` instead of `co2_status`: green → `excellent`, yellow → `moderate`, red → `poor`, and `unknown` when the sensor reports an error, as homey-z2m's `docs/air-quality.md` says a Z2M-format bridge should. homey-z2m shows it as Homey's built-in air quality level. The web UI shows the word next to the CO₂ reading.
- This changelog, backfilled.

## 2026-11-25

- `bridge/info.version` reports a Zigbee2MQTT version, 2.14.2 by default and set under Settings, because clients may require a minimum. aranet2mqtt's own version moved to `coordinator.meta.revision`.
- First version.
  - Readings from the sensors' Bluetooth broadcasts through the upstream `aranet` CLI (cameronrye/aranet `e6410de`), run as `aranet watch --passive`, plus `aranet scan` now and then to learn each sensor's address. Nothing is paired or connected to.
  - Zigbee2MQTT 2.x topics under a base topic of its own: `bridge/state` (with the last will), `bridge/info`, `bridge/devices`, `bridge/event`, each sensor's state and availability. Requests: `permit_join`, `health_check`, `device/rename`, `device/remove` and `restart`; any other gets an error at once.
  - A sensor's IEEE address comes from its Bluetooth name, so it survives restarts and a lost configuration. A reading is published when a value changes, and at least every 5 minutes.
  - Web UI behind a password: devices and the sensors heard nearby, every MQTT broker option with a connection test, Bluetooth timing, availability timeout, log level and logs. Settings are saved to `configuration.yaml` (mode 0600).
  - Docker image with the upstream CLI built in, for linux/arm64.
