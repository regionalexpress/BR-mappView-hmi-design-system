# B&R mappView HMI Design System

A design kit for prototyping industrial operator interfaces for **B&R mappView** in **Automation Studio**. Use the Figma library to assemble screens from consistent widgets, explore layouts and control states, and review concepts before implementation. The portable theme packages the XML styles for reuse in Automation Studio.

![Gantry robot HMI mockup showing the robot view, program controls, machine status, and alarms](assets/screenshots/MockupPortalbotHmi.png)

[Open the Figma library](https://www.figma.com/design/0Uu3zELBpcVCKWIayUMWOp/DesignFoundation?node-id=27-3181&t=QCgRDbMA6Gm5xvai-1) · [Download the mappView theme](themes/DesignTheme-portable.zip)

**Target environment** · Automation Studio 6.5.3.11 · mappView 6.6.0 · ARsim / Automation Runtime 6.6.2

## Import the mappView theme

[Download DesignTheme-portable.zip](themes/DesignTheme-portable.zip) and extract the entire archive. It contains the `DesignTheme` package, its `DesignStyleset` with 14 widget style files, a keyword set, the PowerShell importer, and a package README. Use either import method below.

The package was exported from Automation Studio 6.5.3.11 with mappView 6.5.0. If your project uses another mappView version, check compatibility when you build.

### Option 1 — Import with PowerShell

1. Close the target project in Automation Studio.
2. Open PowerShell in the extracted folder. Keep `Import-DesignTheme.ps1`, `manifest.json`, and the `DesignTheme` folder together.
3. Run the command below with your project folder or the full path to its `.apj` file. Add `-CheckOnly` for a preliminary check without writing to the project.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Import-DesignTheme.ps1 -ProjectPath "C:\projects\MyHmiProject"
```

The script registers the theme in the Logical View and backs up project files it modifies under `ThemeImportBackups`. It preserves the project's configured mappView version. If the project has no mappView entry, the script adds 6.5.0, which must be installed in Automation Studio.

4. Reopen the `.apj` file and look for **Logical View → mappView → Resources → Themes → DesignTheme**.

### Option 2 — Import an existing package in Automation Studio

1. Open your project and select **Logical View → mappView → Resources → Themes**.
2. In the **Toolbox**, choose **Existing Package** and select the extracted `DesignTheme` folder containing `Package.pkg`. This imports the theme and its nested `DesignStyleset`, including the files in `DesignTheme\DesignStyleset`.

![The Existing Package entry selected in the Automation Studio Toolbox](assets/screenshots/automation-studio/import_existing_theme_package.png)

3. Expand **DesignTheme → DesignStyleset** and check that the style files appear.

![Automation Studio Logical View showing DesignTheme, DesignStyleset, and the imported style files](assets/screenshots/automation-studio/loc_add_existing_theme.png)

<details>
<summary>If Automation Studio asks to merge objects</summary>

Check the object name before confirming. In this example the conflict is with `defaultHMI`. For a theme-only import, check that the selected source is the extracted `DesignTheme` folder.

![Example of an Automation Studio merge prompt for an existing defaultHMI object](assets/screenshots/automation-studio/loc_import_theme_project.png)

</details>

### Apply the theme and check the result

1. In the existing `.vis` file for your configuration and CPU, add `<Theme refId="DesignTheme" />` inside the existing `<Themes>` section. To load it when the visualization starts, set `<StartTheme themeRefId="DesignTheme" />`. Keep any other theme entries.
2. In the **Content Editor**, select `DesignTheme` for the preview. Choose a widget and check the **Appearance → style** property. The example shows the `green` variant on a `NumericOutput`.

![Automation Studio NumericOutput properties showing the style selector and the green variant](assets/screenshots/automation-studio/widget_properties.png)

3. Build and check the result in ARsim or on the target. The screen below shows the theme applied to an existing HMI in the mappView Content Editor. Your project provides the visualization pages and their bindings.

![Gantry robot HMI with the design theme applied in the mappView Content Editor](assets/screenshots/automation-studio/mappView_editor_overview.png)

[B&R Automation Help: Creating a theme](https://help.br-automation.com/en/6/visualization/mappview/engineering/themesandstyles/createtheme.html)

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

```text
BR-mappView-hmi-design-system/
├─ README.md
├─ figma/                    # Figma link and editable .fig export
├─ themes/
│  └─ DesignTheme-portable.zip # Theme, styles, and PowerShell importer
├─ docs/                     # Mockup guide, design tokens, and style reference
└─ assets/                   # Widget SVGs, icons, and screenshots
```
