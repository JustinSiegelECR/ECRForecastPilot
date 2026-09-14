# Screen Plan: Forecast Decision Settings

## Assignment
- Action: Create
- Target file: `C:\PBI\ECRForecastPilot\canvas-app\Screen1.pa.yaml`
- YAML key: Screen1
- Control name prefix: Sec16

## Specification
- Purpose: compact Section 16 forecast-decision UI shell for a wide embedded Power Apps
  visual. It displays exact decision inputs but intentionally performs no writes.
- Replace the blank screen contents. Keep Screen1 as the only screen. Screen-level
  `Children` must contain only `conSec16Root`.
- `conSec16Root` is the sole responsive root: `Variant: AutoLayout`,
  `LayoutDirection: =LayoutDirection.Vertical`, `LayoutOverflowY: =LayoutOverflow.Scroll`,
  exact `Width: =Parent.Width`, `Height: =Parent.Height`, `LayoutMinWidth: =0`,
  `LayoutMinHeight: =0`, with 10px vertical and 16px horizontal padding.
- Header: `conSec16Header` at 62px with title on the left and item caption/context on
  the right. It must fit `Item context will appear here` and
  `Item description will appear here` without clipping; use wrap on the description.
- Main: `conSec16Main` horizontal at `Parent.Width >= 1024`, vertical below it, with
  12px gap. Its children are `conSecSKU` and `conSecMonth`, equal fill portions at
  wide widths and full width when stacked. Both panels have white fill, gray border,
  6px radii, 14px padding, and `LayoutAlignItems: =LayoutAlignItems.Stretch`.
- Each panel stacks its heading, labelled field containers, and wrapped action rows.
  Every label is in the same vertical field container as its input. Inputs are at least
  40px high; action buttons are at least 44px high and at least 112px wide.
- Desktop budget at 1248x480: root inner width 1216; each panel is 602px wide, with
  12px gap. Header 62px + main 338px + status 42px plus root vertical padding/gaps
  fits within 480px. At 640-1023 the panels stack and root scrolls; below 640 each
  action row changes to vertical and inputs are full width. No control is removed.
- Status: `conSec16Status` is full width, 42px high, neutral fill/border, and contains
  `lblStatus` with exact text `Ready`, minimum width 96px, and dark readable text.
- There are no galleries, records, data bindings, formulas to data sources, dynamic
  defaults, or mutation receipts because the approved scope requires inert buttons and
  forbids those behaviors.

## Text Fit
- `lblAppTitle` single-line 20px semibold; reserve 260px.
- Header context labels use 11px caption and 12px body; give the context block at least
  360px at desktop and allow description wrapping on narrow widths.
- Section headers use 14px semibold with at least 260px width.
- Input labels are 11px semibold; inputs use 12px Segoe UI and full available width.
- Buttons use 12px semibold with minimum widths fitting `Apply Month Override` and
  `Clear Month Override`; wrapping action rows prevents clipping.

## Controls
- Header: `lblAppTitle`, `lblSelectedItemCaption`, `lblSelectedItem`,
  `lblSelectedDescription`.
- Left panel: `lblSKUSettingsHeader`, `lblTier`, `ddTier`, `lblTierNote`, `txtTierNote`,
  `btnApplyTier`, `btnClearTier`, `lblProfile`, `ddProfile`, `lblProfileNote`,
  `txtProfileNote`, `btnApplyProfile`, `btnClearProfile`.
- Right panel: `lblMonthSettingsHeader`, `lblMonth`, `dpMonth`, `lblExclusion`,
  `ddExclusion`, `lblMonthNote`, `txtMonthNote`, `btnApplyExclusion`,
  `btnClearExclusion`, `lblMonthRunRate`, `txtMonthRunRate`, `btnApplyMonthOverride`,
  `btnClearMonthOverride`.
- Bottom: `lblStatus`.
- Use exactly these names once; no additional screens or required semantic controls.

## Exact Visible Text
Set these exact `Text` values: `lblAppTitle` = `Forecast Decision Settings`;
`lblSelectedItemCaption` = `Selected Item`; `lblSelectedItem` =
`Item context will appear here`; `lblSelectedDescription` =
`Item description will appear here`; `lblSKUSettingsHeader` =
`SKU-Wide Forecast Settings`; `lblTier` = `Forecast Tier`; `lblTierNote` =
`Tier Decision Note`; `btnApplyTier` = `Apply Tier`; `btnClearTier` = `Clear Tier`;
`lblProfile` = `Seasonality Profile`; `lblProfileNote` = `Profile Decision Note`;
`btnApplyProfile` = `Apply Profile`; `btnClearProfile` = `Clear Profile`;
`lblMonthSettingsHeader` = `Selected Historical Month Adjustments`; `lblMonth` =
`Historical Month`; `lblExclusion` = `Exclusion Classification`; `lblMonthNote` =
`Historical Month Decision Note`; `btnApplyExclusion` = `Apply Exclusion`;
`btnClearExclusion` = `Clear Exclusion`; `lblMonthRunRate` =
`Annualized Run Rate Override`; `btnApplyMonthOverride` = `Apply Override`;
`btnClearMonthOverride` = `Clear Override`; `lblStatus` = `Ready`.

## Data Binding
- No data sources are read or written. Do not reference either available connected
  source (`SKU Forecast Settings` or `Monthly Forecast Adjustments`).
- Dropdown `Items` are exact inline static single-column tables:
  `ddTier.Items = ["Significant Decline", "Slight Decline", "Flat", "Slight Growth", "Significant Growth"]`;
  `ddProfile.Items = ["Flat", "Back to School", "Holiday", "Summer", "Spring", "Custom"]`;
  `ddExclusion.Items = ["Included", "Stockout", "Promotion", "One-Time Order", "Data Error", "Other"]`.
  Use `ItemDisplayText: =ThisItem.Value` and no dynamic `Default`.
- `dpMonth` uses `ModernDatePicker` and omits `DefaultDate`; no PowerBIIntegration.
- `txtMonthRunRate` uses `ModernNumberInput`; no `Default`; use Auto precision.

## Required Actions
| Action | Preconditions | Entry point and event | Source and stable ID | Transition and postcondition | Mutation write set | Receipt proof set | Observer and evidence |
|---|---|---|---|---|---|---|---|
| Apply tier | Screen visible | `btnApplyTier.OnSelect = false` | N/A | No-op; inputs and Ready status unchanged | None | None | `lblStatus` and controls remain unchanged |
| Clear tier | Screen visible | `btnClearTier.OnSelect = false` | N/A | No-op; selected tier remains | None | None | `ddTier` remains selected |
| Apply profile | Screen visible | `btnApplyProfile.OnSelect = false` | N/A | No-op; inputs unchanged | None | None | `ddProfile`, `txtProfileNote`, and status |
| Clear profile | Screen visible | `btnClearProfile.OnSelect = false` | N/A | No-op | None | None | Same controls remain unchanged |
| Apply exclusion | Screen visible | `btnApplyExclusion.OnSelect = false` | N/A | No-op | None | None | `ddExclusion`, month note, and status |
| Clear exclusion | Screen visible | `btnClearExclusion.OnSelect = false` | N/A | No-op | None | None | Exclusion remains visible |
| Apply month override | Screen visible | `btnApplyMonthOverride.OnSelect = false` | N/A | No-op; numeric value remains | None | None | `txtMonthRunRate.Value` and status |
| Clear month override | Screen visible | `btnClearMonthOverride.OnSelect = false` | N/A | No-op | None | None | Numeric input and status |

## Functional Test Scenarios
| Scenario | Given | When | Then | Evidence surface | Boundary or negative case |
|---|---|---|---|---|---|
| Tier no-op | Tier is selected and note contains text | Click Apply then Clear | Both values remain; no data-source formula runs | Tier controls and `lblStatus` | Required inert behavior |
| Profile no-op | Profile and note are populated | Click Apply then Clear | Both values remain and status is `Ready` | Profile controls/status | N/A |
| Month inputs render | Screen is open | Pick a date and exclusion; enter 125000 | Inputs show user choices; no external default or source operation | `dpMonth`, `ddExclusion`, `txtMonthRunRate` | N/A |
| Month actions no-op | Month inputs are populated | Click both exclusion buttons and both override buttons | Values remain and status remains `Ready` | Right panel controls/status | Required inert behavior |
| Narrow reflow | Width falls below 1024 and then 640 | Resize | Panels stack below 1024; action rows stack below 640; root scroll keeps content reachable | Root, panels, action rows | N/A |

## Relevant Data Source Schemas
None; connected sources are intentionally unused.

## Relevant API Details
None; no connectors are available or used.

## Required Variants
- Every `GroupContainer`: `Variant: AutoLayout`.
- No other planned control has a `Variant` creation keyword.

## Control Definitions
The builder may set only these discovered input properties. Common layout properties
(`Width`, `Height`, `Visible`, `Fill`, `BorderColor`, `BorderThickness`, `Radius*`,
`Padding*`, `X`, `Y`) are included only where valid below; children of AutoLayout
containers may additionally use `LayoutMinWidth`, `LayoutMinHeight`, `FillPortions`,
and `AlignInContainer`.

- `GroupContainer` (`Variant: AutoLayout`): `BorderColor`, `BorderStyle`,
  `ContentLanguage`, `BorderThickness`, `EnableChildFocus`, `DropShadow`, `Fill`,
  `Height`, `PaddingBottom`, `PaddingLeft`, `PaddingRight`, `PaddingTop`,
  `RadiusBottomLeft`, `RadiusBottomRight`, `RadiusTopLeft`, `RadiusTopRight`,
  `Visible`, `Width`, `X`, `Y`, `LayoutAlignItems`, `LayoutDirection`, `LayoutGap`,
  `LayoutJustifyContent`, `LayoutOverflowX`, `LayoutOverflowY`, `LayoutWrap`; for
  AutoLayout children also `LayoutMinWidth`, `LayoutMaxWidth`, `LayoutMinHeight`,
  `LayoutMaxHeight`, `FillPortions`, `AlignInContainer`. Enum literals used:
  `BorderStyle: =BorderStyle.Solid`; `DropShadow: =DropShadow.None`;
  `LayoutAlignItems: =LayoutAlignItems.Stretch`;
  `LayoutDirection: =LayoutDirection.Vertical` or `.Horizontal`;
  `LayoutOverflowY: =LayoutOverflow.Scroll`.
- `ModernText`: `AccessibleLabel`, `Align`, `AutoHeight`, `BorderColor`,
  `BorderStyle`, `BorderThickness`, `Color`, `ContentLanguage`, `DisplayMode`,
  `Fill`, `Font`, `FontWeight`, `Height`, `Italic`, `OnSelect`, `PaddingBottom`,
  `PaddingLeft`, `PaddingRight`, `PaddingTop`, `RadiusBottomLeft`,
  `RadiusBottomRight`, `RadiusTopLeft`, `RadiusTopRight`, `Size`, `Strikethrough`,
  `Text`, `Underline`, `VerticalAlign`, `Visible`, `Width`, `Wrap`, plus AutoLayout child sizing
  properties. Enum literals used: `Font: =Font.'Segoe UI'`;
  `FontWeight: =FontWeight.Semibold` or `.Normal`; `Color` uses the shared palette.
- `ModernButton`: `AccessibleLabel`, `Align`, `Appearance`, `BasePaletteColor`,
  `BorderColor`, `BorderStyle`, `BorderThickness`, `Color`, `ContentLanguage`,
  `DisplayMode`, `Font`, `FontWeight`, `Height`, `Icon`, `IconRotation`, `IconStyle`,
  `Italic`, `Layout`, `OnSelect`, `PaddingBottom`, `PaddingLeft`, `PaddingRight`,
  `PaddingTop`, `RadiusBottomLeft`, `RadiusBottomRight`, `RadiusTopLeft`,
  `RadiusTopRight`, `Size`, `Strikethrough`, `Text`, `Tooltip`, `Underline`,
  `VerticalAlign`, `Visible`, `Width`, plus AutoLayout child sizing. Enum names/literals:
  `Appearance` uses enum `ButtonAppearance`, literal
  `=ButtonAppearance.Primary` or `=ButtonAppearance.Outline`;
  `Font: =Font.'Segoe UI'`; `FontWeight: =FontWeight.Semibold`;
  `Layout: =ButtonLayout.TextOnly`; `OnSelect: =false`.
- `ModernDropdown`: `AccessibleLabel`, `Appearance`, `BasePaletteColor`,
  `BorderColor`, `BorderStyle`, `BorderThickness`, `Color`, `ContentLanguage`,
  `Default`, `DisplayMode`, `Fill`, `Font`, `FontWeight`, `Height`, `Italic`,
  `ItemDisplayText`, `Items`, `PaddingBottom`, `PaddingLeft`, `PaddingRight`,
  `PaddingTop`, `RadiusBottomLeft`, `RadiusBottomRight`, `RadiusTopLeft`,
  `RadiusTopRight`, `Required`, `Size`, `Strikethrough`, `Underline`,
  `ValidationState`, `Visible`, `Width`, `OnChange`, plus AutoLayout child sizing. Enum literals:
  `Appearance: =Appearance.Outline`;
  `Font: =Font.'Segoe UI'`; `FontWeight: =FontWeight.Normal`;
  `ValidationState: =ValidationState.None`.
- `ModernTextInput`: `AccessibleLabel`, `Align`, `Appearance`, `BasePaletteColor`,
  `BorderColor`, `BorderStyle`, `BorderThickness`, `Color`, `ContentLanguage`,
  `Default`, `DisplayMode`, `Fill`, `Font`, `FontWeight`, `Height`, `Italic`,
  `MaxLength`, `OnChange`, `PaddingBottom`, `PaddingLeft`, `PaddingRight`,
  `PaddingTop`, `Placeholder`, `RadiusBottomLeft`, `RadiusBottomRight`,
  `RadiusTopLeft`, `RadiusTopRight`, `Required`, `Size`, `Strikethrough`,
  `TriggerOutput`, `Type`, `Underline`, `ValidationState`, `Visible`, `Width`, plus AutoLayout
  child sizing. Enum literals: `Appearance: =Appearance.Outline`;
  `Font: =Font.'Segoe UI'`; `FontWeight: =FontWeight.Normal`;
  `Type: =TextInputType.Multiline`; `ValidationState: =ValidationState.None`.
- `ModernDatePicker`: `AccessibleLabel`, `Appearance`, `BorderColor`, `BorderStyle`,
  `BorderThickness`, `Color`, `ContentLanguage`, `DateTimeZone`, `DisplayMode`, `EndDate`,
  `Fill`, `Font`, `FontWeight`, `Format`, `Height`, `IsEditable`, `Italic`,
  `OnChange`, `PaddingBottom`, `PaddingLeft`, `PaddingRight`, `PaddingTop`, `Placeholder`,
  `RadiusBottomLeft`,
  `RadiusBottomRight`, `RadiusTopLeft`, `RadiusTopRight`, `Size`, `StartOfWeek`,
  `StartDate`, `Strikethrough`, `Underline`, `ValidationState`, `Visible`, `Width`,
  plus AutoLayout child sizing. Do not set
  `DefaultDate`. Enum literals: `Appearance: =Appearance.Outline`;
  `Font: =Font.'Segoe UI'`; `FontWeight: =FontWeight.Normal`;
  `Format: =DatePickerFormat.YearMonth`; `DateTimeZone: =DateTimeZone.Local`;
  `StartOfWeek: =StartOfWeek.Monday`; `ValidationState: =ValidationState.None`.
- `ModernNumberInput`: `AccessibleLabel`, `Align`, `Appearance`, `BasePaletteColor`,
  `BorderColor`, `BorderStyle`, `BorderThickness`, `Color`, `ContentLanguage`,
  `DisplayMode`, `Fill`, `Font`, `FontWeight`, `Height`, `HintText`, `Italic`, `Max`,
  `Min`, `OnChange`, `PaddingBottom`, `PaddingLeft`, `PaddingRight`, `PaddingTop`,
  `Precision`, `RadiusBottomLeft`, `RadiusBottomRight`, `RadiusTopLeft`,
  `RadiusTopRight`, `Size`, `Step`, `Strikethrough`, `Underline`, `ValidationState`,
  `Visible`, `Width`, plus AutoLayout child sizing. Do not set
  `Default`. Enum literals: `Appearance: =Appearance.Outline`;
  `Font: =Font.'Segoe UI'`; `FontWeight: =FontWeight.Normal`;
  `Precision: =DecimalPrecision.Auto`; `ValidationState: =ValidationState.None`.
