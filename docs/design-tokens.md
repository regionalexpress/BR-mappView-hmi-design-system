# Design tokens

A design token gives a reusable visual value a name. A palette value such as `Blue/Medium` describes the color itself. A role such as `Data/SelectedRow` describes where the color is used. Keeping these roles visible makes it easier to update related widgets and compare a Figma mockup with the running HMI.

## Figma variable collections

| Collection | What it contains |
| --- | --- |
| `HmiPrimitives` | Base colors, including neutral grays, accent blue, status colors, and gradient stops. |
| `HmiSemantic` | Colors named by use, such as selected data rows, table headers, and control text. Several of these variables reference palette values. |
| `HmiControlState` | State modes `Enabled`, `MouseDown`, and `Disabled`. The `Image/Fore` variable selects a foreground color for each mode. |

## Selected palette values

| Figma variable | Value | Typical use |
| --- | --- | --- |
| `Black/Bright` | `#262A2B` | Dark input or inner surface |
| `Gray/Dark` | `#3D4345` | Borders and headers |
| `Gray/Darker` | `#3C4043` | Alternate row surface |
| `White/Dark` | `#B9C4D0` | Default foreground |
| `White/Bright` | `#FFFFFF` | Pressed or selected foreground |
| `Gray/Brighter` | `#70767D` | Disabled text and icons |
| `Blue/Medium` | `#009EE3` | Selection and accent |
| `Green/Medium` | `#50EA71` | Positive status |
| `Orange/Medium` | `#EAAA50` | Caution |
| `Red/Medium` | `#FF3C50` | Fault or alarm |

Use text or an icon alongside a status color when the operator needs to identify a fault, warning, or normal condition at a glance.

## Examples in the mappView styles

| Figma role | Resolved value | mappView example |
| --- | --- | --- |
| `Data/EvenRow/Enabled` | `#3C4043` | `backColorEvenRow` in [Data.styles](../styles/Data.styles) |
| `Data/SelectedRow` | `#009EE3` | `backColorSelectedRow` in [Data.styles](../styles/Data.styles) |
| `Control/Text/Enabled` | `#B9C4D0` | `textColor` on Button in [Buttons.styles](../styles/Buttons.styles) |
| `Control/Text/Disabled` | `#70767D` | `disabledTextColor` on Button in [Buttons.styles](../styles/Buttons.styles) |
| `Gradients/GrayStop1` and `Gradients/GrayStop2` | `#5D646D` and `#464D56` | `backGroundGradient` on Button in [Buttons.styles](../styles/Buttons.styles) |

The Button XML also shows how other values are recorded: Arial at `16px`, a `3px` corner radius, and `0px 10px` padding. These are Button style values and can vary by widget.

Figma variables and mappView XML values are maintained manually. For example, `Control/Background/MouseDown` resolves to `#009EE3` in Figma, while the current mappView Button uses `#2F90FF` for `mouseDownBackColor`. When changing a shared value, compare the relevant variants and widget attributes, then review the result on the target panel. See [Figma to mappView](figma-to-mappview.md).
