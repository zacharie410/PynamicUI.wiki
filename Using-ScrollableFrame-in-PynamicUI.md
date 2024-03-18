## Overview

`ScrollableFrame` in PynamicUI provides an efficient way to handle content that exceeds the visible area of the application window. It is particularly useful for displaying lists, lengthy text content, or any form of extendable content. This page will guide you through the process of implementing a `ScrollableFrame` and leveraging the `mount` effect for dynamic content manipulation.

## Creating a ScrollableFrame

To incorporate a `ScrollableFrame` into your PynamicUI application, follow these steps:

### Step 1: Initialize the ScrollableFrame

```python
self.referencesContainer = createElement(
    self.dom, "ScrollableFrame", style="ReferencesContainer",
    place={"relwidth": 1, "relheight": 0.5, "rely": 0.5}
)
```

- **"ScrollableFrame"**: Specifies the type of element to create.
- **style="ReferencesContainer"**: Applies predefined styles for the container.
- **place**: Dictates the size and position of the `ScrollableFrame` within its parent.

### Step 2: Add Content to the ScrollableFrame

```python
self.referencesLabel = createElement(
    self.referencesContainer, "Label", style="ReferencesLabel",
    props={"text": "References will be listed here."},
    place={"relwidth": 1, "relheight": 1}
)
```

- Content, such as a `Label`, is added to the `ScrollableFrame`. The content can be dynamically adjusted or populated based on the application's needs.

## Utilizing Mount Effects

Mount effects in PynamicUI are used to execute code when an element is rendered or removed from the UI. These can be particularly useful for dynamically setting up or tearing down resources associated with a UI component.

### Registering Mount and Unmount Effects

```python
def onElementMount(prop, element, value):
    print("Element mounted:", element.name)
    self.referencesLabel.widget.grid(row=0, column=0, padx=20)

def onElementUnmount(prop, element, value):
    print("Element unmounted:", element.name)

# Apply the effects to the referencesLabel
self.referencesLabel.useEffect(
    props=[""], hook=onElementMount, unmount=onElementUnmount
)
```

- **onElementMount**: This function is called when the element is mounted (rendered) on the UI. It is useful for setting up the layout, bindings, or other initial configurations.
- **onElementUnmount**: Invoked when the element is removed from the UI, allowing for cleanup actions.
- **useEffect**: Registers the mount and unmount effects for the specified element.

## Example Use Case

The `ScrollableFrame` combined with mount effects is particularly useful for displaying a list of references or any content that might dynamically change or extend beyond the initial visible area. This approach ensures that your application can handle varying content lengths gracefully while providing a smooth user experience.