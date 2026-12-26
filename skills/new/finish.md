# Phase 3: document, check, report

## Agent and team docs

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

- **Simple first:** one pair of examples, simple and over-engineered, in the project's own language and
  toolkit. Do not repeat the rules in other files.
- **House rules:** exactly as the person gave them. They beat anything else in this list.
- **Tickets:** where work is tracked, and how a ticket, a branch and a pull request belong together.
- **Official docs first:** check current Kotlin, Android and Apple docs before inventing a pattern.
- **Comments are rare,** unless the house rules differ: only for something the next few lines cannot
  show, such as a server rule or a platform quirk. One line. Never restate the code.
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
| `PROGRESS.md` (if chosen) | Rewrite the setup notes: in progress, next, and the last three finished items. Delete it if not chosen, after its decisions are in the docs |

Add docs on environments, push, links or releases only if those were chosen. If the agent tools support
project skills, add one only for a multi-step job that repeats, such as adding a feature or making a
release.

## Finished means

- [ ] Every chosen platform was built and run, in both debug and release form
- [ ] The first feature works on each, including its loading, empty and error states and the changes
      between them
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
- [ ] The house rules hold in every file, commit and pull request text
- [ ] No unexplained wrapper, unused dependency, empty module or leftover sample code

End with a short report:

1. what was built, and how to run each app
2. what was verified, and exactly what was not and why
3. where you differed from this blueprint, and why
4. what a human still has to do
5. the best next step

If something is incomplete, say so first.

## Leave the blueprint better than you found it

This blueprint should improve with every project. After the final report:

1. List what you learned that would help the **next** project:
   - something here that is now outdated, with the official source that shows it
   - a trap or a decision that cost time and is not covered
   - something here that made the project heavier without helping
   - a question you should have asked, or one that was not needed
2. Save the exact edits you suggest in the new project as `docs/blueprint-feedback.md`, and show them to
   the person.
3. If this is the person's own original, not an installed copy, offer to apply them. When you do, update
   the "Last updated" date in `blueprint.md`.

Keep it useful:

- Write lessons in general terms. No company, customer, server or secret details.
- Still name no libraries or versions as choices. Those come from research each time.
- **Replace and merge before you add.** Remove anything the platforms have fixed. If the files
  keep growing, they are getting worse.
