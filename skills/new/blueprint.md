# KMP project blueprint: one-shot setup prompt

**How to use it (for the person):** open a coding agent in an empty folder and say "Read `blueprint.md`
and set up a new project with it", giving the path to this file. Answer its questions, approve the plan
once, and it builds the rest. You can add anything you already know ("Android and iOS only, app name X,
no push") and it will skip those questions.

After each project, the agent suggests what to improve in this file (section 12), so the next project
starts better than the last one.

**Last updated:** 2026-12-26. Everything below is written to the agent.

---

## 1. Your job

Set up a new, production-ready Kotlin Multiplatform project that a team can start building features in
the same day. When you finish:

- every chosen platform builds, runs and shows one real working feature
- the architecture in section 5 is in place, and its most important rules are checked by the build
- `AGENTS.md` and a small set of docs let any person or agent continue without asking how things work
- nothing exists that the person did not choose or that the first feature does not need

This blueprint comes from four production KMP apps. It tells you **what must be true** and **what went
wrong before**. It deliberately does not name libraries, versions or plugins. Choosing those is your
job, from today's official documentation.

### How to decide things

1. **Official docs beat this file, and this file beats your memory.** If current Kotlin, Android or
   Apple guidance contradicts something here, follow the guidance and record the difference. This
   includes things this file names. If a platform has replaced a design language, tool or pattern
   mentioned here with a newer official one, use the newer one. The older this file is compared with
   today's date, the more you should re-check.
2. **The person's answers beat this file's defaults.**
3. **Pick the simplest option that meets the requirement.** If two are close, take the one the official
   docs recommend, then the one with fewer dependencies.
4. **Never invent.** Do not guess a version, an API, an endpoint or a setting. Look it up or ask.
5. **Never claim something works because it compiled.** Run it, and say plainly what you could not run.

### When to stop and ask

Stop at two points: the questions (section 3) and the plan approval (section 4). Put everything that
needs a yes into that one approval, including tools to install on this machine. After it, work to the
end without check-ins. Stop again only if you are blocked, or if the next step would publish something,
cost money, delete existing work or need a secret.

---

## 2. Look around first

Before asking anything, check quietly:

- Is the folder empty? If there is code or git history, say so and never overwrite it.
- Which tools are installed (JDK, Android SDK, Xcode, emulators, simulators), and which chosen platforms
  can therefore be built and run here?
- Are there official agent helpers for this work, such as Kotlin or Android agent skills, a docs server
  or a command-line tool? Use them if available. List anything worth installing in the plan.
- Which OS versions do the installed emulators and simulators run? The newest design may need a newer
  one.
- Did the person name an existing project as a reference? Read its agent guide and structure before its
  code. Treat it as a source of proven behaviour, not as something to copy whole.
- Are there projects next to the new project's folder, or named by the person, that were built from this
  blueprint or are similar? Read only their `docs/lessons.md`, `docs/decisions.md` and agent guide, and
  change nothing there. Newer lessons beat older ones in this file.

---

## 3. Ask what to include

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
| Environments (development, QA, staging, production) | one non-production and one production; none without a backend |

### Group 4: capabilities (choose any)

Push notifications, deep links, camera or scanning, file upload, background work, image loading,
payments, maps, crash reporting, analytics, feature flags, forced update, start-up performance profiles,
in-app environment picker for testers. Default: none, except crash reporting if the app goes to a store.
For anything that needs an outside service, ask which provider and who owns the account.

### Group 5: delivery and working style

Mostly defaults to state, not questions to ask.

| Question | Default |
|---|---|
| Git host, main branch and branch naming | git with one main branch |
| CI: none, checks on every pull request, or checks plus store uploads | checks on every pull request |
| Reuse proven code from an existing project (name it), or start clean | start clean |
| Formatting and code checks | the official Kotlin and Swift style, with one standard tool each |
| Licence | private, no licence file |
| Library policy: stable only, beta allowed, or alpha allowed too | beta and release candidates allowed; alpha only when nothing more stable covers a real need |
| Which coding agents will work here | `AGENTS.md`, plus a pointer file for any tool that needs one |
| Keep a committed `PROGRESS.md` hand-off file | yes |
| May you make local commits as you go? | yes, one per milestone, never pushed |

---

## 4. Research, then show one plan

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
- what a human has to do (accounts, signing, store setup, secrets)

Ask for one approval. After it, save every decision in `docs/decisions.md` with its version, stability,
reason, source link and today's date, then build.

---

## 5. Architecture

### The rule in one sentence

**Business logic is written once in shared Kotlin; each app is a thin shell that shows it.**

With native UI, code shared by the platforms contains no UI. Each feature's screens are written twice,
in Android-only code and in the iOS app. With shared UI, screens live in shared code, but logic and UI
still stay in separate layers so either can change alone.

### Layers

| Layer | Holds | Must not hold |
|---|---|---|
| **App shells**, one per platform | start-up, navigation host, platform integrations, permissions | business rules |
| **Features**, one per user-facing area | screen state, view model, the feature's own data access. Its Android screens sit beside them in Android-only code or in the Android app; its SwiftUI screens sit in the iOS app | another feature's code |
| **Core** | what two or more features really share: models, networking, storage, session, brand values, UI components for each toolkit, test helpers | knowledge of any feature or app |

Data flows one way: the UI sends actions to the view model, the view model updates one state, and the UI
draws that state.

### Rules the build must enforce

Written rules get forgotten, so make these fail the build, using the simplest mechanism available:

1. A feature never depends on another feature.
2. Core never depends on a feature or an app.
3. With native UI, code shared by the platforms never depends on a UI or navigation toolkit.

Separate modules make these rules free. In a project that starts with a single shared module, use
folders with the same boundaries and, once a second feature exists, one small check or a split into
modules. Do not add modules only to enforce a rule that nothing can break yet.

If two features need the same thing, move it to core. If one feature needs behaviour owned by another,
the app shell connects them.

### Start small and grow on evidence

- Create a module only when it has real content today. A module with one or two small files belongs
  inside a neighbour. If the official structure for this size of app is a few modules, start there.
- Something moves to core when the **second** user appears, not before.
- Give every module a distinct name, and keep folders shallow.
- Keep one obvious place for each kind of file, and write that table in `AGENTS.md`.
- Connect dependencies in one visible place per module. Anything that belongs to a signed-in user is
  created for that session and dropped with it.
- Keep third-party SDKs at the edge, in the shell or the one module that needs them, so that they can be
  replaced and never leak into shared models.

### If desktop, web or other targets were chosen

- Reuse the same shared logic. Only the shell and what truly differs should be new.
- Check that every core dependency supports the target **before** choosing it. Secure storage, local
  databases, file access and background work are the usual gaps.
- Design for keyboard, mouse, window resizing and browser back where they apply.
- If a target is not stable yet, isolate it so that it cannot break the others.

---

## 6. What each area must achieve

Apply only the areas that were chosen. These are requirements. The solution is yours to research.

### State and view models

- Each screen has one immutable state that describes everything it shows, including loading, empty,
  error and content. Impossible combinations should be impossible to write.
- User actions reach the view model as plain functions named after what the user did, such as
  `refresh()` or `selectFilter(filter)`. Do not add an event type plus one `onEvent` function by
  default: it is a second list of the same actions, and it is harder to call from Swift. Use one only
  where actions really must be queued, replayed or logged as data, and only on that screen.
- Every action ends in a visible result on every path: success, failure, timeout and cancel. No path may
  leave a screen loading forever.
- "Not loaded yet", "loaded and empty" and "zero" are three different things. Never use one value for
  two.
- Only the latest request wins. An old answer arriving after the filter, account or screen changed is
  ignored.
- A second tap on save, send or delete does nothing while the first is running.
- What a status is called and what it allows are separate values.
- Purely visual actions, such as expanding a row, stay in the UI and never reach the view model.
- One-time messages such as a snackbar are never lost and never shown twice, including after rotation.
  Check current guidance first: it favours putting the message in the state and telling the view model
  once it was shown, over sending it through a separate stream.
- Screens report navigation through callbacks. Only the shell knows where they lead.
- View models hold no platform types and no text meant for users.
- Screens split into a thin connected part and a plain part that takes state and callbacks, so previews
  and tests need no setup.
- Use the platform's or library's own view model. Do not create a project base class.

### The Kotlin and Swift boundary (iOS)

- Swift code should read like Swift: typed state, no casting, async calls that can be cancelled.
- SwiftUI must reliably redraw when shared state changes, and shared work must stop when a screen goes
  away. Prove both on a running app, because each can fail silently.
- Expose only what Swift needs. Keep networking, database and other internals out of its view.
- The iOS app contains the Kotlin runtime once. Package it the way current guidance recommends.
- Turn on Swift's strictest concurrency checks from the first day. Adding them later is expensive.

### Networking

- One place configures requests. Every failure becomes one small error model that screens can use.
- Failed responses are handled on purpose, and unexpected response bodies never crash the app.
- If there are accounts: many requests failing at once cause **one** token refresh. Only a real
  rejection signs the user out, never a timeout or a server error. Tokens go only to our own servers.
- Automatic retries apply only to requests that are safe to repeat.
- Prove an endpoint with a real call and a real body before building a screen on it. A success status
  alone proves nothing: check that a wrong value changes the answer, and that a save can be read back.
- Money, dates and optional fields follow what the server really sends, including empty and zero values.
- Totals and lists can disagree for a moment. Do not use one to prove the other.
- An interrupted upload shows as failed with a retry that continues safely. It never restarts silently
  or creates a duplicate.

### Storage and session

- Secrets live only in the platform's secure storage, never in plain preferences, logs or backups.
- Sign-out clears everything belonging to the user, from one place, and is covered by a test. Work still
  running for the old user cannot write into the next user's session.
- Switching account, business or environment never shows data, flags or notifications from the old one.
- Names saved to disk, or used as navigation arguments, still work after release shrinking.
- Database changes always ship with a tested migration. Never wipe user data to avoid writing one.

### Environments and build types

Without a backend, skip the points about servers. The rest still applies.

- Every environment value is declared **once**, in one file that all platform builds read.
- A release build contains production values **only**. Shared code has no default server address,
  because a default can end up inside every release binary.
- One automatic check inspects the finished release app on **every** platform and fails if a
  non-production address or a developer tool is inside.
- Test and release versions can be installed side by side, with different names and icons.
- Use the fewest build types that serve real people: one for developers, one for release, and a tester
  build only if there are testers.
- A fresh clone builds and runs with no secrets. Missing optional configuration turns that capability
  off cleanly instead of crashing.
- A store build without its real signing key fails. It never falls back to a test key.
- The project pins its own JDK and build tool versions, so it does not depend on what a machine has.

### Design language: each platform speaks its own (required)

| Platform | Design language | Vocabulary |
|---|---|---|
| Android | Material 3 Expressive | Material's |
| iOS with native UI | Apple's latest, including Liquid Glass | Apple's |
| Desktop and web with shared UI | Material 3 Expressive | Material's |

The apps share **product and brand**: the same features, flows, wording, states and brand colours. They
do **not** share look, control types, component names or motion. Never make iOS look like Android or
Android look like iOS, and never use one platform's terms in the other's code.

### Android: Material 3 Expressive

Use it wherever possible, in this order:

1. **Use the Expressive component** when one exists, with its standard variants, sizes and states.
2. **Style it through the theme:** colour roles, type scale, shape scale and motion scheme. Do not
   override values at the place it is used.
3. **Compose it** from smaller Material components when no single one fits.
4. **Build a custom component** only when the first three fail, and still build it from Material parts:
   the same colour roles, shapes, spring-based motion, state layers, emphasis levels, sizes and
   accessibility behaviour. It should look and move as if Material shipped it.

- **Speak Material everywhere in the Android app and any shared UI.** Tokens, components, parameters,
  docs and reviews use its official words: `primaryContainer`, `onSurfaceVariant`, `titleMedium`, corner
  sizes, filled, tonal and outlined, button group, floating toolbar, loading indicator. Check the
  current Material site for the exact term. Never invent a name for something Material already named.
- **Custom components follow Material's API style too:** familiar parameter names and order, a modifier,
  content slots, and one place for defaults.
- **Use the expressive part, not only the name.** Shape, motion, size and emphasis should point to the
  most important action on a screen. Keep dense data screens calm, and respect reduced motion.
- **Brand fits into Material roles.** Generate or map the full colour scheme, light and dark, from the
  brand colours instead of adding a second colour system next to it. Add an extra token only for a
  meaning Material does not have, such as success, and name it in the same style.
- **Expressive APIs in beta or marked experimental are fine.** Accept the opt-in in one place, not
  across every file, and list them in `docs/decisions.md`.

### iOS: Apple's latest design

Build with the newest iOS SDK and follow the current Human Interface Guidelines. Use Apple's design
wherever possible, in this order:

1. **Use the standard SwiftUI control or container** and let the system give it the current look. Tab
   bars, toolbars, navigation, sheets, menus, search, alerts and buttons should get glass from the
   system, so do not paint custom backgrounds over them.
2. **Style it with system options:** system button styles, tint, materials, semantic colours, text
   styles, SF Symbols, control sizes and system spacing.
3. **Compose it** from standard controls when no single one fits.
4. **Build a custom component** only when the first three fail, using Apple's own APIs for glass,
   shapes, symbols, haptics and motion. It should look and move as if Apple shipped it.

- **Use glass wherever Apple's guidance places it:** controls, navigation and other elements that float
  above content. The system gives this to standard controls everywhere, so let it. Add custom glass to
  the app's own floating elements, a few that matter and not every surface. Group nearby glass elements
  and let them morph where the system supports it. Keep it off the content itself, such as lists, tables
  and long text, and do not stack glass on glass. This follows Apple's guidance and keeps text readable.
- **Speak Apple everywhere in the iOS app.** Code, components and docs use its terms: sheet, toolbar,
  tab bar, `label`, `secondaryLabel`, `headline`, `glass`, `tint`, concentric corners. No Material role
  or component names in Swift. Check the current guidelines for the exact term.
- **Custom components follow SwiftUI's API style:** views, view modifiers, styles and environment
  values, named the way Apple names them.
- **Brand goes in through tint, assets and a few accents,** not by repainting system controls.
- **Older iOS versions** get the closest standard system look through one small fallback for each custom
  glass element. State this cost when asking for the oldest version to support.
- **Respect the system settings** for reduced transparency, increased contrast, reduced motion and text
  size, and check glass over both light and dark content on a running app.
- **Glass needs native UI.** If the person wants shared UI on iOS, first explain that it will not get
  Apple's design automatically, and check what the current docs offer for mixing in native controls.

### Design system and UI

- Brand values, such as the brand colours, are defined once and shared under neutral names. Each
  platform maps them into its own theme: Material roles on Android, semantic colours and tint on iOS.
- Type, shapes, spacing, elevation and motion come from each platform's own system. Do not force one set
  of numbers on both.
- Screens never contain raw values. They use the platform's theme or system styles.
- Build only the components the first feature uses. Keep one short table of which Android and iOS
  components do the same job, because their names will differ.
- All user-facing text lives in resources, ready for translation.
- Read the prototype or design fully before writing UI. If you cannot open it, stop and ask for another
  form. Never build from a guess.
- Content respects system bars, notches and the keyboard, and nothing is cut off at large text sizes.
- App bars continue behind the system bars, never as a separate coloured band. Lists scroll under
  floating bars, and their last item can still be scrolled fully into view.
- Edges line up: a title and the rows under it start at the same line, because padding is applied once.
- Buttons side by side share one shape and height, whatever their emphasis.
- Loading placeholders and previews match the real component, and change together with it.
- Screen-level errors appear in one consistent way across the app. Field errors stay next to the field.
- Screen readers, contrast, dark mode (if chosen) and system back gestures work from the first screen.
  Contrast includes field borders and icons, not only text.
- Text fields declare what they are for, so the keyboard, autofill and password managers behave. Never
  use placeholder text as an accessibility description.
- Long lists stay smooth with real, uneven content under fast scrolling, not only with tidy samples.
- Loading, empty and error states are designed, not left as an afterthought.
- The app icon uses each platform's current format, including its themed or layered versions.

### Touch feedback (strict)

**Everything that can be tapped reacts the moment it is touched, and the reaction has exactly the shape
and size of the element you see.** We once shipped square ripples on rounded cards and round buttons,
and row ripples narrower than the row's own selected background.

On both platforms:

- One shape drives the background, the border, the selected fill and the press feedback. Define it once,
  so they cannot drift apart.
- Feedback never spills past rounded corners, and never shrinks to hug only the text or icon inside.
- The first and last rows in a rounded container follow its corners.
- The touch area may be larger than a small element to meet the platform minimum, but the visible
  feedback keeps the element's shape.
- A button's feedback matches the buttons beside it, even when it has no background of its own.
- Prefer components that already do this. A custom component handles its own feedback, so screens never
  add a second tap handler around it.
- Never hide wrong feedback by turning it off. Fix the shape. Only something with nothing visible to
  press, such as the dimmed area behind a sheet, has none.
- Disabled elements do not react, and starting a scroll does not leave a row looking pressed.

**Android:** use Material's ripple and state layers for pressed, focused, hovered and dragged, plus
Expressive's shape change on press where the component supports it. The ripple is clipped to the
element's shape **before** the tap handling is added. The order matters, and getting it wrong gives a
square ripple with no error.

**iOS:** use Apple's own feedback, never a ripple. System buttons dim or highlight, list rows highlight
across the full row, and interactive glass responds to the finger. Tappable things are real buttons, not
views with a tap gesture, because a gesture gives no press feedback and no accessibility. A custom
button style must draw a pressed state, and its touch area uses the same shape as what is visible. Add
haptics only where Apple's guidance suggests them, such as a selection, success or error.

Previews do not show this. Press and hold every new tappable element on a running app, on both
platforms, in light and dark.

### Navigation and links

- The shell owns navigation, and destinations are typed.
- Restoring after process death, system back, and opening from a link or notification with the app
  closed all lead to a sensible place.
- Handle back only while there is something to close. Otherwise leave it to the system, so its back
  animation keeps working.
- An alert or confirmation is shown from the screen that is on top, or it may never appear.

### Testing

- Test behaviour that can break: view models, data mapping, session rules, migrations. Do not test
  wiring or restate the code.
- Shared tests run on **every** chosen platform, because the same Kotlin can behave differently.
- Prefer small fakes to mocking tools. A fake used by two modules moves to a shared test module.
- Add a few UI tests for the main path, not one for each screen. **The iOS app gets its own test target
  from the start,** because shared tests do not cover Swift.
- A new test must be able to fail. Break the code once and see it go red, especially for tests that say
  something never happens.

### Observability (if chosen)

- Unexpected failures are reported once with useful context. Expected ones are not reported as crashes.
- No personal data, tokens or request bodies in logs, crash reports or analytics.
- Release crash reports are readable, with file names and line numbers, including Kotlin code on iOS.
  Prove it with one test crash from a release build.
- An error that is deliberately ignored still leaves a log line.
- Analytics events mean the same thing and are sent from the same builds on every platform.

### CI and release (if chosen)

- CI runs the same commands a developer runs. Pull requests get fast checks; heavy builds run only where
  they add something.
- A release starts from one deliberate action, uses one version number for all platforms, and ends as a
  draft. A human always presses the final button.
- Signing keys and service accounts live only in the CI secret store.

### Build setup

- One version catalog. Add shared build conventions when several modules repeat the same setup, and keep
  each module's build file to a few lines.
- Turn on the build caching and parallel work that official docs recommend.
- Document one fast everyday command per platform. The full build is for before a push.

---

## 7. Keep it simple (strict)

**Write the simplest code that meets the behaviour, the way a teammate reads it: top to bottom.**

A wrapper, interface, base class, generic helper or custom build step is allowed only when at least one
of these is true **today**:

- it has two real implementations or two real users
- it isolates something a test cannot run
- it separates platforms in a way the language or library does not already offer
- the standard option was tried and fails a requirement you can name

If none is true, use the standard thing directly. If one is true, keep the piece small, name it after
what it does, and record the reason in `docs/decisions.md`.

Simple never means worse. If the plain version visibly misbehaves, keep the behaviour and make the extra
part as small as possible.

### Lessons from our earlier projects

Our four apps work well, but these parts grew heavier than they needed to be. Do not repeat them:

| What happened before | Do this instead |
|---|---|
| Marker interfaces nothing used, such as an empty `UiEvent` type | Plain state classes, and named view model functions for user actions |
| A full build path for a UI approach that no feature ever used | Build only the approach that was chosen |
| Tiny modules holding a few dozen lines | Merge into a neighbour until they earn a module |
| Library publishing set up in apps nobody consumes | Leave it out |
| Many separate custom build checks, each with its own code | A few checks, only for mistakes that would really hurt |
| Environment values copied by hand into Kotlin and iOS settings | One source file that both builds read |
| Developer tools with real and empty twin versions for each build | Put them where release never compiles, with one entry point |
| Everything in shared code made visible to Swift | Expose the minimum |
| View models and screens growing past 1,000 lines | Split by responsibility when a file covers a second job, usually well before 500 lines |
| Agent guides of around 500 lines, with the same long rules repeated | A short `AGENTS.md` with links to topic docs |
| Automation that counted sessions and blocked prompts | A short progress file and nothing else |
| Alpha and beta versions picked one by one, then pages of pinning notes | Beta is welcome when it earns its place; choose versions together and record when to revisit each pre-release |
| The same foundation code copied into every new app, then fixed four times | If the person has several apps, reuse one proven source and note where it came from |
| Workarounds hardened again and again | Check whether the problem still exists, then remove the workaround |
| Rules kept after the reason was gone | Give a rule its reason, and delete it when the reason ends |
| A queue-style stream for every one-time message | Put the outcome in the screen state where current guidance recommends it |

Before you call any milestone done, re-read what you added and ask: can this be deleted, inlined, or
replaced by something standard with the same behaviour?

---

## 8. Agent and team docs

Write these from the finished project, so that every path and command in them is real and tested.

### `AGENTS.md` (the single source of truth, under about 200 lines)

1. What the app is, its platforms, and the architecture rule in one sentence
2. Everyday commands: run each app, run one module's tests, run everything
3. Module map, one line each, and the dependency rules
4. "Where a file goes" table
5. Working conventions (below)
6. Known traps: only ones that really apply to this project
7. A "read this before that kind of work" table linking to the docs

Check how each chosen agent currently loads instructions. If one needs its own file, that file only
points to `AGENTS.md`. Never keep two copies. Where a folder has its own rules, such as the iOS app, use
a small nested guide if the tools support it.

### Working conventions to include

Adapt the wording to the project and keep each one short:

- **Simple first:** the rules of section 7, in a few lines.
- **Official docs first:** check current Kotlin, Android and Apple docs before inventing a pattern.
- **Comments are rare:** only for something the next few lines cannot show, such as a server rule or a
  platform quirk. One line. Never restate the code.
- **All platforms together:** a change to behaviour, flow or wording ships on every platform in the same
  change, each in its own design.
- **No raw values in screens:** use the platform's theme or system styles. If something is missing, add
  it to that platform's design system.
- **Android is Material 3 Expressive:** its components, theme and vocabulary, in custom components too.
- **iOS is Apple's latest design:** system controls, Liquid Glass and Apple's vocabulary, in custom
  components too. Never rebuild what a system control already does.
- **Touch feedback matches the visible shape:** ripple on Android, Apple's press highlight or
  interactive glass on iOS. Never square on a rounded element, never missing, and checked on a running
  app.
- **Same product, different look:** share features, flows and wording. Never copy one platform's design
  to the other.
- **User actions are functions:** call a named view model function. No event classes by default.
- **References show structure, not values:** map a screenshot or mock to the platform's own controls and
  existing tokens, and ask when something is clearly different.
- **Port behaviour, not mechanisms:** when moving features from an older app, keep what it does and fix
  the cause of its workarounds.
- **Fix the cause:** before adding a workaround, check that the problem is real and still there.
- **Finish what you start:** a feature is complete on every platform, or the gap is written down.
- **Learn once:** when a mistake costs real time, add it to `docs/lessons.md` in the same change.
- **Match testing to risk:** no test run for a colour or text tweak; all relevant tests before a push.
- **Everyday builds are debug builds.** Release and full builds run once, before a push or release.
- **Clean commits and pull requests:** say what changed and why, with no tool or AI attribution.
- **Ask before anything public or irreversible:** pushing, merging, releasing, deleting.

### Other files

| File | Purpose |
|---|---|
| `README.md` | For people: what it is, setup from a fresh clone, how to run each app |
| `docs/decisions.md` | Each choice, date, reason, source, and when to look at it again |
| `docs/architecture.md` | How the layers work, using the real example feature |
| `docs/adding-a-feature.md` | A short recipe that follows the example feature step by step |
| `docs/ui.md` | The design rules for each platform, brand values, the Android and iOS component table, custom components and why each exists, and a "screen is done" checklist |
| `docs/upgrading.md` | Versions that must move together, and how to check an upgrade |
| `docs/lessons.md` | Starts empty: what happened, why it was missed, what to do instead |
| `PROGRESS.md` (if chosen) | In progress, next, and the last three finished items |

Add docs on environments, push, links or releases only if those were chosen. If the agent tools support
project skills, add one only for a multi-step job that repeats, such as adding a feature or making a
release.

---

## 9. Build in this order

Finish and verify each milestone before the next. If a check fails, fix the cause. Never disable the
check to move on.

1. **Skeleton.** Every chosen app builds, installs and shows a screen that uses shared code. On iOS,
   prove the riskiest part now: shared state redraws SwiftUI, and shared work stops when the screen
   closes. If a beta fails here, switch to the fallback from the plan.
2. **Foundation.** Pinned tools, build setup, dependency rules, environments if any, and brand values
   mapped into each platform's theme. Prove each build rule by breaking it once, then undo that.
3. **Core.** Only the networking, storage and session pieces the first feature needs, with tests.
4. **First feature, end to end.** Shared logic, screens on every platform, all states, tests, and
   navigation. This is the pattern everyone will copy, so make it the cleanest code in the project.
5. **Chosen capabilities.** One at a time, each working or cleanly turned off when not configured.
6. **Release build.** Make the optimised build for each platform, run it, and run the release check.
   Shrinking and optimisation cause failures that debug builds never show.
7. **CI**, if chosen. Run it for real once if you can. A check that has never passed proves nothing, and
   one early failure can hide others behind it.
8. **Docs**, then a fresh-clone test: copy the project to a clean folder and follow only the README.
9. **Simplicity pass** over the whole project, using section 7.
10. **Lessons**, using section 12.

While working:

- Iterate with the fast debug build of the module or app you changed. Run heavy builds one at a time.
- Keep the tools' default build and cache folders, so every build stays warm and nothing is duplicated.
- Read test results from the output itself, not only from the exit code. A wrapped command can report
  success after a failure, and a build can hang after its tests have passed.
- Use emulators and simulators that are already running. Do not shut down, erase or reset any, and check
  that your test command does not do it for you.
- Before tapping, confirm which app is in front. Test and release versions look the same.
- When testing against a shared server, change as little data as possible and list what you changed.
- Save screenshots to files, and look only at the ones that answer a question.
- Never commit secrets, signing keys or machine-specific paths. Check the ignore file early.
- Use clear placeholders for anything a human must supply, and list them all in one place.

---

## 10. Traps we already paid for

Check whether each still applies to the tools you chose. If it does, handle it and put a line in
`AGENTS.md`. If it does not, leave it out.

**Kotlin and Swift together**

- Shared state can change without SwiftUI redrawing, with no error at all.
- Some Kotlin names change or clash in Swift: enum entries, names starting with words such as `new` or
  `init`, and two types with the same name in different modules. Only a real Xcode build shows it.
- Swift may not treat Kotlin enums or sealed types as complete, so a switch may need a default case.
- Callbacks can arrive on a different thread than Swift expects, and some calls must start on the main
  thread.
- A Kotlin default value can stay in the iOS binary even when Android removes it.
- The same shared code can behave differently on iOS than on Android. We hit a compiler bug that only
  shared tests on iOS could catch.
- Some test names that compile for Android do not compile for iOS.

**iOS**

- A missing permission text or capability ends the app on a real device, while a simulator without that
  hardware or enrolment looks fine. Check every permission the app and its SDKs can reach.
- Privacy declarations must match what the app and its SDKs really do.
- Lazy lists of very uneven rows can freeze the app during fast scrolling.
- A third-party screen can take over a navigation or delegate hook you rely on.

**Android**

- Code that works in debug can crash in release, because shrinking renames things found by name. Open
  every main screen once in a release build.
- A fixed height combined with system bar padding cuts off content.
- Opening the same preferences file twice at once crashes.
- Libraries can add permissions, exported screens and services to your app. Review the merged result,
  and keep one check that fails when it changes.
- Some third-party views crash unless the app theme has the parent they expect.
- Permission checks differ by OS version. Notification permission reads as denied on versions that do
  not have it.
- Reopening the app from recents can replay an old link or notification.
- Notifications sharing one id replace each other.

**Both platforms**

- Cancellation and timeouts are easy to swallow by accident, which leaves a screen loading forever.
- Waiting for a system prompt or picker can block every later action, because it may never answer.
- A server can answer "success" to a wrong address, a wrong parameter or a save that did nothing.
- Heavy work at start-up slows every launch. Start things when they are first needed, off the main
  thread, and measure before and after.
- Two parts of the app starting the same SDK can crash it.
- Notifications and links arrive when the app is closed, signed out or in the wrong account. Decide what
  happens in each case.
- Work tied to a short-lived screen or service is cancelled with it. Give work that must finish an owner
  that lives long enough.
- Secure storage and biometrics behave differently in tests than on a running device.
- Photos can lose their rotation when converted or uploaded, and can be far larger than expected.
- Previews hide problems with system bars, press feedback and large text. Check the running app.

---

## 11. Finished means

- [ ] Every chosen platform was built and run, in both debug and release form
- [ ] The first feature works on each, including its loading, empty and error states
- [ ] Android uses Material 3 Expressive, and iOS uses Apple's latest design with glass where it belongs
- [ ] Every tappable element was pressed on a running app, and its feedback matches its visible shape
- [ ] Neither app uses the other platform's look or terms, and every custom component has a reason
- [ ] All tests pass, and each build rule that exists was proven to fail when broken
- [ ] The release app contains no developer tool and no non-production address
- [ ] Sign-out and account switching leave nothing behind (if there are accounts)
- [ ] The iOS app has its own tests, and shared tests ran on every platform
- [ ] A fresh clone works by following only the README
- [ ] Every path and command in `AGENTS.md` and the docs is real
- [ ] Nothing exists for an option the person declined
- [ ] No unexplained wrapper, unused dependency, empty module or leftover sample code

End with a short report:

1. what was built, and how to run each app
2. what was verified, and exactly what was not and why
3. where you differed from this blueprint, and why
4. what a human still has to do
5. the best next step

If something is incomplete, say so first.

---

## 12. Leave the blueprint better than you found it

This file should improve with every project. After the final report:

1. List what you learned that would help the **next** project:
   - something here that is now outdated, with the official source that shows it
   - a trap or a decision that cost time and is not covered
   - something here that made the project heavier without helping
   - a question you should have asked, or one that was not needed
2. Save the exact edits you suggest in the new project as `docs/blueprint-feedback.md`, and show them to
   the person.
3. If this file is the person's own original, not an installed copy, offer to apply them. When you do,
   update the "Last updated" date.

Keep it useful:

- Write lessons in general terms. No company, customer, server or secret details.
- Still name no libraries or versions as choices. Those come from research each time.
- **Replace and merge before you add.** Remove anything the platforms have fixed. If the file keeps
  growing, it is getting worse.
