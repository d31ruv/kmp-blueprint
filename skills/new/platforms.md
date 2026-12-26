# Platform rules: design, touch and traps

Read this before the first theme or screen. Apply only what fits the chosen platforms and UI approach.

## Design and interface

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

## Platform traps we already paid for

Check whether each still applies to the tools you chose. If it does, handle it and put a line in
`AGENTS.md`. If it does not, leave it out.

### iOS

- A missing permission text or capability ends the app on a real device, while a simulator without that
  hardware or enrolment looks fine. Check every permission the app and its SDKs can reach.
- Privacy declarations must match what the app and its SDKs really do.
- Lazy lists of very uneven rows can freeze the app during fast scrolling.
- A third-party screen can take over a navigation or delegate hook you rely on.

### Android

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
