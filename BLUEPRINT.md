---
title: Obsidian Sticky Headings (No Flicker)
one_liner: Community-maintained fork of zhouhua's Sticky Headings Obsidian plugin that fixes the flickering issue and keeps the codebase stable.
status: active
updated: 2026-12-25
discord_channel: https://discord.com/channels/1486966847810043924/1526462398872158329
---

## Where it stands

- Released line is 2.4.1; the fork is 68 commits ahead of the abandoned upstream (last upstream commit 2025-01-21, last upstream release 2.1.3 — see UPSTREAM-STATUS.md, no need to check upstream).
- Obsidian 1.16 compatibility done: obsidian types pinned to 1.16.0, obsidian-typings bumped to ^6.69.0, minimal type fixes in place; all gates green (9 tests, lint clean apart from 26 pre-existing warnings, build OK).
- On-device testing still pending: native interface ON vs OFF on a phone (sticky header offsets, suggester modal, settings tab) plus a desktop regression pass — no test device yet.
- minAppVersion stays 1.5.3; no version bump, tag, or release for the 1.16 pass (no new APIs used).

## Log

### 2026-12-25 — Obsidian 1.16 mobile-compat pass

Pinned obsidian types to 1.16.0 and bumped obsidian-typings to ^6.69.0 so the unofficial APIs the code uses (WorkspaceLeaf.id, MarkdownView.getFile, Editor.cm, preview renderer) still type-check against 1.16, then made the small fixes 1.16 required: settings-tab update() is now optional with a bare-call no-op guard, plus a local cast on renderer.sections. Grep against the official 1.13–1.16 changelogs confirmed every other breaking change doesn't apply here. Added UPSTREAM-STATUS.md, a README takeover section with badges repointed at this fork, and rebuilt main.js; all gates green, both reviews APPROVE.

Next: on-device test — native interface ON vs OFF on a phone (sticky header offsets vs native chrome, suggester modal, settings tab in its own document), plus a desktop regression pass.

https://discord.com/channels/1486966847810043924/1585556331081769062
