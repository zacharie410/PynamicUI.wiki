# Element Hierarchy - Wiki Page

In PynamicUI, each virtual element created using the `createElement` class is part of a hierarchy, much like the structure of elements in an HTML document. This hierarchy is crucial for organizing and managing UI components efficiently. Understanding the parent-child relationships between elements is essential for building complex and dynamic user interfaces.

## Parent-Child Relationship

In PynamicUI, the parent-child relationship is established when an element is created with another element as its parent. The parent element contains one or more child elements. This relationship is represented in a tree-like structure, where the root element is the highest-level parent, and the leaf elements are the children.

```python
# Parent element
parent = createElement(dom, "Frame")

# Child elements
child1 = createElement(parent, "Button", props={"text": "Child 1"})
child2 = createElement(parent, "Label", props={"text": "Child 2"})
child3 = createElement(parent, "Entry")
```

In this example, the `parent` element is a `Frame`, and it has three child elements: `child1`, `child2`, and `child3`, which are a `Button`, `Label`, and `Entry`, respectively.

## Storing Parent and Child References

To maintain the parent-child relationships, the `createElement` class stores references to both the parent and child elements. When a child element is created using the `createElement` constructor, it is automatically added to the parent element's list of children.

```python
class createElement:
    def __init__(self, parent, tag, name=None, props=None, children=None, place=None, visible=True, hooks=None, style=None):
        self.parent = parent
        self.children = children or []  # List of child elements
        # ...
        if self.parent:
            self.parent.appendChild(self)
```

As shown in the constructor of the `createElement` class, the `parent` argument is used to specify the parent element, and the `children` argument is used to store a list of child elements. The `appendChild` method is called to add the newly created child element to the parent's list of children.

## Traversing the Element Hierarchy

The element hierarchy is essential for various operations in PynamicUI, such as rendering elements, updating properties, and managing state. Traversing the element hierarchy allows efficient propagation of changes and updates throughout the UI.

The parent-child relationship also facilitates conditional rendering, where elements can be shown or hidden based on certain conditions. When a parent element's visibility is toggled, all its children will also be affected accordingly.

## Avoid Changing Parent During Rendering

While the parent-child relationship is an essential aspect of the element hierarchy in PynamicUI, it is not recommended to attempt to change the parent of an element during the rendering process. Modifying the parent-child relationship dynamically while rendering can lead to unexpected behavior and unnecessary slowdown in the application.

### The Issue with Altering Hierarchy Live

Changing the parent of an element dynamically during rendering can create issues with layout and widget management. Widgets that are already rendered and associated with a specific parent may not be repositioned correctly when their parent is changed. This can result in overlapping or misaligned elements, leading to a cluttered and confusing user interface.

Moreover, altering the hierarchy live can cause unnecessary re-renders and updates of the affected elements, impacting the performance of the application. Frequent changes to the element hierarchy can trigger multiple rendering cycles, leading to inefficiencies and reduced responsiveness.

### A Recommended Approach: Using Place with PynamicUI

To achieve dynamic layout and positioning of elements, it is better to utilize the `place` method provided by PynamicUI. The `place` method allows you to precisely control the position and size of elements within their parent containers. By setting relative coordinates and dimensions, you can create flexible and responsive layouts.

### Utilizing Separate Containers

Another recommended approach is to use separate containers to organize elements with different parent-child relationships. By grouping related elements within dedicated containers, you can maintain a clear and well-structured element hierarchy. This approach simplifies element management and enhances code readability.

### Design Approach Considerations

Instead of trying to alter the parent-child relationship during rendering, consider carefully planning the design of your user interface beforehand. Organize your elements logically and use appropriate containers to group related elements. This proactive design approach will lead to a more maintainable and efficient UI implementation.

By adhering to these recommendations and utilizing the provided tools like the `place` method and separate containers, you can create dynamic and responsive user interfaces in PynamicUI without introducing unnecessary complexity or performance bottlenecks.

## Conclusion

Understanding the parent-child relationship and element hierarchy is fundamental to working effectively with PynamicUI. The hierarchical structure allows for efficient management and rendering of UI components. It enables developers to create complex and dynamic user interfaces with ease while maintaining a clear and organized code structure. By leveraging the parent-child relationships, PynamicUI empowers developers to build interactive and responsive applications with a declarative and intuitive syntax.

Remember that the `createElement` class automatically handles the storage of parent-child relationships, allowing you to focus on designing and building your user interface without worrying about the underlying mechanics of the element hierarchy.