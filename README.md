# aranet2mqtt

Aranet4 CO₂ sensors on MQTT, presented as one more Zigbee2MQTT instance. A Zigbee2MQTT client on the same broker (such as homey-z2m, a Homey app) finds them through `<base>/bridge/info` and adds them like Zigbee devices.

```text
Aranet4s ──Bluetooth broadcasts──▶ aranet2mqtt ──▶ Mosquitto ◀── zigbee2mqtt (z2m/...)
                                   (aranet/...)        │
                                                       ▼
                                          subscriber sees both bridges
```

- **Bluetooth:** the upstream [`aranet`](https://github.com/cameronrye/aranet) CLI, unmodified and pinned in the [Dockerfile](Dockerfile), run as `aranet watch --passive`. It only listens to broadcasts and never connects, so nothing is paired. Each sensor needs **Smart Home integration** switched on in the Aranet Home app.
- **MQTT:** Zigbee2MQTT 2.x message shapes, under a base topic of its own (default `aranet`).
- **Web UI:** broker settings, sensors, timing and logs. Everything is saved to `configuration.yaml` in the data directory. Like Zigbee2MQTT's frontend it has no login of its own: if the port is reachable from untrusted networks, put a reverse proxy with authentication (or a firewall) in front of it.

## Topics

| Topic                        | Retained | Payload                                                                                                                 |
| ---------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| `aranet/bridge/state`        | yes      | `{"state":"online"}`; `offline` as the last will                                                                        |
| `aranet/bridge/info`         | yes      | `version`, `coordinator.ieee_address` (the bridge's identity), `permit_join`, `config.availability.enabled: true`       |
| `aranet/bridge/devices`      | yes      | the coordinator plus one `EndDevice` per sensor, with `definition.exposes`                                              |
| `aranet/<name>`              | setting  | `{"co2":812,"temperature":22.4,"humidity":41,"pressure":1009.3,"air_quality":"excellent","battery":93,"last_seen":"…"}` |
| `aranet/<name>/availability` | yes      | `{"state":"online"}`, or `offline` when not heard for the availability timeout (15 min)                                 |
| `aranet/bridge/response/<p>` | no       | answers to `aranet/bridge/request/<p>`                                                                                  |
| `aranet/bridge/event`        | no       | `device_joined`, `device_interview`, `device_leave`                                                                     |

`version` is the Zigbee2MQTT version clients see, because some of them require a minimum. It defaults to 2.14.2, the Zigbee2MQTT release whose messages aranet2mqtt was matched against, and can be changed under **Settings**. aranet2mqtt's own version is in `coordinator.meta.revision`.

`air_quality` is the sensor's CO₂ light on Zigbee2MQTT's air quality ladder, as its three-step CO₂ devices report it: green → `excellent`, yellow → `moderate`, red → `poor`, and `unknown` when the sensor reports an error. The thresholds are the sensor's own (by default 1000 and 1400 ppm).

Requests: `permit_join` (sensors heard while it is open are added), `health_check`, `device/rename`, `device/remove` and `restart`. Any other request gets an error at once.

A sensor's IEEE address is derived from its Bluetooth name, which holds its serial ("Aranet4 1A2B3"). It stays the same across restarts, broker changes and a lost configuration file. A reading is published when a value changes, and at least every 5 minutes otherwise.

## Run

The image is on Docker Hub as `axeriano/aranet2mqtt` and on GitHub as `ghcr.io/attenzione/aranet2mqtt`, for arm64 (the Pi) and amd64. The two are the same image; the examples use the Docker Hub name, and the GitHub one works in its place. The container needs a Linux host running BlueZ, with its system D-Bus mounted. On Ubuntu, Docker's default AppArmor profile blocks D-Bus, hence `apparmor=unconfined`:

```sh
docker run -d --name aranet2mqtt --restart unless-stopped \
  -p 8081:8080 \
  -v /srv/aranet2mqtt:/data \
  -v /run/dbus:/run/dbus:ro \
  --security-opt apparmor=unconfined \
  axeriano/aranet2mqtt:latest
```

To stay on one release, use its version tag (`<major>.<minor>.<patch>`) or `<major>.<minor>` for its patches, in place of `latest`. The [tags](https://github.com/attenzione/aranet2mqtt/tags) list the releases.

Then open the web UI and fill in the broker under **MQTT**. **Test connection** checks the settings before **Save and reconnect** applies them.

| Variable             | Default  | Meaning                                                   |
| -------------------- | -------- | --------------------------------------------------------- |
| `ARANET2MQTT_PORT`   | `8080`   | web UI port inside the container                          |
| `ARANET2MQTT_DATA`   | `/data`  | holds `configuration.yaml` (mode 0600)                    |
| `ARANET2MQTT_SOURCE` | `aranet` | `fake` makes up two sensors, for working away from the Pi |
| `ARANET_BIN`         | `aranet` | the upstream CLI                                          |

The same with Docker Compose:

```yaml
services:
  aranet2mqtt:
    image: axeriano/aranet2mqtt:latest
    container_name: aranet2mqtt
    restart: unless-stopped
    ports:
      - "8081:8080"
    volumes:
      - ./data:/data
      - /run/dbus:/run/dbus:ro
    security_opt:
      - apparmor=unconfined # Ubuntu's docker-default profile blocks D-Bus
```

## Build

```sh
docker build -t aranet2mqtt:<version> .
```

For a local image instead of the published one. For the Pi, build on an arm64 machine (an Apple-silicon Mac, or the Pi itself) or with `docker buildx build --platform linux/arm64`. The first build compiles the upstream CLI in Rust and takes a few minutes. To ship it to the Pi:

```sh
docker save aranet2mqtt:<version> | gzip -1 | ssh <pi> 'gunzip | sudo docker load'
```

## Release

Releases are cut with [shipitto](https://github.com/attenzione/shipitto). Every pull request adds a changelog fragment under [.changelog/unreleased/](.changelog/unreleased/), and a release folds them into [CHANGELOG.md](CHANGELOG.md). Claude's `release-it` skill runs these steps when asked to "release it".

1. On an up-to-date main, write the release, then open its pull request from a `release/<version>` branch with the `release` label:

   ```sh
   pnpm exec shipitto release <patch|minor|major>
   ```

   This bumps `version` in `package.json`, adds the version's section to `CHANGELOG.md` and moves the fragments to `.changelog/releases/<version>/`.
2. Merge the pull request and wait for CI on main to finish. Then tag the merge commit, push the tag and publish the GitHub Release:

   ```sh
   git tag -a v<version> <merge commit> -m "Release v<version>" && git push origin v<version>
   gh release create v<version> --verify-tag --title v<version> --generate-notes
   ```

   CI on main saves the Docker layer cache that Publish builds from. A tag pushed before CI finishes still publishes, but each platform builds from scratch, compiling the `aranet` CLI again.

The [Publish](.github/workflows/publish.yml) workflow builds the image for arm64 and amd64 and pushes `<version>`, `<major>.<minor>` and `latest` to Docker Hub and ghcr.io. It stops if the tag isn't `v` plus the version in `package.json`. To republish a release, run the workflow by hand from its tag.

## Develop

```sh
pnpm install
pnpm test          # parsers, payloads (checked against ../homey-z2m's parser if present), the bridge on an in-process broker
pnpm format        # dprint; CI fails a pull request that isn't formatted (pnpm format:check)
pnpm lint && pnpm typecheck
pnpm build         # dist/server and dist/ui

# Fake sensors, API on 8080, UI with hot reload on 5173:
ARANET2MQTT_SOURCE=fake ARANET2MQTT_DATA=./data pnpm dev
pnpm dev:ui
```

Layout: [src/source/](src/source/) runs and parses the upstream CLI, [src/bridge/](src/bridge/) builds the Zigbee2MQTT topics and owns the broker connection, [src/web/](src/web/) is the API, and [ui/](ui/) is the Preact web UI.

## Limits

- Aranet4 only. Aranet2, Aranet Radiation and Aranet Radon are heard but not offered for adding.
- No signal strength (`linkquality`): the upstream CLI reports none on BlueZ.
- A reading is only as fresh as the sensor's own interval (1 to 10 minutes, set in the Aranet Home app).
