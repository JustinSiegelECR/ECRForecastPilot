# Canvas App Shared Plan

## Aesthetic Direction
- Direction: refined, compact embedded decision console; professional light canvas with
  restrained navy hierarchy and a warm-neutral status band.
- Palette: page `RGBA(247,249,252,1)`; panel `RGBA(255,255,255,1)`; border
  `RGBA(213,220,229,1)`; primary navy `RGBA(24,55,91,1)`; body text
  `RGBA(39,50,64,1)`; secondary text `RGBA(92,105,122,1)`; accent
  `RGBA(42,101,151,1)`; status fill
  `RGBA(237,241,245,1)`; status text `RGBA(39,50,64,1)`.
- Typography: Segoe UI everywhere; app title 20 semibold, section headers 14 semibold,
  labels 11 semibold, inputs/body 12, status 12 semibold.

## Visual Contract
- Use subtle 1px solid gray borders, 6px corner radii, compact 8px/12px gaps, and no
  decorative imagery.
- Header uses the page background and navy title. Panels use white fill with border.
- Primary apply buttons use `ButtonAppearance.Primary` with accent palette; clear buttons
  use `ButtonAppearance.Outline` with navy text. Since all buttons are intentionally
  inert, do not use a disabled appearance that would hide the requested affordance.
- All colored surfaces have explicitly contrasting text colors. Status has a visible
  neutral fill and border and a minimum width of 96px.

## Layout Strategy
- One and only one responsive root, `conSec16Root`, is an AutoLayout vertical container
  with exact `Width: =Parent.Width`, `Height: =Parent.Height`, `LayoutMinWidth: =0`,
  `LayoutMinHeight: =0`, and `LayoutOverflowY: =LayoutOverflow.Scroll`.
- The root contains header, main two-panel region, and bottom status; Screen1's direct
  `Children` list contains only this root.
- Header is fixed at 62px; main region is 338px at the 1248x480 target; status is 42px.
  Root padding is 16px horizontal and 10px vertical.
- Main region is horizontal at `Parent.Width >= 1024`, with two equal panel children and
  a 12px gap. At `Parent.Width < 1024`, main region is vertical; each panel is content
  sized at about 338px and the root scrolls. The panel internals are vertical containers
  with `LayoutAlignItems: =LayoutAlignItems.Stretch`.
- Every horizontal action row has `LayoutWrap: =true`; on a phone it stacks to vertical
  direction using `If(Parent.Width < 640, LayoutDirection.Vertical, ...)`. Buttons retain
  at least 44px height and a 112px minimum width.
- Responsive formulas derive from `Parent.Width`, `App.Width`, or `Self.Width`, never an
  `OnVisible` breakpoint variable. No GridLayout is used.
- Desktop budget: root inner width 1216; two panels 602px each plus 12px gap. Panel
  padding 14px; field controls use full available width; two-button rows use 112px +
  112px + 8px gap. Main panel content is 6 rows of roughly 44-56px plus gaps.
- Tablet budget (640-1023): one panel per row, full inner width, 14px panel padding;
  button rows remain two items where they fit. Phone budget (<640): panels stack,
  labels remain directly above their inputs, action rows stack at full width, and root
  scrolling keeps all controls reachable.

## Named State
- None. The screen is intentionally read-only/local UI scaffolding with no app variables,
  named formulas, collections, OnStart seed data, or data-source bindings.
- Static dropdown values are owned inline by the controls: tier
  `Significant Decline`, `Slight Decline`, `Flat`, `Slight Growth`, `Significant Growth`;
  profile `Flat`, `Back to School`, `Holiday`, `Summer`, `Spring`, `Custom`; exclusion
  `Included`, `Stockout`, `Promotion`, `One-Time Order`, `Data Error`, `Other`.
- `dpMonth` has no `DefaultDate`, `txtTierNote`, `txtProfileNote`, and
  `txtMonthNote` have no dynamic defaults, and `txtMonthRunRate` has no default.

## Control Naming
Use the `Sec16` namespace: `conSec16Root`, `conSec16Header`, `conSec16Main`,
`conSecSKU`, `conSecMonth`, and field/action containers such as `conSec16TierField`.
Required semantic names are used exactly once. Standard abbreviations are `lbl`, `dd`,
`txt`, `dp`, `btn`, and `con`.

## Cross-Screen Contracts
None. There is only Screen1 and no navigation.

## YAML Conventions
- Every property formula begins with `=`.
- Use `|-` for multi-line formulas. Quote any YAML scalar containing `: `.
- Use exact discovered creation keywords and required `Variant: AutoLayout`.
- Enum literals must use the discovered enum names, e.g.
  `Appearance: =Appearance.Outline`,
  `Appearance: =ButtonAppearance.Primary`,
  `LayoutDirection: =LayoutDirection.Vertical`,
  `LayoutOverflowY: =LayoutOverflow.Scroll`,
  `Font: =Font.'Segoe UI'`, `FontWeight: =FontWeight.Semibold`,
  `Type: =TextInputType.Multiline`, and
  `Precision: =DecimalPrecision.Auto`.
