## Padding and Margins with PynamicUI
Abstracting padding and margins with containers is a useful technique in PynamicUI for achieving consistent and well-spaced user interfaces. By using containers, you can separate the layout logic from the individual elements and create a more maintainable and organized codebase. Here are examples demonstrating how to use containers to abstract padding and margins:

Example 1: Using Containers for Padding

```python
from pynamicui import createDom, createElement

dom = createDom()

# Parent container with padding
container_with_padding = createElement(dom, "Frame", place={"relx": 0.1, "rely": 0.1, "relwidth": 0.8, "relheight": 0.8})

# Child container with padding (nested inside the parent container)
child_container_with_padding = createElement(container_with_padding, "Frame", place={"relx": 0.1, "rely": 0.1, "relwidth": 0.8, "relheight": 0.8})

# Child element inside the nested container
element_inside_child_container = createElement(child_container_with_padding, "Button", props={"text": "Button"})

# Render the virtual DOM
dom.render()
```

In this example, we use two containers to create a parent-child relationship. The `container_with_padding` is the main container with padding, and the `child_container_with_padding` is nested inside it, also with padding. The `element_inside_child_container` is a button placed inside the nested container, which will automatically inherit the padding defined in its parent containers. This way, you can easily manage padding at different levels in the UI.

Example 2: Using Containers for Margins

```python
from pynamicui import createDom, createElement

dom = createDom()

# Parent container with margin
container_with_margin = createElement(dom, "Frame", place={"relx": 0, "rely": 0, "relwidth": 1, "relheight": 1})

# Child element inside the parent container
element_inside_container_with_margin = createElement(container_with_margin, "Button", place={"relx": 0.1, "rely": 0.1, "relwidth": 0.8, "relheight": 0.8}, props={"text": "Button"})

# Render the virtual DOM
dom.render()
```

In this example, we use a single container (`container_with_margin`) to create a margin around the `element_inside_container_with_margin`. The button is placed with relative coordinates within the container, which automatically adds margins around it. By adjusting the `relx`, `rely`, `relwidth`, and `relheight` parameters of the button, you can easily control the margins between the button and the container's edges.

By using containers in this way, you can easily abstract the layout and spacing of elements in your UI, making it more modular and easier to maintain.