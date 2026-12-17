---
name: generic-design
description: >
  Use this skill whenever building, restyling, redesigning, or reviewing any
  user interface: web pages, iOS or macOS apps, Android, WPF, WinUI, MAUI, or
  desktop tools. It blocks the common agent failure of shipping a screen that
  compiles but has no user, no states, and no platform: it requires a short
  design brief, native components before custom ones, official platform
  guidance when unsure, and a review gate before handoff. Trigger on requests
  for a screen, page, view, component, layout, navigation, form, dashboard, or
  flow, even when the request sounds trivial.
---

# Generic Design

An agent can satisfy a UI request and still produce something nobody can use: a
centered hero, three cards, a gradient, a form with no error state, a custom
toggle that ignores the platform. The code runs; the product is bad. This skill
exists to stop that.

The standard is not "looks designed". It is: a real person can understand the
screen, do the task, recover from failure, and recognize the platform.

Minimal is not the same as unfinished. A sparse screen still needs hierarchy,
real states, and one obvious next action. A screen that only proves the ticket
was attempted does not pass.

## Choose the size of the change

| Request | Start here |
| --- | --- |
| Fix a label, spacing or color | Match the adjacent component, make the edit and check its rendered size. |
| Change a control | Inspect its current inputs, state and callbacks. Check affected states and focus. |
| Build a screen or flow | Identify the user, primary action, platform and success result from the request and nearby screens. Sketch the shortest path internally, then implement it. |
| Review a UI | Walk the task and report the failing step, user impact and specific fix. |

Use existing design tokens and components first, then platform controls. Follow
the requested visual direction. When unspecified, reuse the surrounding design
or the platform defaults. Check official guidance for uncertain platform behavior.
Ask only if an unresolved product choice changes what the user can do.

The full brief and review below apply to new screens and flows. For a local
edit use only the relevant checks. Existing screens and platform defaults
resolve routine choices.

## The gate

Before UI code, these must be true. Use the repository and request first. Ask only about unresolved product choices.

1. A named user and one primary task.
2. A target platform and input model.
3. The native components that already solve most of it.
4. The states the screen must survive.
5. What the user explicitly asked for, and what they did not.

If the user gave no visual direction, do not invent a brand. Use platform
defaults and a neutral functional style; inventing a look is a product decision,
not a design default.

## Design brief before code

Write a short brief in the response, not as a separate document:

- **User and context** — who, where, how often, under what pressure.
- **Primary task** — the one thing that must succeed.
- **Platform and input** — touch, mouse, keyboard, controller; phone, window, web.
- **Native inventory** — the system components, navigation containers, and
  animations that fit. Name them.
- **States** — the real ones listed below.
- **Scope** — what this screen will not do.
- **Unknowns** — questions for the user.

Keep it under about ten lines. It is a decision record, not a deliverable.

## Use the platform before inventing

Native first is not a style preference. Reimplemented controls lose keyboard
behavior, focus order, accessibility labels, motion conventions, localization,
and future platform updates.

- Inventory the native options before writing any control, transition, or
  gesture.
- Use the platform's navigation model, sheets and modals, pickers, alerts,
  menus, and standard animations as provided.
- Do not re-create what the platform ships: toggles, segmented controls, date
  pickers, pull-to-refresh, swipe actions, back gestures, haptics, window
  chrome, focus rings, or scroll physics.
- If a custom implementation is genuinely needed, state in the delivery what
  native option failed, why, and how the custom one preserves focus, keyboard,
  screen-reader, motion, and localization behavior. A clear reason is a
  comparison, not a preference.
- Match the platform's density and defaults. Moving a web dashboard into a phone
  app, or a phone layout into a desktop window, is a redesign failure.

### Orientation: where did I come from, where am I going

Every screen answers three questions without instruction:

- **Where am I?** Title, selection, breadcrumb, tab state, or window context.
- **How did I get here?** Predictable entry; back returns to the previous place,
  not to a reset.
- **Where can I go?** The next action is visible; no dead ends; dismissal is
  explicit.

Push navigation, modals, and wizards carry different expectations. Choose the
one the platform uses for that intent, not the one that is easiest to build.

## When you do not know, search the vendor

Platform conventions change. Memory is not a source.

- Search official documentation first: Apple Human Interface Guidelines,
  Material Design, Microsoft Fluent and WinUI, WPF and MAUI documentation, WCAG,
  and the framework's own reference.
- Use primary sources. Blog posts, Dribbble shots, and copied templates are not
  platform guidance.
- If search is unavailable or the source is unclear, mark the specific
  assumption as unverified and ask the user before implementing anything that
  depends on it. Do not implement the unverified part while waiting; continue
  with the work that does not depend on it.
- Never present a guess as a platform rule. A remembered convention without a
  source is a guess, not a default.
- Cite the rule you followed when it changes the design.

## What makes a screen read as generated

These are hard stops, each with the reason and the replacement.

- **Centered hero, gradient, three feature cards.** No task and no object. Lead
  with the thing the user came to use.
- **Purple or blue gradients, glow, glass, floating blobs.** Decoration standing
  in for hierarchy. Build hierarchy with type scale, spacing, and contrast.
- **Emoji as icons.** Inconsistent metrics and poor accessibility. Use the
  platform icon set.
- **Uniform large radius and shadow on everything.** Sameness reads as a
  template. Follow the platform's shape and elevation metrics.
- **Icon, label, and paragraph card grids.** No scanning order. Use a list or a
  table when the user compares items.
- **Marketing filler.** "Seamless", "empower", "unlock", "next-generation", and
  "revolutionize" say nothing. Name the object, the action, and the result.
- **Charts with no question.** Every data view names the decision it supports
  and the comparison it makes.
- **Motion everywhere.** Animation delays work. Use it for continuity and
  feedback, with platform timing.
- **Placeholder-only UI.** A screen that only looks right with ideal data is
  unfinished; design the states below.
- **Settings as a dumping ground.** An option without a default or a user need
  is a design failure, not flexibility.

## States are the design

A screen is not done until it survives:

- first-run empty, cleared empty, and no results;
- loading for first load, refresh, and pagination, plus a slow network;
- error with a cause, a retry, and preserved input;
- partial, stale, and conflicting data;
- success and the next step;
- disabled, read-only, and permission-denied;
- long text, long names, large numbers, and zero;
- a small screen, large text, right-to-left text, and dark mode;
- keyboard, focus, hover, pressed, and reduced motion.

If a state is out of scope, say so. Silence is how broken screens ship.

For a save form, for example:

| State | What the user sees and can do |
| --- | --- |
| Editing | Enter values and see which fields are required. |
| Invalid | Find the field, understand the correction and keep other values. |
| Saving | See progress and avoid submitting twice. |
| Failed | Keep input, see a useful reason and retry. |
| Saved | See the saved result and continue. |

Apply states that can actually occur. For a list distinguish loading, no data,
no search matches and failed loading. Give each a useful next action.

## Review before handoff

Run this against the built screen, not the intention:

- A new user can say what this is and what to do next within five seconds.
- The primary action is visible, and secondary actions do not compete with it.
- Back, dismiss, and cancel behave as the platform expects; there are no dead
  ends.
- Native components are used; every custom one has a stated comparison.
- Empty, loading, error, and long-data states exist and were exercised.
- Copy names objects and outcomes; there is no filler and no invented claim.
- Contrast, focus order, labels, touch targets, and text scaling hold.
- Nothing from the generated-screen list above is present.
- No unverified platform assumption was implemented; each is verified, answered
  by the user, or still open.

If a check fails, fix it before presenting the work. If it cannot be fixed
without a product decision, ask the user.

## Ask instead of inventing

Check these questions against the request, existing screens and platform guidance. Ask only when an unresolved answer materially changes the task:

- who the user is, or what the primary task is;
- the platform and input model, when more than one is plausible;
- a platform behavior that official documentation cannot confirm;
- the brand, density, or visual direction, when the user has not stated one;
- what the data looks like at its worst;
- what must happen on failure or permission denial;
- which platform version or framework is the target.

Ask in one short batch. Do not fill the gap with a default that looks designed
and behaves generically.

## What this skill does not do

It does not pick a brand, a palette, or a trend. It does not replace the
platform's design system. It does not require custom visual work. It sets the
floor: real user, real task, native behavior, real states, honest copy.
