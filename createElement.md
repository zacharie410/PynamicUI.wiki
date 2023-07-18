# createElement Class - Wiki Page

## Introduction

The `createElement` class is a fundamental component of the PynamicUI library, responsible for dynamically creating and managing virtual elements that form the building blocks of user interfaces. With `createElement`, developers can define and manipulate UI components using a declarative syntax similar to HTML elements. These virtual elements are seamlessly translated into corresponding tkinter widgets through CustomTkinter, allowing for the efficient rendering of interactive and responsive user interfaces.

## Class Overview

The `createElement` class provides a wide range of functionalities for UI element creation and management:

1. **Element Creation:** The class enables the creation of virtual elements with various properties, including tags, names, properties, children, placements, visibility, hooks, and styles.

2. **Element Rendering:** Virtual elements are efficiently rendered as tkinter widgets within the application window, allowing the UI to be visually displayed to users.

3. **Unmounting and Mounting:** The class supports unmounting elements to remove them from the UI hierarchy, as well as mounting them back for display and interaction.

4. **Hooks and Effects:** Developers can utilize hooks and effects to add custom logic and side effects to elements. Hooks allow actions to be performed when elements mount, unmount, or update, while effects enable responses to changes in state or other properties.

5. **State Management:** Elements can be associated with states, and developers can manage state changes and triggers for automatic UI updates.

6. **Styling and Style Updates:** The class supports the application of styles to elements, allowing developers to define and manage styles efficiently.

## Methods and Functionality

1. `__init__(self, dom, tag, name=None, props=None, children=None, place=None, visible=True, hooks=None, style=None)`: Constructor method that initializes the `createElement` class. It sets up the virtual element with provided properties and configurations.

2. `render(self, parent)`: Renders the virtual element as a tkinter widget within the parent element.

3. `unmount(self)`: Unmounts the element and its children, removing them from the UI hierarchy.

4. `mount(self)`: Mounts the element and its children, displaying them within the UI hierarchy.

5. `useEffect(self, props=[""], hook=None, unmount=None)`: Registers hooks and effects for the element, allowing developers to add custom logic and side effects.

6. `setProp(self, prop, value)`: Sets a new value for a property of the element and triggers any associated hooks.

7. `hide(self)`: Hides the element and unmounts it from the UI hierarchy.

8. `show(self)`: Displays the element and renders it within the parent element, also mounting it back.

9. `setStyle(self, style)`: Applies a new style to the element, updating its appearance.

10. `updateStyle(self)`: Updates the element's style, applying the relevant changes to the associated tkinter widget.

## Conclusion

The `createElement` class is a crucial part of the PynamicUI library, providing developers with the tools and functionalities needed to create dynamic and responsive user interfaces in Python desktop applications. By seamlessly bridging the virtual elements with tkinter widgets through CustomTkinter, `createElement` simplifies the process of UI design and interaction. Its support for hooks, state management, styling, and element rendering allows developers to build elegant and engaging user interfaces with ease and efficiency.