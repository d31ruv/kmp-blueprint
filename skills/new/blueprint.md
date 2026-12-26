# KMP project blueprint

**How to use it (for the person):** open a coding agent in an empty folder and say "Read `blueprint.md`
and set up a new project with it", giving the path to this file. Keep the other files of this folder
beside it. Answer its questions, approve the plan once, and it builds the rest. You can add anything you
already know ("Android and iOS only, app name X, no push") and it will skip those questions.

**Last updated:** 2026-12-26. Everything below is written to the agent.

## Your job

Set up a new, production-ready Kotlin Multiplatform project that a team can start building features in
the same day. When you finish:

- every chosen platform builds, runs and shows one real working feature
- the architecture below is in place, and its most important rules are checked by the build
- `AGENTS.md` and a small set of docs let any person or agent continue without asking how things work
- nothing exists that the person did not choose or that the first feature does not need

This blueprint comes from four production KMP apps. It tells you **what must be true** and **what went
wrong before**. It deliberately does not name libraries, versions or plugins. Choosing those is your
job, from today's official documentation.

### How to decide things

1. **Official docs beat this blueprint, and this blueprint beats your memory.** If current Kotlin,
   Android or Apple guidance contradicts something here, follow the guidance and record the difference.
   This includes things this blueprint names. If a platform has replaced a design language, tool or
   pattern mentioned here with a newer official one, use the newer one. The older this blueprint is
   compared with today's date, the more you should re-check.
2. **The person's answers beat this blueprint's defaults.**
3. **Pick the simplest option that meets the requirement.** If two are close, take the one the official
   docs recommend, then the one with fewer dependencies.
4. **Never invent.** Do not guess a version, an API, an endpoint or a setting. Look it up or ask.
5. **Never claim something works because it compiled.** Run it, and say plainly what you could not run.

### When to stop and ask

Stop at two points: the questions and the plan approval, both in `plan.md`. Put everything that
needs a yes into that one approval, including tools to install on this machine. After it, work to the
end without check-ins. Stop again only if you are blocked, or if the next step would publish something,
cost money, delete existing work or need a secret.

## What to read, and when

This file holds what is always true. The rest is split by phase. Read each file in full when its phase
starts, not earlier: a setup is long, and rules read at the beginning are forgotten or dropped from your
context before you need them.

| When | Read |
|---|---|
| Now | this file, then `plan.md`: look around, ask, research, show the plan |
| The plan is approved | `build.md`: the order of work, what each area must achieve, known traps |
| Before the first theme or screen | `platforms.md`: design, touch feedback and traps of Android and iOS |
| Before writing the docs | `finish.md`: docs, the final checklist, the report, improving this blueprint |

### Keep your place in `PROGRESS.md`

Create `PROGRESS.md` in the project as soon as the plan is approved, before any code. Until setup is
done it holds:

- the current milestone and the next step
- the person's answers, house rules and corrections, in their own words
- what the approval covers, what it does not, and any limit on cost with the amount used so far
- what is verified, and what is not verified yet

Update it at every milestone and whenever the person decides something. Keep secrets and private details
out of it.

**If your context was cut or summarised, or you continue in a new session:** read this file,
`PROGRESS.md` and the file of the current phase again before doing anything else. Do not continue from
memory.

## Architecture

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

## Keep it simple (strict)

**Write the simplest code that meets the behaviour, the way a teammate reads it: top to bottom.**

A fade, written simply:

```kotlin
AnimatedVisibility(
    visible = visible,
    enter = fadeIn(tween(300)),
    exit = fadeOut(tween(300)),
) {
    Text(text)
}
```

The same fade, over-engineered. It also needs an enum and a holder class that are not shown:

```kotlin
val target = if (visible) FadeState.SHOWN else FadeState.HIDDEN
val transition = updateTransition(target, label = "fade")
val desiredAlpha by transition.animateFloat(label = "alpha") { if (it == FadeState.SHOWN) 1f else 0f }
val orchestrator = remember { FadeOrchestrator() }

LaunchedEffect(desiredAlpha) { orchestrator.syncTo(desiredAlpha) }

if (visible || orchestrator.alpha > 0f) {
    Box(Modifier.graphicsLayer { alpha = orchestrator.alpha }) { Text(text) }
}
```

Before writing a class, wrapper or state of your own, look for one call in the platform or library that
already does it. This holds for every language and layer, not only for screens.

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
| A full build path for a UI approach that no feature ever used | Build only the approach that was chosen |
| Tiny modules holding a few dozen lines | Merge into a neighbour until they earn a module |
| Library publishing set up in apps nobody consumes | Leave it out |
| Many separate custom build checks, each with its own code | A few checks, only for mistakes that would really hurt |
| Developer tools with real and empty twin versions for each build | Put them where release never compiles, with one entry point |
| View models and screens growing past 1,000 lines | Split by responsibility when a file covers a second job, usually well before 500 lines |
| Agent guides of around 500 lines, with the same long rules repeated | A short `AGENTS.md` with links to topic docs |
| Automation that counted sessions and blocked prompts | A short progress file and nothing else |
| The same foundation code copied into every new app, then fixed four times | If the person has several apps, reuse one proven source and note where it came from |
| Workarounds hardened again and again | Check whether the problem still exists, then remove the workaround |
| Rules kept after the reason was gone | Give a rule its reason, and delete it when the reason ends |

Before you call any milestone done, re-read what you added and ask: can this be deleted, inlined, or
replaced by something standard with the same behaviour?
