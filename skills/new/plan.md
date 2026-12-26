# Phase 1: look, ask, plan

Read `blueprint.md` first. Its architecture and simplicity rules shape the plan.

## Look around first

Before asking anything, check quietly:

- Is the folder empty? If its `PROGRESS.md` shows an unfinished setup, continue that one. If there is
  other code or git history, say so and never overwrite it.
- Which tools are installed (JDK, Android SDK, Xcode, emulators, simulators), and which chosen platforms
  can therefore be built and run here?
- If iOS is wanted and there is no Mac, read "Building iOS without a Mac" in `build.md` now. It changes
  the questions, the order of work and the cost.
- Are there official agent helpers for this work, such as Kotlin or Android agent skills, a docs server
  or a command-line tool? Use them if available. List anything worth installing in the plan.
- Which OS versions do the installed emulators and simulators run? The newest design may need a newer
  one.
- Did the person name an existing project as a reference? Read its agent guide and structure before its
  code. Treat it as a source of proven behaviour, not as something to copy whole.
- Are there projects next to the new project's folder, or named by the person, that were built from this
  blueprint or are similar? Read only their `docs/lessons.md`, `docs/decisions.md` and agent guide, and
  change nothing there. Newer lessons beat older ones in this blueprint.

## Ask what to include

Ask in small groups, using your question tool if you have one. For each question give a recommended
answer first and one line on what each choice adds or costs. Skip anything already answered or made
irrelevant by an earlier answer: with no backend, do not ask about environments or realtime updates.
Accept "use your defaults" at any point. Aim for about ten real questions. State the smaller defaults in
one list that the person can correct, instead of asking about each.

**A "no" leaves no trace:** no empty module, no disabled flag, no "for later" interface.

### Group 1: the product

| Question | Default |
|---|---|
| App name, package / bundle id, one sentence on what it does | must be asked |
| Who it is for: the public, a company's own staff, children | the public |
| Which platforms: Android, iOS, desktop, web, watch, a server module | Android and iOS |
| UI approach: native UI per platform, one shared UI, or a mix | native on Android and iOS; shared UI for desktop and web if chosen |
| First real feature to build as the working example | sign-in if there are accounts, else a small list and detail screen |

Explain the UI choice honestly. Native UI means each screen is written twice but feels right on each
platform and lets iOS developers work in Swift. Shared UI means one screen to write, but iOS does not
get Apple's own look, such as Liquid Glass, automatically. Also state the current stability level of
every platform the person picks, from the official docs, before they commit to it.

App ids are close to permanent once an app is in a store, so repeat them back and get them confirmed.
Ask whether this app replaces an existing store app. If it does, it must keep that app's ids, signing
identity and rising version numbers, and its users' data must survive the update.

### Group 2: look and reach

| Question | Default |
|---|---|
| Oldest OS versions to support | recommend from current usage data and what the chosen tools need |
| Light only, dark only, or both | both |
| Phone only, or tablets, foldables and resizable windows too | phone first, with layouts that do not break when resized |
| Languages, and right-to-left support | one language, with all text ready to translate |
| Android colours: fixed brand colours, or following the user's wallpaper | fixed if there is a brand, else following the wallpaper |
| Brand colours, fonts, app icon, prototype, or an existing design system | neutral: Material 3 Expressive theme on Android, system look on iOS, easy to rebrand |

### Group 3: data and backend

| Question | Default |
|---|---|
| Is there a backend? What kind of API, and where is its contract? | none: use local data, or sample data in the one place the API will later replace |
| Accounts: none, password, social sign-in, single sign-on, biometric unlock | none unless stated |
| Data: network only, cached for reading, fully offline, or local only with a database | network only with a backend, local only without one |
| Data that exists only on the device: backup, moving to a new phone, export | system backup, except for secrets |
| Realtime updates | no |
| Environments (development, QA, staging, production), with the **exact address** of each | one non-production and one production; none without a backend |

Call every address once, reading only, before the plan. An old document or an existing app can name one
that no longer works.

### Group 4: capabilities (choose any)

Push notifications, deep links, camera or scanning, file upload, background work, image loading,
payments, maps, crash reporting, analytics, feature flags, forced update, start-up performance profiles,
in-app environment picker for testers. Default: none, except crash reporting if the app goes to a store.
For anything that needs an outside service, ask which provider and who owns the account.

### Group 5: delivery and working style

**Always ask these three.** They touch every commit, and people rarely mention them until something is
already wrong:

| Question | Default |
|---|---|
| House rules for code, commits and pull requests: comments, punctuation, wording, attribution | comments are rare, and no tool or AI attribution |
| Where work is tracked, and how a ticket, a branch and a pull request belong together | issues on the git host: one issue, one branch, one pull request |
| What may start CI: every push, only pull requests that are not drafts, or only by hand. Is there a limit on paid minutes or storage? | pull requests that are not drafts; runs on paid or expensive machines by hand only |

House rules apply from the first commit and beat your own tool's defaults, including any signature it
adds to commits and pull requests.

The rest are mostly defaults to state, not questions to ask:

| Question | Default |
|---|---|
| Git host, main branch and branch naming | git with one main branch |
| CI: none, checks on pull requests, or checks plus store uploads | checks on pull requests |
| Reuse proven code from an existing project (name it), or start clean | start clean |
| Formatting and code checks | the official Kotlin and Swift style, with one standard tool each |
| Licence | private, no licence file |
| Library policy: stable only, beta allowed, or alpha allowed too | beta and release candidates allowed; alpha only when nothing more stable covers a real need |
| Which coding agents will work here | `AGENTS.md`, plus a pointer file for any tool that needs one |
| Keep `PROGRESS.md` as a hand-off file after setup | yes |
| May you commit as you go, and push? | local commits, one per milestone. Push only when remote CI needs it, to a working branch, never merged by you |

## Research, then show one plan

### Research from official sources

Use the web, not memory. Prefer kotlinlang.org, developer.android.com, developer.apple.com, official
sample projects, and each library's own docs and release notes. Use blog posts only to find official
pages. If an official page cannot be read, try its text version or the official repository, and mark
anything still unconfirmed in the plan.

For every area the person chose, find out:

- the currently recommended way, and whether it is stable, beta or experimental
- the latest version allowed by the library policy, and **which versions work together**: Kotlin, the
  build tools, compiler plugins, the UI toolkit, Xcode. Choose them together from the published
  compatibility ranges, not the newest of each, and let the skeleton build prove the set.
- for a beta: what it gives us over the stable option, its known problems, and how hard it is to replace
  later. Prefer the beta when it is the officially recommended direction or removes a workaround. When
  it gives us nothing extra, take the stable one. If official sources disagree, or the beta carries the
  whole app, name a fallback and prove the beta in the first milestone.
- whether it supports every chosen platform
- whether the platform already does it, so that no library is needed

These areas were changing quickly when this file was written, so look at them with fresh eyes and do not
assume the older answer is still right:

- the recommended module structure for KMP, and how the Android app and shared code must be separated
- how Kotlin is exposed to Swift, and how SwiftUI observes shared state and controls its lifetime
- navigation, on each platform
- how dependencies are connected in shared code
- Material 3 Expressive: which components, motion and shape APIs exist now, how stable they are, and
  whether the shared-UI version of the Material library has caught up with the Android one
- Apple's current design: what the newest SDK gives standard controls for free, the glass APIs for
  custom views, and which iOS version each needs
- the Android build plugin for multiplatform modules
- which official Android libraries now support other platforms
- start-up performance tools for each platform, if chosen
- current store rules: required OS targets, privacy declarations and permission texts

### Then show the plan

Keep it to what the person needs to say yes or no. The full detail goes in `docs/decisions.md`.

- the choices, in a short list
- the few technical decisions that shape the project: choice, stability, one-line reason
- the module list, with one line for each
- anything where current guidance made you differ from this blueprint, and why
- what must be installed, and what cannot be verified on this machine
- what you will push, which paid runs you will start, and the most they may cost before you ask again
- what a human has to do (accounts, signing, store setup, secrets)

Ask for one approval. After it, create `PROGRESS.md` as described in `blueprint.md`, save every decision
in `docs/decisions.md` with its version, stability, reason, source link and today's date, then read
`build.md` and start.
