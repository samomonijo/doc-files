# UI/UX Guidelines

How the interface should look, behave and stay accessible. What each screen does is in [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md). The short code-level UI rules for assistants are in [AGENTS.md](../AGENTS.md); this file explains them.

## 1. Principles

[One line on the audience and device reality, for example phone on mobile data.]

- **Clarity and simplicity:** each screen has one main job and the next step is obvious.
- **Consistency:** reuse the same patterns and components.
- **Feedback:** every screen that loads data handles loading, empty and error states.
- **Responsive:** every device gets the same features. Do not build a separate mobile product.
- **Accessible:** readable text, enough contrast, keyboard-usable controls.
- **Restraint:** no decoration or animation that does not help the task.

## 2. Layout and navigation

- Public routes and signed-in routes, and which layout each uses.
- Where navigation items are defined; add items only for features in the product requirements.
- Every route sets a page title in the form `Page Name | [Product]`.
- On phones, stack content vertically and keep primary actions within thumb reach. Avoid page-level horizontal scrolling; wide tables scroll inside their own container. Use dynamic viewport units (`dvh`) rather than `vh` for full-height shells.

## 3. Visual design

- Name the design system or token source (for example `src/styles.css`) and the palette roles: primary, neutral surfaces, destructive. The starter values for colour, type, spacing, shape and motion live in [DESIGN.md](DESIGN.md); copy that file and change the primary colour per app.
- **Always use semantic tokens** in components, such as `bg-primary`, `text-muted-foreground`, `border-border`. Never raw colours or hex values. If a success or warning colour is needed, add a token.
- Light and dark themes both come from the tokens, if both are shipped.
- One font family, set globally. Add no other font without approval.
- Use the spacing and radius scale consistently. Selected, disabled, active, loading and focus states must look different from each other.

## 4. Components

Shared components live in `[path]`; feature-specific ones stay in their feature folder. List the shared pieces (dialogs, toasts, tables, skeletons, error boundary) so people reuse them. Never use browser `alert`/`confirm`; use the shared dialog.

Rules: small focused components; one component per file with a named export; `kebab-case` file names; stateful logic in hooks; add `cursor-pointer` to clickable controls.

## 5. Loading, empty, error and offline states

- **Loading:** skeletons or a spinner. Never a blank screen.
- **Empty:** one sentence of explanation and the next action.
- **Error:** plain language and a retry. Never show stack traces, database errors, keys or provider messages.
- **Offline:** show a banner when the connection drops, if the app depends on it.
- **After an action:** a short toast.

## 6. Accessibility

- Semantic HTML; labels tied to inputs; icon-only buttons have an accessible name.
- Everything works by keyboard with a visible focus ring.
- Never rely on colour alone for status; add text or an icon.
- Readable contrast in every theme. Tap targets large enough for thumbs.

## 7. Known deviations

List defects in the UI that contradict these rules, so they are fixed when the file is touched and not copied. Remove each line when fixed.
