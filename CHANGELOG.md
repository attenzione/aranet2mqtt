# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with each entry
carrying its type as a prefix, and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_Incoming fragments: see [.changelog/unreleased/](.changelog/unreleased/)_

## [0.3.5] - 2026-12-18

- build: drop the markdownlint-cli2 check from the scripts and CI (#29)
- build: the project and the Docker image build with pnpm 12.30.1 instead of 12.23.0 (#28)
- chore: update dependencies (4) (#28)
- chore: update aedes (1.2.0 → 2.1.0) (#27)
- chore: update dependencies (9) (#26)

## [0.3.4] - 2026-12-11

- chore: update dependencies (8) (#24)
- chore: update dependencies (3) (#23)
- build: update shipitto to 1.1.1, so the Dependabot fragment workflow runs on `pull_request` (#22)

## [0.3.3] - 2026-12-03

- build: adopt shipitto for changelog fragments, pull requests and releases (#20)
- build: format the code, configuration and docs with dprint (#18, #19)
- ci: CI on main builds the arm64 Docker image too and saves its layer cache, so a release doesn't compile the `aranet` CLI from scratch (#17)

## [0.3.2] - 2026-12-01

- chore: update @fastify/static (10.1.12 → 11.0.0) (#15)
- chore: update dependencies (3) (#14)
- chore: update rust (1.99-alpine → 1.100-alpine) (#13)

## [0.3.1] - 2026-11-30

- build: the project and the Docker image build with pnpm 12.23.0 instead of 11.22.0 (#12)

## [0.3.0] - 2026-11-27

- feat: publish the Docker image to GitHub's container registry as `ghcr.io/attenzione/aranet2mqtt` too (#9)
- build: base the Docker image on Alpine instead of Debian bookworm, without npm (#8)

## [0.2.0] - 2026-11-27

- feat: publish the Docker image to Docker Hub as `axeriano/aranet2mqtt`, for arm64 and amd64, on every version tag (#7)
- chore: the repository has a Sponsor button: GitHub Sponsors and Ko-fi (#5, #6)
- build: the Docker image runs Node 26 (LTS) instead of Node 22 (#3)
- ci: check every pull request: lint, typecheck, tests, build, and a smoke-tested Docker image (#2)
- chore: update rust (1.90-slim-bookworm → 1.99-slim-bookworm) (#1)

## [0.1.4] - 2026-11-26

- chore: bump version to 0.1.4 only, no changes

## [0.1.3] - 2026-11-26

- ci: Dependabot checks the npm packages and the Docker base images weekly
- chore: update @types/node (22.20.5 → 22.20.6)
- feat!: the web UI has no password, and `ARANET2MQTT_PASSWORD` is ignored

## [0.1.2] - 2026-11-26

- feat: first version: Aranet4 sensors on MQTT as a Zigbee2MQTT 2.x bridge
