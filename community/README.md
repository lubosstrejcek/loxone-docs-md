# Community / unofficial documentation

> **⚠️ Everything in this subfolder is unofficial and community-sourced.** Unlike the rest of `docs/` (converted from official Loxone PDFs), the files here were reverse-engineered by a third party — [mr-manuel/Loxone_api_documentation](https://github.com/mr-manuel/Loxone_api_documentation) — from the Loxone App's bundle file and from `lox-audioserver`, an unofficial open-source TypeScript reimplementation of the AudioServer. None of this was written or reviewed by Loxone. Treat it with more skepticism than the official docs, and cross-check against the live Miniserver/AudioServer or the official PDFs (`../communicating-with-the-miniserver.md` etc.) wherever the two overlap.

## Source material

Three OpenAPI 3.x YAML specs, kept alongside their generated markdown:

| YAML spec | Generated doc | Covers |
|---|---|---|
| `miniserver-api.yaml` | [`miniserver-api.md`](miniserver-api.md) | Loxone App ↔ MiniServer smart-home control protocol (lights, blinds, climate, users, security, audio commands, etc.) — the same connection documented officially in `../communicating-with-the-miniserver.md`, but described here as a concrete command/endpoint list rather than a wire-format guide. See that file's "Cross-check against the official protocol doc" section for where the two agree and disagree, especially on the token/auth flow. |
| `openapi.yaml` | [`audioserver-api.md`](audioserver-api.md) | The shared App/MiniServer ↔ AudioServer protocol (HTTP + WebSocket, ports 7091/7090): audio zone control, playback, queues, playlists, favorites, grouping, plus MiniServer-only pairing and config-sync commands. This is genuinely new information — no official Loxone PDF documents the AudioServer's HTTP/WebSocket protocol at this depth. |
| `audioserver-admin-api.yaml` | [`audioserver-admin-api.md`](audioserver-admin-api.md) | The AudioServer's browser-based Admin UI REST API (cookie-session auth): server setup, network/zone config, Spotify/Apple Music/line-in/library management, logs, updates. |

The original README of the upstream project explains it covers four APIs in total (App↔MiniServer, App↔AudioServer, MiniServer↔AudioServer, AudioServer-Admin↔browser); the second and third are merged here into the single `openapi.yaml`/`audioserver-api.md` pair since they share one route registry.

## Why keep this separate from the rest of `docs/`

The main `docs/README.md` index is built entirely from official Loxone documentation, and other files in this project assume that provenance. Reverse-engineered material can be incomplete, stale relative to the current firmware, or simply wrong about details the original authors couldn't observe directly (e.g. server-side validation, exact error semantics). Keeping it in its own folder with a loud warning at the top of every file is meant to stop a future AI agent (or human) from citing this as if it were an official Loxone spec.
