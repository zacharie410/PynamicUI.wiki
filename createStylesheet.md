# createStylesheet Class - Wiki Page

## Introduction

The `createStylesheet` class is an essential component of the PynamicUI library that facilitates the creation and management of stylesheets. Stylesheets in PynamicUI are used to define and apply styles to UI components, allowing developers to customize the appearance and visual attributes of their user interfaces. With the `createStylesheet` class, developers can dynamically add and modify styles, including nested styles that inherit properties from existing styles. This provides a flexible and efficient way to define and maintain consistent styles throughout the application.

## Class Overview

The `createStylesheet` class offers the following key features for working with stylesheets:

1. **Stylesheet Initialization:** The class initializes an empty stylesheet dictionary, which will store all the defined styles.

2. **Adding Styles:** Developers can add styles to the stylesheet using the `addStyle` method. Styles are stored as key-value pairs, where the key represents the style name, and the value is a dictionary containing the style properties.

3. **Adding Nested Styles:** The class supports the creation of nested styles using the `addNestedStyle` method. Nested styles inherit properties from existing styles and allow for customization by updating specific attributes.

4. **Style Inheritance and Updates:** Nested styles inherit properties from their parent styles. When adding a nested style, the class creates a copy of the parent style and updates it with the specified changes, ensuring that the nested style retains the original properties while incorporating the updates.

## Methods and Functionality

1. `__init__(self)`: Constructor method that initializes an empty stylesheet dictionary.

2. `addStyle(self, styleName, style)`: Adds a new style to the stylesheet. The style is defined as a dictionary of properties, where the keys represent the attribute names, and the values represent their corresponding values.

3. `addNestedStyle(self, inheritsFrom, name, updateArgs)`: Adds a nested style to the stylesheet. The nested style inherits properties from an existing style specified by `inheritsFrom`. The `updateArgs` parameter is a dictionary of attribute-value pairs that will update specific attributes of the nested style.

## Usage Example

```python
# Create a stylesheet instance
styles = createStylesheet()

# Adding styles dynamically
styles.addStyle("PrimaryButton", {
    "font": ("Arial", 14, "normal"),
    "fg_color": "grey",
    "bg_color": "blue"
})

styles.addStyle("SecondaryButton", {
    "font": ("Arial", 14, "normal"),
    "fg_color": "black",
    "bg_color": "green"
})

# Adding a nested style that inherits from "PrimaryButton" and updates "fg_color"
styles.addNestedStyle("PrimaryButton", "NestedPrimaryButton", {
    "fg_color": "darkblue",
})
```

## Conclusion

The `createStylesheet` class in the PynamicUI library provides a convenient and flexible way to define and manage styles for UI components. By using this class, developers can create stylesheets, add styles, and introduce nested styles that inherit properties from existing styles. This enables the customization and consistency of the visual attributes of user interfaces in Python desktop applications. With the ability to dynamically update and maintain styles, PynamicUI empowers developers to create visually appealing and engaging user interfaces that align with their application's design and branding.