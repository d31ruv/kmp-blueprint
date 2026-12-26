# KMP Blueprint

A skill that sets up a new **Kotlin Multiplatform** project the way an experienced team would. It asks what you want, researches today's official docs, shows you one plan, then builds the apps, the architecture, the tests and the `AGENTS.md`.

It is a set of instructions, not a template. There is no sample code to go stale and no list of library versions. The blueprint says **what must be true** and **what usually goes wrong**, and the agent picks the current tools for it every time.

It comes from building and running four production KMP apps.

## Install

In Claude Code:

```
/plugin install kmp-blueprint --marketplace d31ruv/kmp-blueprint
```

Or from a shell:

```
claude plugin install kmp-blueprint --marketplace d31ruv/kmp-blueprint
```

Then open Claude Code in an empty folder and run:

```
/kmp-blueprint:new
```

You can include anything you already know, and it skips those questions:

```
/kmp-blueprint:new Trail Notes, com.example.trailnotes, Android and iOS, no accounts
```

Asking in plain words works too: "set up a new KMP project for a hiking notes app".

### Other coding agents

The blueprint is plain Markdown in [`skills/new`](skills/new). Copy that folder next to an empty one and tell your agent:

> Read `blueprint.md` and set up a new project with it.

It starts with `blueprint.md` and reads the other files when their phase begins.

## What happens

1. **It looks around.** Which tools are installed, and what can be built and run on this machine.
2. **It asks what to include.** Platforms, native or shared UI, backend, accounts, offline, push, CI, your house rules and more. Every question has a recommended answer. Anything you decline leaves nothing behind.
3. **It researches.** Current Kotlin, Android and Apple guidance, and a set of versions that work together.
4. **It shows one plan** with sources, and waits for your approval.
5. **It builds and checks**, milestone by milestone, running the apps and not only compiling them. It keeps its place in `PROGRESS.md`, so a long setup can continue in a new session.
6. **It reports** what works, what it could not verify, and what is left for you.

## What it cares about

- **Shared logic, thin apps.** Business logic once in Kotlin. Features never depend on each other, and the build enforces it.
- **Each platform looks like itself.** Material 3 Expressive on Android. Apple's latest design, including Liquid Glass, on iOS. Same product, brand and wording on both.
- **Simple first.** No wrapper, interface or module without a reason that is true today.
- **Real verification.** Release builds, sign-out, touch feedback, large text and a fresh clone are all checked.
- **Good hand-off.** A short `AGENTS.md`, a decision log and a lessons file, written from the finished project.

## Requirements

- An empty folder and a coding agent with web access
- The usual tools for your platforms: a JDK and the Android SDK for Android, a Mac with Xcode for iOS, or a remote Mac runner such as the ones on GitHub

Building a whole project is a long task and uses a fair amount of your plan's usage.

## Make it better

At the end of each project the agent suggests changes to the blueprint in `docs/blueprint-feedback.md`. If one would help everyone, open an issue or a pull request. Please keep it general, name no libraries or versions as fixed choices, and prefer replacing a line to adding one.

## License

[MIT](LICENSE)
