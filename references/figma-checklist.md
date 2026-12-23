# iPhone Duo — Figma Checklist & QA Rubric

> Use this reference to reproduce the original project templates. For production adaptation, see [AdaptFlow rules](adaptflow-rules.md). Updated with iOS 27 HIG specs (Sept 2026) and battle-tested layout rules (v2.0.1–v2.0.7).

Use this when building or reviewing Duo layouts in Figma (or code). Labels: **Apple HIG** (official), **Template** (measured), **Recommended** (project rule), **Unverified** (needs validation). Run the acceptance checklist before handoff.

## Build gates (Figma)

### Canvas & dimensions

- [ ] Frame matches the selected **Template** canvas: inner landscape 951 × 669 · inner portrait 669 × 951 · outer landscape 678 × 466 · outer portrait 466 × 678.
- [ ] Physical @3x dimensions only used for hardware mockups: inner portrait 626 × 890 · inner landscape 890 × 626.
- [ ] Screen corner radii match Apple HIG: inner **43 pt** (all corners) · outer **50 pt** (trailing) / **3 pt** (hinge).
- [ ] Bezel/shadow/decorative camera artwork excluded from screen dimensions.

### iOS 27 Edge Rail (Liquid Glass)

- [ ] **Outer/Landscape Edge Rail:** 73 pt width with 11 pt margin. Content width: outer-portrait 382 pt · outer-landscape 594 pt.
- [ ] **Inner Landscape Edge Rail:** 75 pt width with 7 pt margin. Content width: 869 pt.
- [ ] **Inner Portrait:** Uses horizontal bars (no edge rail). Classic status bar at top + floating Liquid Glass Tab Bar at bottom.
- [ ] Rail anatomy correct (top to bottom): 37 pt camera/Dynamic Island → 30×30 pt Duo Status Ring → 48 pt Back button → 12 pt gap → 48 pt toolbar capsule → 48 pt tab capsule (ends 23 pt above bottom).
- [ ] **Edge Rail safe zone enforced:** `safeRight = targetWidth - railWidth - railMargin - 20`. No foreground content overlaps trailing Edge Rail.

### Liquid Glass rules

- [ ] Glass applied to control layer only (tab bars, toolbars, buttons, menus, sheets, navigation, search). Never cards, list rows, or content containers.
- [ ] No glass stacked on glass (renders muddy).
- [ ] Icons use authentic SF Symbol SVG vectors, never crude hand-drawn shapes.
- [ ] No yellow crease-zone annotation pills (optional subtle 1px dashed line only if explicitly requested).

### Legacy compatibility

- [ ] Top toolbar height = **84**; page margin = **20**.
- [ ] Inner portrait template with bottom tabs: reservation y = 856, height **95**, tab component 409 × 95 @ (130, 856). For a generated preset without bottom navigation, check the 24 pt project Home area and the final scroll item.
- [ ] Landscape/outer: right rail width **84** at the template x (inner-landscape 867 · outer-portrait 382 · outer-landscape 594).
- [ ] Rail group width **48**, offset **12** from the rail's left edge (not an 18/18 split).
- [ ] Reserved regions respected: inner-portrait top-right 134 × 84 @ (535,0) · inner-landscape 84 × 119 · outer-portrait 84 × 169 · outer-landscape camera 48 × 42.
- [ ] Fold band drawn at the correct orientation: landscape **vertical** x 455.5–495.5 · portrait **horizontal** y 455.5–495.5 (40 pt total).
- [ ] Insets not double-counted; overlapping reservations treated as a union.
- [ ] Scrollable content has end padding so the last interactive item clears floating navigation.
- [ ] Auto Layout used for real containment; Fill Container only where the parent supports it; guides are documentation, not constraints.

### Battle-tested layout rules (v2.0.1–v2.0.7)

- [ ] Legacy chrome detection uses strict height bounds: status bar ≤ 68 pt, bottom tab bar ≤ 115 pt.
- [ ] Full-page Auto Layout wrappers not mistakenly hidden as status bars (recursive check).
- [ ] For shorter targets (`targetHeight < sourceHeight`): no y compression by scaleY < 1; no nested Auto Layout children flipped to `layoutPositioning = ABSOLUTE`.
- [ ] Root-level foreground content shifted uniformly upward (`firstContentY - 22`) after hiding legacy status bar.
- [ ] For narrow targets (`safeRight < sourceWidth`): side-by-side images scaled proportionally with locked aspect ratio.
- [ ] Short CTA pills preserve compact width; hairline dividers maintain ≥ 8 pt below text; same-row siblings have ≥ 12 pt horizontal clearance.
- [ ] Full-bleed IMAGE fills keep `scaleMode: 'FILL'` when window widens.

## Acceptance checklist

### Geometry and spacing

- [ ] Screen dimensions match the selected template.
- [ ] Bezel dimensions are excluded.
- [ ] Standard margins use **20 pt** where applicable.
- [ ] Regular sheet content uses **16 pt** margins.
- [ ] Actual occupied toolbar and rail bounds take precedence over inconsistent guides.
- [ ] Insets are not counted twice.

### Navigation and tabs

- [ ] Inner portrait uses the specified **bottom tab** arrangement.
- [ ] Landscape and outer-display templates use the specified **side rail**.
- [ ] Destinations and task actions remain separate.
- [ ] Camera reservations are respected.
- [ ] Selected destination and tab order remain consistent across orientations.
- [ ] Safe regions share the page surface. Where an existing title and the status module fit on one row, measure the complete bounds of both before sharing the space.
- [ ] Each split window uses its available width. Reserve an outer-side inset only when the actual target window reports one or the preview explicitly simulates one.
- [ ] Touch targets are at least **44 × 44 pt** and do not overlap.
- [ ] ≤ 5 destinations and ≤ 4 contextual tools before overflow is reviewed.

### Fold handling

- [ ] The **40 pt** band uses the template's correct orientation.
- [ ] **Complete target bounds** — not only icon centers — avoid the band.
- [ ] Folded landscape sheet controls are checked individually (20.5 pt overlap region).
- [ ] Content is reflowed where necessary (not just a visible guide).
- [ ] The secondary pane has a task or a navigation purpose. Its surface and height follow its contents.
- [ ] In tabletop, move relevant task controls to the lower panel when possible and keep upper content independently scrollable. Check the last row against the real dock and Home indicator bounds.
- [ ] In chat frames, extend the screen surface behind the status region and around a centered composer. Give the scroll viewport and fixed composer separate bounds, and verify that a floating action can move without changing the viewport height.
- [ ] For a horizontal shortcut strip, keep each item in a single scrolling row. In Present, reach the last action and check that the composer and the final message remain usable.

### Sheets

Use the [overlay recipe](menu-overlay.md) and [acceptance CSV](../assets/overlay-acceptance.csv) for posture-specific Present checks.

- [ ] Sheet geometry matches the relevant posture frame.
- [ ] Outer landscape's **bottom-flush** exception is preserved or explicitly revised.
- [ ] Sheet controls use independent layout reservations (toolbar 76 / rail 76 / margin 16; outer-landscape uses actual 84).
- [ ] Modal background interaction is blocked appropriately.
- [ ] Closing from mid-scroll returns to the opener and keeps the same reading position. Selecting an entry scrolls only the intended content.
- [ ] The first and last menu items and the close control are reachable in short landscape. Check the actual prototype overlay destination.
- [ ] Long content, keyboard, and dismissal behavior are defined.
- [ ] Unsaved work survives presentation changes.

### Validation status

- [ ] Dynamic Type and long localized strings are tested.
- [ ] RTL behavior is tested against physical device reservations.
- [ ] Light and dark appearances are tested.
- [ ] The preview picker and its expanded menu have legible default, selected and focus states. Normal-sized labels reach 4.5:1 contrast against their own surfaces.
- [ ] Accessibility focus and reading order are tested.
- [ ] Posture changes preserve user state.
- [ ] Measured template facts and proposed project rules remain clearly distinguished.

## State continuity (across orientation/posture)

- [ ] Selected destination, navigation depth, selected list item preserved.
- [ ] Scroll position per region preserved.
- [ ] Form content, validation state, input focus/cursor preserved where feasible.
- [ ] Media playback position preserved.
- [ ] Active sheet task and draft state preserved.
- [ ] Orientation changes do **not** reset the app to its initial screen.
