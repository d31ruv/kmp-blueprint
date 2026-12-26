# Phase 2: build

## Build in this order

Finish and verify each milestone before the next, and update `PROGRESS.md` when you do. If a check
fails, fix the cause. Never disable the check to move on.

1. **Skeleton.** Every chosen app builds, installs and shows a screen that uses shared code. On iOS,
   prove the riskiest part now: shared state redraws SwiftUI, and shared work stops when the screen
   closes. If a beta fails here, switch to the fallback from the plan.
   Without a Mac, set up the remote iOS run first.
2. **Foundation.** Pinned tools, build setup, dependency rules, environments if any, and brand values
   mapped into each platform's theme. Read `platforms.md` before the first theme. Prove each build rule
   by breaking it once, then undo that.
3. **Core.** Only the networking, storage and session pieces the first feature needs, with tests.
4. **First feature, end to end.** Shared logic, screens on every platform, all states, tests, and
   navigation. Read `platforms.md` again if it is no longer in your context. This is the pattern
   everyone will copy, so make it the cleanest code in the project.
5. **Chosen capabilities.** One at a time, each working or cleanly turned off when not configured.
6. **Release build.** Make the optimised build for each platform, run it, and run the release check.
   Shrinking and optimisation cause failures that debug builds never show.
7. **CI**, if chosen and not already there. Run it for real once if you can. A check that has never
   passed proves nothing, and one early failure can hide others behind it.
8. **Docs**, using `finish.md`, then a fresh-clone test: copy the project to a clean folder and follow
   only the README.
9. **Simplicity pass** over the whole project, using the rules in `blueprint.md`.
10. **Final checklist, report and lessons**, using `finish.md`.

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

## Building iOS without a Mac

Skip this if a Mac is available. Without one, iOS can still be built and tested on a remote Mac runner.
Those minutes usually cost many times more than Linux ones, and nobody can watch the app, so both the
order and the proof change:

- **Remote runs come first.** The iOS workflow is part of milestone 1, not of milestone 7. An iOS app
  written completely before its first build hides one mistake behind another.
- **Agree on the limits in the plan:** pushing to a working branch, who starts a run, and the number of
  minutes after which you ask again. Note the minutes used in `PROGRESS.md`.
- **Do everything free first.** Compile the shared main **and test** code for iOS on this machine as far
  as the tools allow, and run all other checks, before each paid run.
- **Get the most from each run.** Later steps still run when an earlier one fails, so one run shows
  every problem. Keep the logs, the pictures and the generated Swift interface, which shows how Kotlin
  names really look in Swift. Let these files expire after a few days.
- **Turn what a person would watch into tests:** SwiftUI redraws when shared state changes, and shared
  work stops when a screen closes.
- **Capture every screen state as a picture** in one test: loading, content, empty, error and saved
  content, in light and dark and with large text. Open the pictures after **every** run that changes a
  screen. A passing UI test proves that a text exists, not that it can be read or is fully visible.
- **Say what is still unproven:** press feedback, motion, real devices, and any OS version the runner
  does not have. List these in the final report.

## What each area must achieve

Apply only the areas that were chosen. These are requirements. The solution is yours to research.
Design, components and touch feedback are in `platforms.md`.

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
- **Test the changes between states, not only each state.** A state can look right in a preview and fail
  when the app arrives there, for example when a notice is inserted above a list that keeps its scroll
  position. On a running app, go through: first start with no saved data; saved content, then a refresh
  that succeeds; saved content, then one that fails; error, then retry; offline, then online; and a new
  filter while the old one is loading.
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

- CI starts only from what the person chose, and files it keeps expire by themselves.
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

## Traps we already paid for

Check whether each still applies to the tools you chose. If it does, handle it and put a line in
`AGENTS.md`. If it does not, leave it out. Traps of a single platform are in `platforms.md`.

### Kotlin and Swift together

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

### Both platforms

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
