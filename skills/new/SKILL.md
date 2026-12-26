---
name: new
description: Set up a new Kotlin Multiplatform (KMP) project from scratch for Android, iOS, desktop or web. Asks what to include, researches current official docs, shows one plan, then builds the apps, architecture, tests and AGENTS.md. Use when the user wants to start, create, scaffold or bootstrap a new KMP or Compose Multiplatform project or app. Not for adding features to an existing project.
argument-hint: "[what you already know, e.g. Trail Notes, Android and iOS, no accounts]"
---

# Set up a new KMP project

1. Read [blueprint.md](blueprint.md) in full before doing anything else. It holds the rules that are always
   true, and says when to read the file of each phase:
   - [plan.md](plan.md): look around, ask, research, show one plan
   - [build.md](build.md): order of work, what each area must achieve, traps
   - [platforms.md](platforms.md): design, touch feedback and traps of Android and iOS
   - [finish.md](finish.md): docs, final checklist, report, improving the blueprint
2. Follow the phases in order. Work in the current folder unless the user names another.
3. Treat the details below as answers already given, and skip those questions.
4. If the folder has a `PROGRESS.md` from an unfinished setup, continue from there. After your context was
   summarised, read `blueprint.md`, `PROGRESS.md` and the file of the current phase again.

The files in this skill are an installed copy, so do not edit them. Save your suggested changes in the new
project as `docs/blueprint-feedback.md`.

Details from the user: $ARGUMENTS
