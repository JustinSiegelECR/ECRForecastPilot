# Canvas App Plan

## Mode
CREATE

## Requirements
Build Section 16 of the ECR4Kids Forecast Decisions Canvas App on the existing blank
`Screen1` only. Target a 1248x480 wide embedded Power Apps for Power BI visual with a
clean responsive light layout, Segoe UI, dark-blue headings, subtle gray borders,
compact spacing, and accessible contrast. Use left SKU-wide settings, right selected
historical-month adjustments, and a full-width bottom status. Use the exact requested
control names and text. Do not add, remove, or modify data sources; do not use Patch,
Remove, Refresh, LookUp, Defaults, Choices, SubmitForm, PowerBIIntegration, or publish.
All buttons must be inert (`OnSelect = false` or omitted), with no dynamic defaults and
no data-source formulas.

## Requirement Coverage
| Requirement | Planned affordance | Fidelity |
|---|---|---|
| Existing blank Screen1 only | Modify the existing `Screen1` file; no additional screen | Exact |
| Header and item context | `lblAppTitle`, `lblSelectedItemCaption`, `lblSelectedItem`, `lblSelectedDescription` with exact strings | Exact |
| SKU-Wide Forecast Settings | Left `conSecSKU` panel headed by `lblSKUSettingsHeader` | Exact |
| Forecast Tier | `lblTier`, `ddTier`, static five-option ModernDropdown | Exact |
| Tier Decision Note | `lblTierNote`, multiline `txtTierNote` | Exact |
| Apply/Clear tier | `btnApplyTier` and `btnClearTier`, both `OnSelect: =false` | Exact requested visible controls; intentionally inert per requirement |
| Seasonality Profile | `lblProfile`, `ddProfile`, static six-option ModernDropdown | Exact |
| Profile Decision Note | `lblProfileNote`, multiline `txtProfileNote` | Exact |
| Apply/Clear profile | `btnApplyProfile` and `btnClearProfile`, both inert | Exact requested visible controls; intentionally inert per requirement |
| Selected Historical Month Adjustments | Right `conSecMonth` panel headed by `lblMonthSettingsHeader` | Exact |
| Historical Month | `lblMonth`, `dpMonth` ModernDatePicker with no `DefaultDate` | Exact |
| Exclusion Classification | `lblExclusion`, `ddExclusion`, static six-option ModernDropdown | Exact |
| Month Decision Note | `lblMonthNote`, multiline `txtMonthNote` | Exact |
| Apply/Clear exclusion | `btnApplyExclusion` and `btnClearExclusion`, both inert | Exact requested visible controls; intentionally inert per requirement |
| Annualized Run Rate Override | `lblMonthRunRate`, `txtMonthRunRate` ModernNumberInput | Exact |
| Apply/Clear override | `btnApplyMonthOverride` and `btnClearMonthOverride`, both inert | Exact requested visible controls; intentionally inert per requirement |
| Bottom status | `lblStatus` with exact text `Ready`, neutral fill and border | Exact |
| No external behavior | No data-source bindings, connectors, PowerBIIntegration, mutation functions, or dynamic defaults | Exact |

## Action Contracts
The approved scope explicitly makes every button inert and forbids data-source
formulas and mutation functions. Therefore these are UI entry-point contracts with no
source transition; they document the truthful approximation rather than promising a
decision write.

| Requested action | Preconditions | Entry point | Owner screen | Control and event | Source and stable ID | Transition and postcondition | Mutation write set | Receipt proof set | Observer and evidence |
|---|---|---|---|---|---|---|---|---|---|
| Apply tier | Screen visible; no eligibility gate because the approved button is inert | `btnApplyTier` | Screen1 | `btnApplyTier.OnSelect = false` | N/A; no source read or stable ID | No operation; selected inputs remain visible and status remains `Ready` | None | None | `lblStatus.Text = "Ready"` and unchanged input controls; explicit approximation because persistence is forbidden |
| Clear tier | Screen visible | `btnClearTier` | Screen1 | `btnClearTier.OnSelect = false` | N/A | No operation; tier and note are not cleared | None | None | Inputs remain unchanged; status remains `Ready` |
| Apply profile | Screen visible | `btnApplyProfile` | Screen1 | `btnApplyProfile.OnSelect = false` | N/A | No operation; selected profile and note remain visible | None | None | `lblStatus` remains `Ready`; no persistence claimed |
| Clear profile | Screen visible | `btnClearProfile` | Screen1 | `btnClearProfile.OnSelect = false` | N/A | No operation; profile and note remain unchanged | None | None | `lblStatus` remains `Ready` |
| Apply exclusion | Screen visible | `btnApplyExclusion` | Screen1 | `btnApplyExclusion.OnSelect = false` | N/A | No operation; selected month/classification/note remain visible | None | None | `lblStatus` remains `Ready`; no persistence claimed |
| Clear exclusion | Screen visible | `btnClearExclusion` | Screen1 | `btnClearExclusion.OnSelect = false` | N/A | No operation; exclusion selection remains visible | None | None | `lblStatus` remains `Ready` |
| Apply month override | Screen visible; numeric input may be blank | `btnApplyMonthOverride` | Screen1 | `btnApplyMonthOverride.OnSelect = false` | N/A | No operation; numeric value remains visible | None | None | `lblStatus` remains `Ready`; no persistence claimed |
| Clear month override | Screen visible | `btnClearMonthOverride` | Screen1 | `btnClearMonthOverride.OnSelect = false` | N/A | No operation; numeric value remains visible | None | None | `lblStatus` remains `Ready` |

## Functional Test Matrix
| Scenario | Given | When | Then | Evidence surface | Boundary or negative case |
|---|---|---|---|---|---|
| Tier apply is inert | Screen1 is open; `ddTier` shows one of the five static choices and `txtTierNote` contains `Test tier note` | Select `btnApplyTier` | No data source is changed and the tier/note controls retain their visible values | `ddTier`, `txtTierNote`, and `lblStatus.Text = "Ready"` | Explicitly proves the required inert behavior |
| Tier clear is inert | Screen1 is open with a selected tier | Select `btnClearTier` | The tier selection is not cleared and status remains `Ready` | `ddTier` and `lblStatus` | N/A |
| Profile apply/clear are inert | Screen1 is open; `ddProfile` is `Back to School` and `txtProfileNote` has text | Select `btnApplyProfile`, then `btnClearProfile` | Neither control changes local values or any source; status remains `Ready` | `ddProfile`, `txtProfileNote`, `lblStatus` | N/A |
| Month selection controls render without external defaults | Screen1 is open | Open `dpMonth` and choose a date; select an exclusion | The date picker has no PowerBIIntegration/default formula, static exclusion options are visible, and no source changes | `dpMonth.SelectedDate` display state, `ddExclusion`, `lblStatus` | N/A |
| Exclusion apply/clear are inert | Screen1 is open with an exclusion selected and month note entered | Select `btnApplyExclusion`, then `btnClearExclusion` | Inputs remain unchanged; no data source operation occurs | `ddExclusion`, `txtMonthNote`, `lblStatus` | N/A |
| Numeric override is supported and inert | Screen1 is open | Enter `125000` in `txtMonthRunRate`; select apply and clear | Numeric value remains visible and no source changes | `txtMonthRunRate.Value`, `lblStatus` | Blank value is accepted because no submit/validation behavior is requested |
| Layout reflows | App width is 1248, then below 1024, then phone width | Resize the embedded visual | At wide width panels are side by side; below breakpoint the panels stack within the root scroll container and no required control is clipped | `conSecSKU`, `conSecMonth`, root layout | Boundary is narrow width; root scrolling is the safe fallback |

## Working Directory
C:\PBI\ECRForecastPilot\canvas-app

## Discovery Summary
- Controls: `GroupContainer` AutoLayout; `ModernText`; `ModernButton`; `ModernDropdown`; `ModernTextInput`; `ModernDatePicker`; `ModernNumberInput`
- Data sources: 2 available (`Monthly Forecast Adjustments`, `SKU Forecast Settings`), intentionally unused
- Connectors: none available and none used
- App compile: clean after setting `App.StartScreen = =Screen1`

## Dispatch
| Action | Screen | Target File | YAML Key | Name Prefix | Screen Brief |
|---|---|---|---|---|---|
| Create | Forecast Decision Settings | `C:\PBI\ECRForecastPilot\canvas-app\Screen1.pa.yaml` | Screen1 | Sec16 | `C:\PBI\ECRForecastPilot\canvas-app\Screen1.screen-plan.md` |

## Editor State Changes
Final `ScreensOrder`: `[Screen1]`.
`ComponentDefinitionsOrder`: none; current Studio component order remains unchanged.
