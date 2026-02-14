# Modern UI: Activity Bar Pill & Circle Active Indicator

## Goal

Redesign the Activity Bar (Primary Side Bar icon column) so that:

1. The **top group** of view container icons (Explorer, Search, SCM, Run & Debug, Extensions, etc.) is wrapped in a rounded **pill-shaped container** with a subtle background.
2. The **bottom group** (Accounts, Settings/Manage) gets the **same pill treatment**.
3. The **active/selected icon** is indicated by a **circular border** around just that icon (instead of the current thin vertical bar on the left/right edge).
4. The active icon's foreground goes **full brightness** (white in dark themes), inactive icons remain dim.

This is a visual/CSS-focused change with minimal DOM modifications and no functional behavior changes.

---

## Current State

### DOM Structure

```
div.part.activitybar[.left|.right][.compact][.bordered]
  └── div.content                                          ← flex column, space-between
        ├── [div.menubar]                                  ← optional compact menu bar
        ├── div.composite-bar                              ← TOP GROUP (view containers)
        │     └── div.monaco-action-bar[role=tablist]
        │           └── div.action-item[.checked][.clicked][role=tab]  (repeated)
        │                 ├── a.action-label[.codicon|.uri-icon]      ← the icon
        │                 ├── div.badge > div.badge-content            ← notification badge
        │                 └── div.active-item-indicator                ← currently: left-edge bar
        └── div (GlobalCompositeBar.element)               ← BOTTOM GROUP (accounts, settings)
              └── div.monaco-action-bar
                    ├── div.action-item (accounts)
                    └── div.action-item (manage/settings)
```

### Current Active Indicator

- `.active-item-indicator` is absolutely positioned, full-width/full-height, `pointer-events: none`, `z-index: 2`
- A `::before` pseudo-element draws a `border-left: 2px solid` bar along the left edge (or right edge for right-positioned sidebar)
- Visible only when parent `.action-item` has `.checked` (active) or `:focus`
- Theme colors: `activityBar.activeBorder` → border color, `activityBar.activeBackground` → background fill, `activityBar.activeFocusBorder` → focus state
- On mouse click, a `.clicked` class suppresses the border for 800ms to avoid flash

### Key Constants (activitybarPart.ts)

| Constant | Normal | Compact |
|---|---|---|
| `ACTION_HEIGHT` | 48px | 32px |
| `ACTIVITYBAR_WIDTH` | 48px | 36px |
| `ICON_SIZE` | 24px | 16px |

### CSS Variables (set dynamically on `.part.activitybar`)

- `--activity-bar-width` (48px or 36px)
- `--activity-bar-action-height` (48px or 32px)
- `--activity-bar-icon-size` (24px or 16px)

---

## Implementation Plan

### Phase 1: Pill Container for Top Group (composite-bar)

**File:** `src/vs/workbench/browser/parts/activitybar/media/activitybarpart.css`

**What:** Add pill styling to `.activitybar > .content > .composite-bar`.

**CSS Changes:**

```css
.monaco-workbench .activitybar > .content > .composite-bar {
    margin-bottom: auto;
    /* NEW: pill styling */
    background-color: var(--activity-bar-pill-background);
    border-radius: calc(var(--activity-bar-width, 48px) / 2);
    padding: 4px 0;
    margin-left: auto;
    margin-right: auto;
    width: fit-content;
}
```

**Notes:**
- `border-radius` of half the bar width creates the pill shape (fully rounded ends).
- `padding: 4px 0` gives breathing room at top/bottom inside the pill.
- `width: fit-content` shrinks the pill to wrap just the icon column.
- `margin-left/right: auto` centers the pill horizontally if the bar is wider than the pill.
- The `var(--activity-bar-pill-background)` CSS variable will be set from TypeScript (see Phase 3).

### Phase 2: Pill Container for Bottom Group (GlobalCompositeBar)

**File:** `src/vs/workbench/browser/parts/activitybar/media/activitybarpart.css`

**What:** Apply the same pill treatment to the GlobalCompositeBar's element.

The GlobalCompositeBar creates a plain `<div>` as its `element` (see `globalCompositeBar.ts` line ~65: `this.element = $('div')`). We need a class on it to target it with CSS.

**Step 2a — Add a CSS class to GlobalCompositeBar's element:**

**File:** `src/vs/workbench/browser/parts/globalCompositeBar.ts`

In the constructor, after `this.element = $('div')`, add:

```ts
this.element.classList.add('global-composite-bar');
```

**Step 2b — Add pill CSS for the bottom group:**

**File:** `src/vs/workbench/browser/parts/activitybar/media/activitybarpart.css`

```css
.monaco-workbench .activitybar > .content > .global-composite-bar {
    background-color: var(--activity-bar-pill-background);
    border-radius: calc(var(--activity-bar-width, 48px) / 2);
    padding: 4px 0;
    margin-left: auto;
    margin-right: auto;
    width: fit-content;
}
```

### Phase 3: Register Pill Background Color & Set CSS Variable

**Step 3a — Register new theme color:**

**File:** `src/vs/workbench/common/theme.ts`

Add after the `ACTIVITY_BAR_ACTIVE_BACKGROUND` definition (~line 432):

```ts
export const ACTIVITY_BAR_PILL_BACKGROUND = registerColor('activityBar.pillBackground', {
    dark: transparent(Color.white, 0.1),
    light: transparent(Color.black, 0.08),
    hcDark: transparent(Color.white, 0.1),
    hcLight: transparent(Color.black, 0.08),
}, localize('activityBarPillBackground', "Background color for the rounded pill container in the activity bar that groups the view container icons."));
```

**Step 3b — Apply the CSS variable in updateStyles():**

**File:** `src/vs/workbench/browser/parts/activitybar/activitybarPart.ts`

In `ActivitybarPart.updateStyles()`, after setting `backgroundColor` and `borderColor`, add:

```ts
const pillBackground = this.getColor(ACTIVITY_BAR_PILL_BACKGROUND) || '';
container.style.setProperty('--activity-bar-pill-background', pillBackground);
```

Import `ACTIVITY_BAR_PILL_BACKGROUND` from `'../../../common/theme.js'` (it's already imported from there for other colors).

### Phase 4: Circular Active Indicator (Replace Left-Edge Bar)

**File:** `src/vs/workbench/browser/parts/activitybar/media/activityaction.css`

**What:** Replace the left-edge `border-left` active indicator with a centered circle around the icon.

**Step 4a — Introduce CSS variables for the circle size:**

We'll need a circle diameter that is slightly larger than the icon. For normal mode (24px icon), a 36px circle works well. For compact mode (16px icon), a 28px circle.

**File:** `src/vs/workbench/browser/parts/activitybar/activitybarPart.ts`

In `updateCompactStyle()`, add two new CSS variables:

```ts
this.element.style.setProperty('--activity-bar-indicator-size', `${this._isCompact ? 28 : 36}px`);
this.element.style.setProperty('--activity-bar-indicator-radius', `${this._isCompact ? 14 : 18}px`);
```

**Step 4b — Restyle `.active-item-indicator`:**

**File:** `src/vs/workbench/browser/parts/activitybar/media/activityaction.css`

**Remove/replace** the existing `::before` pseudo-element rules for `.active-item-indicator`. Replace them with a centered circle approach:

```css
/* === ACTIVE ITEM INDICATOR: Circle === */

/* Base: invisible, centered within the action item */
.monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item .active-item-indicator {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: var(--activity-bar-indicator-size, 36px);
    height: var(--activity-bar-indicator-size, 36px);
    border-radius: 50%;
    pointer-events: none;
    z-index: 0;
    border: 2px solid transparent;
    box-sizing: border-box;
    /* Override the old full-size positioning */
    bottom: auto;
    right: auto;
    margin: 0;
    overflow: visible;
}

/* Checked (active) state: show the circle border */
.monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.checked .active-item-indicator {
    border-color: var(--vscode-activityBar-activeBorder);
}

/* Focus state: show the circle border with focus color */
.monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item:focus .active-item-indicator {
    border-color: var(--vscode-focusBorder);
}

/* Click suppression: hide circle border briefly on mouse click */
.monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.clicked:focus .active-item-indicator {
    border-color: transparent !important;
}
```

**Step 4c — Remove old `::before` pseudo-element rules:**

Delete or comment out these selectors from `activityaction.css`:

- `.action-item.checked .active-item-indicator:before` (the `border-left: 2px solid` rule)
- `.action-item:focus .active-item-indicator:before` (the `border-left: 2px solid` rule)
- `.activitybar.left ... .active-item-indicator:before { left: 0 }`
- `.activitybar.right ... .active-item-indicator:before { right: 0 }`
- `.action-item.clicked:focus .active-item-indicator::before { border-left: none }`
- `.action-item.clicked:focus:before`
- The old absolute positioning block for `.active-item-indicator` that sets `width: 100%; height: 100%`

**Step 4d — Remove old left/right positioning logic:**

The circle is centered with `transform: translate(-50%, -50%)`, so it doesn't need separate left/right rules for sidebar position. Remove or no-op these:

```css
/* REMOVE these */
.monaco-workbench .activitybar.left > .content ... .active-item-indicator:before { left: 0; }
.monaco-workbench .activitybar.right > .content ... .active-item-indicator:before { right: 0; }
```

### Phase 5: Update registerThemingParticipant

**File:** `src/vs/workbench/browser/parts/activitybar/activitybarPart.ts`

The `registerThemingParticipant` at the bottom of the file injects dynamic CSS rules for the active indicator colors. Update these to target the circle instead of `border-left`.

**Replace:**

```ts
// OLD: border-left-color on ::before
collector.addRule(`
    .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.checked .active-item-indicator:before {
        border-left-color: ${activityBarActiveBorderColor};
    }
`);
```

**With:**

```ts
// NEW: border-color on the circle element itself
collector.addRule(`
    .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.checked .active-item-indicator {
        border-color: ${activityBarActiveBorderColor};
    }
`);
```

Apply the same pattern for:
- `activityBarActiveFocusBorderColor` — change `border-left-color` to `border-color`
- `activityBarActiveBackgroundColor` — keep as `background-color` on `.active-item-indicator` (the circle will get a fill if this color is set)
- `activeContrastBorder` (high contrast) — change `outline` rules to target the circle; the existing `::before` approach for outline should be updated to use `border-color` or `outline` on `.active-item-indicator` directly
- `focusBorderColor` — change `border-left-color` to `border-color`

**Full replacement of the registerThemingParticipant block** should map:

| Old target | New target |
|---|---|
| `.checked .active-item-indicator:before { border-left-color }` | `.checked .active-item-indicator { border-color }` |
| `.checked:focus .active-item-indicator:before { border-left-color }` | `.checked:focus .active-item-indicator { border-color }` |
| `.checked .active-item-indicator { background-color }` | `.checked .active-item-indicator { background-color }` (unchanged, fills the circle) |
| `:focus .active-item-indicator::before { border-left-color }` | `:focus .active-item-indicator { border-color }` |
| `.checked:focus::before { visibility: hidden }` | Remove (not needed; circle doesn't use `::before`) |

### Phase 6: High Contrast Theme Adjustments

**File:** `src/vs/workbench/browser/parts/activitybar/media/activityaction.css`

The existing high contrast rules use `outline` on `.action-label::before` for active/hover/focus states. These should be updated to use the circle indicator instead:

**Update the `activeContrastBorder` section** in `registerThemingParticipant` to:

```ts
if (outline) {
    collector.addRule(`
        .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.active .active-item-indicator,
        .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.active:hover .active-item-indicator,
        .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.checked .active-item-indicator,
        .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item.checked:hover .active-item-indicator {
            border-color: ${outline};
        }

        .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item:hover .active-item-indicator {
            border-color: ${outline};
            border-style: dashed;
        }

        .monaco-workbench .activitybar > .content :not(.monaco-menu) > .monaco-action-bar .action-item:focus .active-item-indicator {
            border-color: ${outline};
        }
    `);
}
```

Remove the old `.action-label::before` padding/outline rules for high contrast — they are no longer needed since the circle handles the visual indicator.

### Phase 7: Badge Positioning Adjustment

The notification badges (`.badge .badge-content`) are currently positioned with absolute `top: 24px; right: 8px` values that assume the old full-width action item. Since the pill narrows the visual container and the circle is centered, badges should still work correctly because they are positioned relative to the `.action-item`, which hasn't changed size.

**Verify:** No changes expected here, but visually confirm that badges appear correctly overlapping the top-right of the circle indicator. If they clip against the pill boundary, add `overflow: visible` to the pill container.

```css
/* Safety: ensure badges aren't clipped by the pill container */
.monaco-workbench .activitybar > .content > .composite-bar,
.monaco-workbench .activitybar > .content > .global-composite-bar {
    overflow: visible;
}
```

### Phase 8: Drag-and-Drop Indicators

The existing drag-and-drop feedback uses `::before`/`::after` pseudo-elements on `.action-item` (2px bars above/below). These should still work since the `.action-item` dimensions are unchanged. However, visually confirm they look correct within the pill container.

**No code changes expected**, but if the 2px bars look awkward within the pill, consider narrowing them to match the pill width:

```css
.monaco-workbench .activitybar > .content .composite-bar > .monaco-action-bar .action-item::before,
.monaco-workbench .activitybar > .content .composite-bar > .monaco-action-bar .action-item::after {
    width: var(--activity-bar-indicator-size, 36px);
    margin-left: auto;
    margin-right: auto;
    left: 50%;
    transform: translateX(-50%);
}
```

---

## File Change Summary

| File | Change Type | Description |
|---|---|---|
| `src/vs/workbench/browser/parts/activitybar/media/activitybarpart.css` | Edit | Add pill styling for `.composite-bar` and `.global-composite-bar` |
| `src/vs/workbench/browser/parts/activitybar/media/activityaction.css` | Edit | Replace left-edge bar indicator with circular border; remove old `::before` rules; update high contrast selectors |
| `src/vs/workbench/browser/parts/activitybar/activitybarPart.ts` | Edit | Add `--activity-bar-pill-background`, `--activity-bar-indicator-size`, `--activity-bar-indicator-radius` CSS variables; update `registerThemingParticipant` to target circle instead of left-edge bar |
| `src/vs/workbench/browser/parts/globalCompositeBar.ts` | Edit | Add `'global-composite-bar'` CSS class to `this.element` |
| `src/vs/workbench/common/theme.ts` | Edit | Register `ACTIVITY_BAR_PILL_BACKGROUND` color |

---

## Verification Checklist

### Build
- [ ] Start `VS Code - Build` watch task → confirm zero compilation errors in both `Core - Typecheck` and `Ext - Build`

### Visual (launch `./scripts/code.sh`)
- [ ] **Dark theme:** Top icon group is wrapped in a subtle rounded pill container
- [ ] **Dark theme:** Bottom (Accounts + Settings gear) group has matching pill styling
- [ ] **Dark theme:** Active/selected icon shows a circular border (not a left-edge bar)
- [ ] **Dark theme:** Active icon is fully white; inactive icons are dim (~40% opacity)
- [ ] **Dark theme:** Hovering an inactive icon brightens it without showing a circle
- [ ] **Light theme:** Same behaviors with appropriate light-theme colors
- [ ] **High contrast dark:** Circle indicator uses the `activeContrastBorder` color; hover shows dashed circle
- [ ] **High contrast light:** Same high contrast behaviors
- [ ] **Compact mode** (`"workbench.activityBar.compact": true`): Pill and circle scale down proportionally (28px circle, 36px-wide pill)
- [ ] **Right-side activity bar** (`"workbench.sideBar.location": "right"`): Both pills and circle indicator render correctly
- [ ] **Activity bar positions** (top, bottom, hidden): No visual regressions when activity bar is moved to top/bottom of sidebar header
- [ ] **Badges:** Notification badges on icons (e.g., SCM change count) render correctly, not clipped by pill
- [ ] **Profile badge:** Profile text overlay on settings gear renders correctly within the pill
- [ ] **Drag and drop:** Reordering icons via drag shows drop indicators within the pill
- [ ] **Overflow menu:** When there are too many pinned containers, the overflow "..." menu works and visually fits the pill
- [ ] **Extensions contributing view containers:** Third-party extensions that add sidebar icons appear correctly within the pill

### Tests
- [ ] Run `./scripts/test.sh --grep "ActivityBar"` → all existing tests pass
- [ ] Run `./scripts/test.sh --grep "activitybar"` → all existing tests pass
- [ ] Run `./scripts/test.sh --grep "CompositeBar"` → all existing tests pass
- [ ] Run `npm run valid-layers-check` → no layering issues

### No Functional Regressions
- [ ] Clicking icons still switches views correctly
- [ ] Right-click context menus on icons still work
- [ ] "Move Activity Bar" actions (Default, Top, Bottom, Hidden) still work
- [ ] Accounts menu opens correctly from the bottom pill
- [ ] Settings/Manage gear menu opens correctly from the bottom pill
- [ ] Compact menu bar (when visible) renders above the top pill correctly

---

## Scoping Notes

- **Only the default vertical activity bar position** gets the pill treatment in this iteration. The top/bottom horizontal activity bar positions (when activity bar is moved into the sidebar header) are out of scope — they use a different rendering path in `PaneCompositeBar`.
- **No new theme colors are exposed** beyond `activityBar.pillBackground`. The circle indicator reuses the existing `activityBar.activeBorder`, `activityBar.activeBackground`, and `activityBar.activeFocusBorder` colors.
- **No DOM structure changes** to individual action items. The existing `.active-item-indicator` div is reused; only its CSS changes from a left-edge bar to a centered circle.
- **One minor DOM change:** Adding a CSS class (`global-composite-bar`) to the GlobalCompositeBar's wrapper `<div>` so it can be targeted for pill styling.

---

## Open Questions

1. **Pill background opacity:** The initial value (`white @ 10%` dark, `black @ 8%` light) may need visual tuning. These are just starting points — adjust to taste.
2. **Circle vs. filled circle:** The reference design shows only a circle outline (no fill). If a subtle fill is desired on the active icon, the existing `activityBar.activeBackground` color (currently `null`) can be set to a value — no code changes needed, just a theme color default update.
3. **Hover behavior:** Currently hovering brightens the icon but shows no circle. Should hover also show a lighter/dashed circle? The reference design does not seem to, so the plan omits hover circle. Can be added later if wanted.
4. **Transition animations:** Should the circle and pill appear with a smooth transition (e.g., `transition: border-color 150ms ease`)? The current active indicator has no animation. Adding a subtle transition would be straightforward CSS.
