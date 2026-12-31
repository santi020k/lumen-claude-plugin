---
name: lumen-review
description: Review an existing Lumen interface or proposed UI change for component contracts, setup, semantic tokens, accessibility, and responsive behavior. Use for requested Lumen UI audits and reviews.
---

# Review a Lumen interface

## Check public contracts

Keep project paths, private source, personal data and credentials out of public catalog queries.
Use `lumen_check_compatibility` with public Lumen versions. When they match, check web and Dioxus
contracts with `lumen_get_components` or native contracts with `lumen_get_native_components`.
For GPUI, use `lumen_get_setup` with `target: "gpui"` and verify the crate's public Rust types.
If versions differ or the catalog is unavailable, use matching public types and documentation.

## Inspect the requested surface

Review only the requested surface. Leave files and dependencies unchanged. Identify the target
platform and resolved versions. Compare the implementation with matching public types and the
project's existing components. Distinguish source observations from rendered evidence.

Check public imports, required children, event handling and style ownership. Look for duplicate
controls and broken fallbacks. Check Astro enhancement and cleanup, React state and focus,
Elements registration, Dioxus styles and theme, or the native provider and target availability.
Check the separate products for widgets and wearables. Flag hand-written form labels, errors or
pending state that `Form` and `Field` already provide, and deprecated components such as
`Particles`, `Affix` or `Note` in new work. Check that dot and scroll effects keep content
readable without scripts, under reduced motion and in forced colors.

Follow the user's first task at wide and narrow widths. Compare the result with the supplied
brief and nearby pages. Try long text, missing images and extra records. Flag a repeated layout
or animation only when it obscures priority, separates an action from its item or delays input.
For charts, verify missing values, real zeros, exact data and keyboard inspection.

Report findings by impact. Give the location, affected state, observable consequence and
smallest useful fix for each. Say when no actionable issues remain. List evidence and checks
that could not be performed.

## Interactions

- Overlays: open from the trigger, confirm initial focus, traverse focus with the keyboard,
  close with Escape and the visible close action, and verify focus returns to the trigger.
  Check nested dismissal when the changed surface includes nested overlays. On native targets,
  use the platform's supported focus and dismissal paths, including system back or remote actions.
- Forms: verify labels and error associations, invalid submission, pending and successful
  submission, and recovery from failure. Preserve entered values when validation fails or a
  supplemental surface closes, unless the requested product behavior intentionally resets them.
- Navigation and selection: verify keyboard activation, active/selected announcements, and
  the destination or application callback. Check pointer and touch paths where supported.
- Web `Select`: with the framework runtime enabled, verify the enhanced list, keyboard paths,
  focus, mobile layout, and the native fallback. A missing runtime is not a reason to switch to
  `NativeSelect`.
- Async content: verify the relevant loading, empty, error, and recovery states. Keep retry,
  persistence, and authorization policy in the consumer.
- Charts: verify real zeros, missing values, unique identities, readable exact values, and
  supported keyboard inspection. Read the visualization reference for encoding-specific checks.
- Adaptive overlays: follow the same task in the desktop dialog and phone sheet. Open the
  keyboard on the last field, show a validation message and scroll to the actions. Check that
  the focused field and its feedback stay visible above the keyboard and any pinned footer.
- Motion: reverse an expanding panel mid-transition, change steps quickly and jump directly
  to a section by anchor. The final content, selection and focus should match the last input.
  Enable reduced motion during playback and check that no heading or action stays hidden.
