# Figma to mappView

Use the [repository styles](../styles/) to reproduce the appearance of Figma mockups in an existing Automation Studio visualization. The project targets Automation Studio 6.5.3.11, mappView 6.6.0, and ARsim / Automation Runtime 6.6.2.

## Add an existing style to a theme

1. **Choose the widget style.** Match the mappView widget to the entry in the relevant `.styles` file. For example, a standard Button uses `xsi:type="widgets.brease.Button"` in [Buttons.styles](../styles/Buttons.styles). The widget's type determines which attributes it supports.
2. **Open the target theme.** In Automation Studio's **Logical View**, go to **mapp View → Resources → Themes**. Open an existing custom theme or add a Theme package from the Object Catalog. If the theme has no **StylesSet** package, add one from the Object Catalog with the theme package selected.
3. **Bring in the style.** For one style, copy its `<Style … />` element into a `.styles` file in the theme's StylesSet package. To use a whole repository file, add a styles object from the Object Catalog in that package and copy the source XML into it. Resolve style ID collisions for the same widget type within the theme. For a first test, name the copied Button style `HmiButton`. The reserved ID `default` changes the default appearance of that widget type. Fill in or omit any empty placeholder attributes as appropriate.
4. **Check both XML references.** The theme's `.stylesset` file must reference the root `<Styles id="…">` of the imported file. The `.theme` file must reference the root `<StylesSet id="…">` of that style set. Use the IDs Automation Studio shows for your project.
5. **Select the theme and apply the style.** Add the theme to the target visualization's `.vis` configuration in **Configuration View** if needed. In the **Content Editor**, preview that theme, select a Button, and choose `HmiButton` in its **Style** property. If the appearance differs, check for styleable properties set directly on that widget.
6. **Build and verify at runtime.** Run the visualization in ARsim or on the target. Compare the Button's normal, pressed, and disabled appearance with the Figma mockup. Check any fonts or media referenced by your theme are available in the project.

<!-- Add screenshots of the Logical View, StylesSet reference, and widget Style selector here. -->

## Example reference chain

For a `.styles` object whose root ID is `myStyles1`, as in the repository's `Buttons.styles`, the two referencing files can look like this. If you copied into an already registered styles file, use that file's ID.

```xml
<!-- HmiStyles.stylesset -->
<StylesSet id="HmiStyles" xmlns="http://www.br-automation.com/iat2015/stylesset/engineering/v1">
  <Styles refId="myStyles1" />
</StylesSet>
```

```xml
<!-- HmiTheme.theme -->
<Theme id="HmiTheme" xmlns="http://www.br-automation.com/iat2015/theme/engineering/v1">
  <StylesSet refId="HmiStyles" />
</Theme>
```

The widget's **Style** property uses the `id` of the individual `<Style>` entry, such as `HmiButton`. The `.stylesset` uses the root ID of the whole `.styles` file.

## Translate a Figma control

| Figma detail | mappView implementation |
| --- | --- |
| `LabelText` on Buttons | Set `text` on the widget instance. Set `textColor` and the font in the style. |
| `Image` and `ShowImage` on Buttons | Choose a project media resource for the widget's `image` where needed. Check the widget's supported image and color properties for its states. |
| `State` variant | Configure the widget's runtime behavior and apply the style attributes it supports for each state, such as `mouseDownTextColor` or `disabledTextColor` on Button. |
| Fill, gradient, and corner radius | Use the widget's supported `backColor` or `backGroundGradient` and `cornerRadius` attributes. |

Figma instances and SVG widget illustrations help specify the design. Build the actual screen with native mappView widgets and configure their actions and data bindings in Automation Studio. See [design tokens](design-tokens.md) for worked color mappings.

[B&R Automation Help: Creating a theme](https://help.br-automation.com/en/6/visualization/mappview/engineering/themesandstyles/createtheme.html) · [B&R example: Adding a custom style to a StylesSet](https://community.br-automation.com/t/status-indicators/404)
