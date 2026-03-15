# DoomFilter

A Chrome extension that blocks or hides subsets of videos on the web based on their content.

A Chrome extension that blocks or hides subsets of videos on the web based on their content.

Initial target: **YouTube on Chrome desktop**.
Future targets: TikTok web and Instagram web.

## Why this exists

Most blockers can block:

- entire apps
- entire websites
- time spent
- specific channels or keywords

Very few tools can block **types of videos** like:

- hustle-bro productivity slop
- ragebait politics
- crypto spam
- gossip/drama bait
- thirst-trap content
- low-value Shorts

The goal of this project is to let a user define a set of **disallowed content categories**, then automatically hide or block matching videos before they get watched.

## Core idea

For each video or feed item, the extension collects lightweight metadata such as:

- title
- channel/account name
- description
- hashtags
- transcript/captions if available
- page context (home feed, subscriptions, search results, watch page, Shorts)

It then runs a decision pipeline:

1. **Rules first**
   - blocked channels
   - blocked keywords / regex
   - blocked formats (for example Shorts)
2. **Classifier second**
   - send metadata to an LLM or smaller classifier
   - compare against user-defined disallowed categories
3. **Action**
   - hide item
   - blur item
   - block playback page
   - allow with warning

## MVP scope

### In scope

- Chrome extension
- YouTube web only
- Feed item analysis
- Watch page blocking
- User-managed blocked categories
- Simple rule engine
- Optional LLM classification for uncertain cases
- Local allow/block override buttons

### Out of scope for v1

- Native iOS/Android apps
- Network-level interception
- OCR/computer vision from arbitrary video frames
- Full automatic learning from behaviour
- Cross-platform sync

## Example user stories

- As a user, I want to block all YouTube Shorts.
- As a user, I want to hide videos that look like crypto or trading hype.
- As a user, I want to block outrage-politics content while still allowing normal news.
- As a user, I want to block “grindset” or “sigma discipline” content.
- As a user, I want to click **Block more like this** on a bad recommendation.
- As a user, I want to click **Allow this channel** when the blocker gets it wrong.

## Product principles

- **Fast enough to work in a feed**
- **Explainable decisions** where possible
- **Privacy-aware by default**
- **User-controlled policy**, not platform-defined safety categories
- **Graceful fallback** when metadata is limited

## High-level architecture

### 1. Content script

Runs on YouTube pages and:

- detects feed tiles and watch pages
- extracts metadata from DOM / page data
- sends candidate items for classification
- applies UI changes (hide, blur, overlay, block screen)

### 2. Background service worker

Responsible for:

- receiving classification requests
- caching prior decisions
- calling local rules engine
- optionally calling remote classifier APIs
- storing settings

### 3. Rules engine

Fast deterministic checks:

- channel blacklist / allowlist
- keyword blacklist / allowlist
- regex rules
- content format rules
- duration rules
- page-surface rules

### 4. Classifier

Second-pass decision maker when rules are not enough.

Possible implementations:

- hosted LLM API
- local small model
- fine-tuned classifier later

Expected output:

```json
{
  "decision": "block",
  "category": "hustle-bro productivity slop",
  "confidence": 0.91,
  "reason": "Title and description strongly match the banned category examples."
}
```

### 5. Settings / policy UI

The user should be able to define:

- disallowed categories
- category descriptions
- examples of content to block
- strictness level
- channels to always allow
- channels to always block
- whether to hide, blur, or warn

## Suggested repository structure

```text
video-content-blocker/
  README.md
  manifest.json
  src/
    background/
      index.ts
    content/
      youtube.ts
      dom.ts
      extract.ts
      applyDecision.ts
    rules/
      engine.ts
      builtins.ts
    classifier/
      types.ts
      prompt.ts
      client.ts
      cache.ts
    options/
      index.html
      index.ts
    shared/
      types.ts
      storage.ts
      constants.ts
  assets/
  tests/
```

## Classification strategy

### Phase 1: deterministic rules

Block immediately if:

- channel is blocked
- title/description matches blocked keywords or regex
- item is a blocked format (for example Shorts)

### Phase 2: semantic classification

If no rule decides the result, classify using:

- title
- description
- channel name
- hashtags
- transcript if cheaply available

Prompt shape:

- list user’s disallowed categories
- include short definitions and examples
- ask for `allow`, `block`, or `unsure`
- require structured JSON

### Phase 3: user feedback loop

Support actions like:

- Block more like this
- Always allow this channel
- Always block this channel
- This was blocked incorrectly

Later this can improve prompts, rules, or fine-tuned classifiers.

## Important design choices

### Why browser extension first?

Because it is the least painful route.

A browser extension can:

- inspect metadata on the page
- act before a click
- modify the page UI directly
- iterate quickly

Native mobile apps are much harder because they do not expose this kind of control cleanly.

### Why metadata before vision?

Title + description + channel + transcript gives a lot of signal at low cost.
It is faster, cheaper, and easier to explain than frame-level analysis.

Vision can come later if needed.

### Why a hybrid rules + LLM approach?

Rules are:

- cheap
- fast
- predictable

LLMs are:

- flexible
- semantically stronger
- better for fuzzy categories

Combining them gives a practical system instead of an expensive toy.

## Privacy model

Ideal default:

- process simple rules locally
- only send metadata to a model when necessary
- never send full browsing history unless explicitly enabled
- do not send video frames in v1
- cache decisions locally

If remote APIs are used, document clearly:

- what is sent
- when it is sent
- where it is stored
- how users can disable it

## Risks and limitations

- Titles/descriptions can be vague or misleading
- LLM false positives may block useful videos
- Platform DOM changes can break extraction
- YouTube pages vary by surface and experiment buckets
- Classification latency can make feed UX awkward if not cached

## Success criteria for v1

A good v1 should let a user:

- block Shorts entirely
- block at least 2–5 custom content categories
- see blocked items disappear or blur reliably in the home feed
- block watch-page playback for matching videos
- manually override wrong decisions

## Roadmap

### v1

- YouTube web only
- rules engine
- optional LLM classification
- hide/blur/block actions
- settings page

### v1.5

- transcript-aware classification
- better caching
- import/export policies
- shared category templates

### v2

- TikTok web support
- Instagram web support
- model selection
- policy syncing
- better explanations

### v3

- local model option
- team/family policy packs
- analytics on what was blocked
- semi-supervised personalization

## Tech stack suggestion

- **TypeScript**
- **Chrome Extension Manifest V3**
- **Vite** or **Plasmo** for extension development
- optional backend only if remote classification is needed

If you want the fastest start, use **Plasmo + TypeScript**.

## Open questions

- Should the default action be hide, blur, or warn?
- Should the classifier run on every tile, or only visible tiles?
- Should transcripts be fetched proactively or only on watch pages?
- Should users define categories in plain English, or choose from templates?
- How aggressive should caching be?
- Should “allow” decisions expire over time?

## Example disallowed categories

```json
[
  {
    "name": "hustle-bro productivity slop",
    "description": "Content that glorifies extreme discipline, empty optimisation, sigma/grindset framing, or performative productivity advice.",
    "examples": [
      "wake up at 4am to dominate",
      "monk mode",
      "sigma discipline",
      "outwork everyone"
    ]
  },
  {
    "name": "crypto hype",
    "description": "Speculative or sensational crypto/trading content intended to trigger FOMO rather than educate.",
    "examples": [
      "100x coin",
      "buy before it explodes",
      "this altcoin will make you rich"
    ]
  }
]
```

## First milestone

Build the smallest useful version:

1. detect YouTube feed tiles
2. extract title + channel
3. apply simple keyword/channel rules
4. hide matched tiles
5. add an options page for blocked terms
6. add LLM classification only after the rules path works

## Notes for publishing

This README was drafted inside a private OpenClaw workspace.
If this project is going to a public GitHub repo, create the repo outside this private workspace (for example under `~/code/`) and copy only the project files you actually want public.
