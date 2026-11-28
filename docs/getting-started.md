# Getting started

Use the Figma library to assemble industrial HMI mockups for B&R mappView. Start with the reusable controls and add the SVG assets for widgets that are still represented as static artwork. The [gantry robot HMI](../assets/screenshots/MockupPortalbotHmi.png) shows how both fit into one screen.

## Build a mockup

1. Open the [Figma design file](https://www.figma.com/design/0Uu3zELBpcVCKWIayUMWOp/DesignFoundation?node-id=27-3181&t=QCgRDbMA6Gm5xvai-1) and work in an editable copy. You can also import the [local Figma file](../figma/library.fig).
2. Create a frame at the target panel resolution. Lay out the navigation, main process view, operator controls, and status or alarm area. Use Auto Layout for rows and panels that should keep their spacing as content changes.
3. Open **Assets**, search for the `Controls` component sets, and drag instances onto the screen. Select each instance and use the right sidebar to set its state, label, and available options. Keep the instance linked to its main component.
4. Drag a widget SVG from [assets/widgets](../assets/widgets/) into Figma when you need a line chart, tab control, alarm list, slider, numeric input, or numeric keypad. Use the SVGs in [assets/icons](../assets/icons/) for standalone icons. To use a new icon in the Buttons instance swap, import the SVG and turn it into a Figma component first.
5. Duplicate the screen frame to show meaningful scenarios, such as normal operation, a selected mode, or a disabled command. Set the control variants in each frame and add sample values or status text where needed.

## Control instance properties

| Component set | Properties in the sidebar | `State` values |
| --- | --- | --- |
| `Controls/Buttons` | `LabelText` changes the label. `ShowLabel` and `ShowImage` toggle visibility. `Image` swaps the nested icon component. | `EnabledUnchecked`, `MouseDown`, `EnabledChecked`, `DisabledUnchecked`, `DisabledChecked` |
| `Controls/CheckBox` | `LabelText` changes the label. `ShowLabel` toggles visibility. | `EnabledUnchecked`, `MouseDown`, `EnableChecked`, `DisabledUnchecked`, `DisabledChecked` |
| `Controls/RadioButton` | `LabelText` changes the label. `ShowLabel` toggles visibility. | `EnabledUnchecked`, `MouseDown`, `EnableChecked`, `DisabledUnchecked`, `DisabledChecked` |
| `Controls/ToggleSwitch` | `LabelText` changes the label. `ShowLabel` toggles visibility. | `EnabledUnchecked`, `EnabledChecked`, `DisabledUnchecked`, `DisabledChecked` |

`EnableChecked` is the current Figma variant name for CheckBox and RadioButton. The state choices set the appearance of the mockup. Add Figma prototype interactions separately if the review calls for clickable behavior. Static SVGs have no component properties.

For example, label one Buttons instance **Start**, choose a play icon under `Image`, and use `EnabledUnchecked` for the normal screen. On the alarm screen, set that instance to `DisabledUnchecked`. Use a ToggleSwitch instance with `EnabledChecked` to show that Automatic mode is selected.

See [design tokens](design-tokens.md) for the shared visual values and [Figma to mappView](figma-to-mappview.md) to reuse the corresponding XML styles. [Figma guide to editing instance properties](https://help.figma.com/hc/en-us/articles/8883757553943-Edit-instances-with-component-properties)
