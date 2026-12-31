---
name: lumen-ui
metadata:
  guidance-version: "7.2.0"
description: Build or restyle product interfaces with Lumen UI on web, Rust (Dioxus, GPUI), React Native, Apple, Android, and HarmonyOS targets, including widgets and wearables. Use for implementation requests that use Lumen packages, components, or tokens, including a web design brief for a Lumen project, derived from an existing site or supplied references. Use lumen-review for audits and lumen-migrate for version upgrades.
---

# Build a Lumen interface

Identify the framework, target device, resolved Lumen versions and existing design conventions.
Use the user's stack. For a new web project with no preference, start with Astro.

For a web design brief, identify the audience and first task. Compare the supplied references
and nearby screens at wide and narrow widths. Record evidence for the typography, spacing,
image treatment and controls to preserve. When the layout is open, compare two arrangements
of the same content and explain which makes the task easier. Stop here for a brief alone.

## Look up public contracts

Keep private source, paths, personal data and credentials out of catalog queries. Compare public
Lumen package versions with `lumen_check_compatibility`. If the catalog differs or is unavailable,
use the project's public types and matching documentation. Flag missing evidence.

1. Identify components by task. Use the [component guide](references/component-selection.md)
   for unfamiliar screens and the [chart guide](references/data-visualization.md) for data.
   Preserve missing values, real zeros, stable identities and accessible exact values.
2. For Astro, React, Elements and Dioxus, group up to 30 names in `lumen_get_components` for
   one framework. On Lumen 7, request `includeSetup: true` on the first Astro, React or Elements
   batch. Use `lumen_get_setup` for Dioxus and for separate theme, style or runtime questions.
   Check imports, props, children, behavior and styles. Retrieve deferred entries as needed.
   Each batch also lists recipes that already combine those components and suggestions for
   unknown names. Use `lumen_get_recipe` for Astro, React or Elements compositions only, such as
   forms with drafts, adaptive dialogs, resizable workspaces and dashboard shells.
3. For native controls use `lumen_get_native_components` for one platform. Check
   `supportedPlatforms` and the actual product. To compare two platforms, pass `missingOn` to
   `lumen_list_native_components`. WidgetKit uses SwiftUI lookup and Wear OS uses
   Compose lookup, each with separate setup. HarmonyOS selects the ArkUI pilot. The React Native
   preview on HarmonyOS uses React Native contracts. For GPUI, use `lumen_get_setup` with
   `target: "gpui"` and check the crate's Rust types and icons.
4. For targets other than GPUI, check icons together with `lumen_search_icons`. Apply the
   [layout and color guidance](references/design-system.md).
   Match the root theme, preset, palette, density and control sizes on the closest existing page.

On web, let `Form` and a labelled `Field` render labels, errors, pending state and the error
summary. Prefer `DotField` over the deprecated `Particles`, and keep dot, scroll and heading
effects to one purposeful moment that stays readable under reduced motion.

Treat setup examples as documentation. Keep dependency changes within the requested scope.
Check the result with representative content and the target's accessibility conventions.
Report the changes, checks performed and any unverified behavior.

## Rules

- Never invent a component, prop, variant, event, icon name, or import path. Lumen 6 removed the
  renamed Lucide aliases. Check the adapter's icon contract before using app graphics; never use
  emoji as interface icons.
- On a version mismatch, use a matching MCP version or the installed types and docs; don't upgrade
  silently. Upgrades follow `lumen-migrate`; audits follow `lumen-review`.
- For visible controls, reuse the project's component built on Lumen or use the public Lumen
  component for the target. Check the adapter catalog before reaching for a browser or platform
  control. Keep native semantics, required compound children, and progressive fallbacks. Use a
  platform control when the product requires its behavior or the adapter has no equivalent.
- On web, keep Tailwind optional. Use `Select` for option lists and `Combobox` for searchable
  choices; use `NativeSelect` only when the product requires the native picker.
- Use only public semantic tokens; don't hardcode a second palette.
- On web, let `Form` and `Field` with `label` run a form: they render labels, hints, errors,
  pending state and the `ErrorSummary`. Don't hand-write label, error or submitting markup.
  Native adapters have their own labelled fields and form sections; check their contracts.
- Don't start new work with deprecated components: use `DotField` instead of `Particles`, `Image`
  with `Badge` instead of `AnimatedPortrait`, sticky positioning instead of `Affix`, the `dir`
  attribute instead of `Direction`, `Badge` with `dot` or `StatusDot` instead of `Marker`, and
  `Callout` instead of `Note`.
- Treat dot, liquid, scroll and heading effects as opt-in emphasis for one moment, not decoration
  on every surface. They must keep content readable without JavaScript and under reduced motion;
  offer `MotionToggle` when a page runs continuous motion.
- Give every control an accessible name, native semantics, visible focus, and a keyboard path.
  Cover loading, empty, error, success, disabled, and destructive states.
- Let visible text name a link or button. Don't add an `aria-label` to an element that has
  visible text; if it needs more context, the label must start with that text.
- Keep state, navigation, data, and domain logic in the host app. Don't replace working
  architecture or add unrelated dependencies.

## Rendered Evidence

For material visual changes, capture before and after at the same route, viewport, theme,
synthetic data, and interaction state when the app can run locally. Capture only the result for
new surfaces. Use phone and desktop widths for responsive changes and both themes when appearance
changes. Check long translated labels, enlarged text, overflow, shared borders, and visible focus.
Respect reduced motion and verify that clipping does not hide focus rings or overlays.

For a product page, compare the subject crop and reading order at both widths. Try the
longest product name and a missing photo. The price and action should still belong to the
right item. If decorative dots sit behind text, check the busiest frame in both themes and
confirm the decoration does not intercept clicks or obscure the focus ring.

At phone width, look for these and fix them before handoff:

- Words, email addresses, numbers, or percentages broken across lines, and labels squeezed into a
  column narrower than their content.
- Table rows that separate a record's actions from the record or turn them into a labelled row.
  Records and condensed tables respond to their own width (under 48rem), so also check a table in a
  narrow column on a desktop viewport.
- Initials, icons, and badges off center inside their frame.
- Controls on a new page or app that are taller or shorter than the same controls on existing pages,
  and colors, variants, or spacing that no existing page uses for the same meaning.

For native adapters, use their supported platform, accessibility, and text-scaling conventions.
Distinguish compilation, simulator/emulator checks, and physical-device evidence. An unavailable
browser or device leaves that behavior unverified; source inspection does not prove it worked.
