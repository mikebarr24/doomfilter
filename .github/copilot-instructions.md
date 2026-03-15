# Copilot instructions for DoomFilter

## Build, test, and lint commands

This repository is still in the planning stage. There is no `package.json`, lockfile, TypeScript config, test runner, or lint configuration in the repo yet.

- Build: no command is configured yet
- Test: no command is configured yet
- Lint: no command is configured yet
- Single-test run: no test runner is configured yet

## High-level architecture

The current source of truth is `README.md`. It describes a Chrome extension for YouTube desktop, with future support for TikTok web and Instagram web.

The intended architecture is:

- a content script that detects YouTube feed tiles and watch pages, extracts lightweight metadata, and applies UI changes
- a background service worker that runs local rules, calls the classifier API when rules are not decisive, caches decisions, and stores settings
- a deterministic rules engine for allow/block channels, keywords or regex, content formats, duration, and page-surface rules
- an API-backed classifier as a second pass when rules cannot decide
- a React-based options/settings UI, with Plasmo handling extension scaffolding, bundling, and packaging

The filtering model is policy-driven rather than keyword-only. Users can define blocked concepts and allowed concepts, and the product is expected to support both `blocklist` and `allow-only` modes.

## Key conventions

- Treat the repo as documentation-first for now. Do not assume implementation files, package scripts, or generated scaffolding exist unless they have actually been added.
- Follow the policy model described in `README.md`: support both blocked and allowed concepts, including broad or neutral concepts such as `online series` and allow-only concepts such as `software development learning videos`.
- Preserve the intended decision order: deterministic rules first, classifier API second. Expensive API calls should only happen when local rules are not decisive.
- Favor metadata-first classification. The current design relies on title, channel/account name, description, hashtags, transcript/captions, and page surface; video-frame analysis is explicitly out of scope for v1.
- Keep the privacy model aligned with the README: process simple rules locally, send metadata to the classifier API only when needed, cache decisions locally, and avoid sending full browsing history or video frames by default.
- When adding the first implementation scaffold, prefer the documented stack direction: Plasmo + React + TypeScript, with React used for options/popup UI and Plasmo used for extension-specific structure and build tooling.

## MCP servers

Playwright MCP is a good fit for this repository once the extension scaffold exists.

- Use it for end-to-end verification of the React options/settings UI and any popup UI.
- Use it to validate extension behavior on YouTube desktop surfaces called out in `README.md`, especially the home feed, search results, watch pages, and Shorts handling.
- Focus browser-driven checks on the main product behaviors: hide/blur/block actions, allow-only filtering, watch-page blocking, and manual overrides such as "Block more like this" or channel allow/block actions.
- When extension loading is implemented, prefer Playwright flows that exercise the unpacked extension in Chrome rather than testing only isolated UI components.
