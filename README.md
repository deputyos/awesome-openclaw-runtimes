# Awesome OpenClaw Runtimes

A curated list of open source runtimes in the OpenClaw family: the upstream OpenClaw project, reimplementations and OpenClaw-inspired assistants in other languages, ports to phones and microcontrollers, forks and desktop distributions, and the tooling used to deploy them.

[OpenClaw](https://github.com/openclaw/openclaw) (formerly Clawdbot and Moltbot) is a personal AI assistant that you run yourself. A long-running gateway connects a language model to the chat apps you already use, such as WhatsApp, Telegram, Slack, Discord and Signal, and gives it tools, skills and memory so that it can act on your behalf. Its popularity led to a family of related projects. Some rewrite the same idea in Rust, Go, Zig or C to cut memory use or tighten security; some shrink it to fit a phone or a five-dollar chip; some fork it to add features such as multi-tenancy; and some package it for a desktop, a cloud worker or a hardened server. This list collects those projects so they can be compared in one place. It does not try to cover OpenClaw skills, use cases or guides, which have their own lists (see [Related lists](#related-lists)).

Entries are ordered alphabetically within each section. Projects listed here are independent of one another unless stated, and only the upstream section is maintained by the OpenClaw project itself. Entries marked "(maintained by the list authors)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Upstream OpenClaw](#upstream-openclaw)
- [Reimplementations in Rust](#reimplementations-in-rust)
- [Reimplementations in other compiled languages](#reimplementations-in-other-compiled-languages)
- [Reimplementations in Python and TypeScript](#reimplementations-in-python-and-typescript)
- [Phones and microcontrollers](#phones-and-microcontrollers)
- [Forks, distributions and desktop apps](#forks-distributions-and-desktop-apps)
- [Deployment and operations](#deployment-and-operations)
- [Related lists](#related-lists)

## Upstream OpenClaw

- [ClawHub](https://github.com/openclaw/clawhub) - Source of the official registry where OpenClaw skills and plugins are published and discovered.
- [ESP OpenClaw Node](https://github.com/openclaw/esp-openclaw-node) - Firmware that lets an ESP32 board join an OpenClaw gateway as a node.
- [OpenClaw](https://github.com/openclaw/openclaw) - The original personal AI assistant: a TypeScript gateway that connects models to chat apps, with skills, memory, voice and a live canvas.
- [OpenClaw Plugin Inspector](https://github.com/openclaw/plugin-inspector) - Offline tool that mocks OpenClaw so plugins can be checked for compatibility without a running gateway.
- [OpenClaw Windows Node](https://github.com/openclaw/openclaw-windows-node) - Windows companion suite that connects a Windows computer to an OpenClaw gateway.

## Reimplementations in Rust

- [Carapace](https://github.com/puremachinery/carapace) - Rust alternative to OpenClaw focused on stability, sandboxing and plugin isolation.
- [IronClaw](https://github.com/nearai/ironclaw) - Rust agent runtime inspired by OpenClaw that puts privacy, security and extensibility first.
- [MicroClaw](https://github.com/microclaw/microclaw) - Rust assistant that lives in chat apps and runs tools, following design ideas from NanoClaw.
- [Moltis](https://github.com/moltis-org/moltis) - Personal agent server in a single Rust binary, with sandboxed execution, several model providers, voice, memory, chat channels and MCP tools.
- [openclaw-rs](https://github.com/deputyos/openclaw-rs) - Early community Rust implementation of OpenClaw as a set of crates for the gateway, agent runtime, model providers, channels and CLI; the gateway does not yet run agents end to end (maintained by the list authors).
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw) - Local-first assistant in one Rust binary that bundles tools, memory, channels, providers and sandboxed execution.
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) - Small Rust assistant runtime with swappable providers, channels and tools, built to run on modest hardware.

## Reimplementations in other compiled languages

- [GoGogot](https://github.com/aspasskiy/GoGogot) - Lightweight self-hosted agent written in Go as an alternative to OpenClaw.
- [NullClaw](https://github.com/nullclaw/nullclaw) - Assistant runtime written in Zig with a small binary and memory footprint.
- [picobot](https://github.com/louisho5/picobot) - Self-hosted chat bot and agent in a single Go binary.
- [PicoClaw](https://github.com/sipeed/picoclaw) - Assistant written in Go by Sipeed that runs on low-cost single-board computers with little memory.
- [SubZeroClaw](https://github.com/genlayerlabs/subzeroclaw) - Minimal agent loop in a few hundred lines of C that combines a skill file, a model and a shell.

## Reimplementations in Python and TypeScript

- [nanobot](https://github.com/HKUDS/nanobot) - Compact Python personal agent from the HKU Data Intelligence Lab with chat channels, tools and memory.
- [NanoClaw](https://github.com/nanocoai/nanoclaw) - TypeScript assistant that runs each agent in its own container on your machine and talks to you through chat apps.
- [OpenMozi](https://github.com/spytensor/openmozi) - TypeScript desktop agent inspired by OpenClaw that works in a local project folder and keeps memory across sessions.
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw) - Python personal assistant from the AgentScope team that runs locally or in the cloud and connects to several chat apps.
- [Safestclaw](https://github.com/princezuda/safestclaw) - Python assistant that handles many requests with intent matching instead of a language model, to reduce exposure to prompt injection.
- [TinyAGI](https://github.com/TinyAGI/tinyagi) - TypeScript orchestrator for teams of agents, formerly called TinyClaw.

## Phones and microcontrollers

- [Kai](https://github.com/SimonSchubert/Kai) - Kotlin assistant app for Android that brings an OpenClaw-style agent to a phone.
- [MimiClaw](https://github.com/memovai/mimiclaw) - Personal agent in C for the ESP32-S3 microcontroller, with no operating system or Node.js needed.
- [OpenClaw on Android](https://github.com/aidanpark/openclaw-android) - Installer that runs the upstream OpenClaw gateway natively on Android without proot or a Linux container.
- [zclaw](https://github.com/tnm/zclaw) - Assistant firmware for the ESP32 with GPIO control, scheduled jobs, custom tools and memory in under a megabyte.

## Forks, distributions and desktop apps

- [ClawX](https://github.com/ValueCell-ai/ClawX) - Desktop app that puts a graphical interface over OpenClaw so it can be set up and used without a terminal.
- [OpenClaw Easy Desktop](https://github.com/openclaw-easy/openclaw-easy-desktop) - One-click desktop installer and app for running OpenClaw on macOS and Windows.
- [OpenClawMU](https://github.com/deputyos/openclawMU) - Early fork of OpenClaw that adds multi-tenancy, with per-tenant tokens, sessions, memory, sandboxes, quotas and backups; tenant isolation is still being hardened and the fork trails upstream (maintained by the list authors).
- [OpenClawOS](https://github.com/deputyos/openclawOS) - Experimental fork of OpenClaw being restructured around a kernel with process-isolated channel apps; the kernel and IPC layer are not wired up yet (maintained by the list authors).

## Deployment and operations

- [deputyOS CE](https://github.com/deputyos/deputyos-ce) - Command-line tool that runs OpenClaw, ZeroClaw or Hermes Agent as a sealed virtual machine on your own computer, with verified images (maintained by the list authors).
- [Moltworker](https://github.com/cloudflare/moltworker) - Cloudflare's project for running OpenClaw on Cloudflare Workers.
- [nix-openclaw](https://github.com/openclaw/nix-openclaw) - Nix packaging for OpenClaw from the OpenClaw organisation.
- [OpenClaw Ansible](https://github.com/openclaw/openclaw-ansible) - Ansible playbooks from the OpenClaw organisation for a hardened install with Tailscale, a firewall and Docker isolation.

## Related lists

- [Awesome Claws](https://github.com/machinae/awesome-claws) - Earlier list of AI agents inspired by OpenClaw.
- [Awesome OpenClaw (alvinreal)](https://github.com/alvinreal/awesome-openclaw) - Broad list of OpenClaw resources: official projects, skills, plugins, dashboards and deployment.
- [Awesome OpenClaw (vincentkoc)](https://github.com/vincentkoc/awesome-openclaw) - OpenClaw skills, plugins, memory systems, tooling and alternative architectures.
- [Awesome OpenClaw Skills](https://github.com/VoltAgent/awesome-openclaw-skills) - Categorised index of thousands of OpenClaw skills.
- [Awesome OpenClaw Use Cases](https://github.com/hesamsheikh/awesome-openclaw-usecases) - Community collection of things people do with OpenClaw.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by deputyos, which also maintains this list. OpenClawMU and OpenClawOS are forks of OpenClaw and openclaw-rs is a reimplementation of it: the design and much of the code they build on come from the OpenClaw project and its contributors. All of these entries are held to the same inclusion criteria as every other entry and are not given priority in ordering. This list is not affiliated with or endorsed by the OpenClaw project.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
