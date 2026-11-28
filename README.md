# B&R mappView HMI Design System

A design kit for prototyping industrial operator interfaces for **B&R mappView** in **Automation Studio**. Use the Figma library to assemble screens from consistent widgets, explore layouts and control states, and review concepts before implementation. The XML `.styles` files help carry the visual design into mappView.

![Gantry robot HMI mockup showing the robot view, program controls, machine status, and alarms](assets/screenshots/MockupPortalbotHmi.png)

[Open the Figma library](https://www.figma.com/design/0Uu3zELBpcVCKWIayUMWOp/DesignFoundation?node-id=27-3181&t=QCgRDbMA6Gm5xvai-1) · [Browse the mappView styles](styles/)

**Target environment** · Automation Studio 6.5.3.11 · mappView 6.6.0 · ARsim / Automation Runtime 6.6.2

## Figma components

Component instances currently cover the **Controls** group: Buttons, CheckBox, RadioButton, and ToggleSwitch. More widget groups will gain component instances in future commits.

![Figma component variants and example instances for Buttons, CheckBox, RadioButton, and ToggleSwitch](assets/screenshots/ControlComponents.png)

## SVG widget previews

These widgets are currently available as static SVG assets for use in mockups.

| LineChart | TabControl | AlarmList |
| :---: | :---: | :---: |
| <img src="assets/widgets/lineChart.svg" alt="Line chart with two data series" width="250"> | <img src="assets/widgets/tabControl.svg" alt="Tab control with an active tab" width="250"> | <img src="assets/widgets/alarmHistory.svg" alt="Shared alarm list layout with severity indicators" width="250"> |

| BasicSlider | NumericInput | NumPad |
| :---: | :---: | :---: |
| <img src="assets/widgets/basicSlider.svg" alt="Basic slider with a scale" width="250"> | <img src="assets/widgets/numericInput.svg" alt="Numeric input in three visual states" width="200"> | <img src="assets/widgets/numPad.svg" alt="Numeric keypad" width="155"> |

The AlarmList preview uses the SVG shared with AlarmHistory and AuditList.

## Repository structure

```
BR-mappView-hmi-design-system/
├─ README.md
├─ LICENSE
├─ figma/
│  ├─ README.md              # Link to figma editor, zur Figma-Datei, Aufbau und Nutzung
│  └─ library.fig            # optional .fig-file export
├─ styles/
│  ├─ Buttons.styles
│  ├─ Chart.styles
│  ├─ Data.styles
│  └─ ...                    # further widget groups
├─ docs/
│  ├─ getting-started.md     # import into Automation Studio
│  ├─ design-tokens.md       # colors, typos, margins and states
│  └─ figma-to-mappview.md   # Figma variables → XML-properties
└─ assets/
   └─ screenshots/           # Figma components, mockups
```