## General Usage
1. Go to Tools/GraphWindow to Open the graph window. This is your hub where all graphs are created.
2. Click on the "Create" button to create your first graph.

## Creating new Nodes
Creating new Nodes is done by adding certain Attributes (```[Node]```,```[Output]```,```[GraphDisplay]```,```[PortList]```) and implement the ```INode``` interface in a serializable class.

Here is a simple example:
```c#
// Make sure your class is serializable
// And add the Node attribute. Here you can define a special color for your node as well as organize it with subcategories.
[Serializable, Node("#007F00FF", "Special")]
public class AnotherTestNode : INode { // Make sure to implement the INode interface so the graph can serialize this easily.
    // with the output attribute you can create visual connectable ports in the graph view to connect to other nodes.
    // it is important to also add the SerializeReference attribute, so that unity serializes this field as a reference.
    [Output, SerializeReference]
    public TestNode output = null;
    
    // With the PortList attribute you can instruct the graph view to visualize a dynamic list of ports. 
    [PortList, SerializeReference]
    public List<TestNode> dataList;

    [Serializable]
    public class SpecialData {
        [Output, SerializeReference] // You can assign outputs and all other attributes in nested classes!
        public TestNode anotherOutput = null;
        // Per default, all data will show up automatically in the side inspector in the GraphView.
        // if you wish to display something directly on the node use the GraphDisplay attribute.
        [GraphDisplay(DisplayType.BothViews)] // DisplayType.BothViews visualizes this field both in the inspector and the node itself. 
        public bool toggle;
    }
    public SpecialData specialData;
}
```
After adding the required attributes and implementing the interface your node should be immediately available in the GraphView.

## Attributes & Interfaces
### `INode` Interface
* Every class that should show up as a node needs to implement the `INode` interface in addition to the `Node` attribute.
* This interface is completely empty and does not have any additional requirements.

### `[Node]`
* This attribute needs to be added to every class that should show up as a Node in the graph.

The node attribute contains _3 optional_ fields:
* **Color:** Provide a hex code to tint the node in a custom color. The following format is required: `#RRGGBBAA` (Example: `#ff0000ff` for fully red)
* **Categories:** Define optional sub categories for the context menu. Format requirements: `"SubCategory/SubSubCategory/"`.
* **InputPortCapacity:** Define if multiple nodes are allowed to connect to this node. Default: Allow Multiple connections.

### `[Output]`
* This attribute needs to be added to every field that should receive a connectable port.
* In addition to the `[Output]` attribute every field also requires a `[SerializeReference]` attribute.
* Commonly you want to add the `[Output]` attribute to every field that should reference another node.

### `[PortList]`
* This attribute needs to be added to every field that represents a list of connectable ports.
* In addition to the `[PortList]` attribute every field using this attribute also requires a `[SerializeReference]` attribute.
* Commonly if you require a list of referenceable nodes, you want to add this list.

### `[GraphDisplay]`
* This is an optional property that can be added to any field of a node enabled class.
* With this you can control how and where this field should be visualized.

You can provide _2 fields_:
* **DisplayType:** Control how and where this field should be visualized. Possible values: `Hide`, `Inspector`, `NodeView`, `BothViews`
* **Editability:** Control where the field is editability. Possible values: `None`, `Inspector`, `NodeView`, `BothViews`

## Creating Utility Nodes
You can also create editor only utility nodes. Utility nodes are meant to be editor only nodes and are stripped away in on runtime. They allow you to do pretty much anything, including operating on custom data, custom UI and custom logic.

### Creation Process

1. To create a Utility Node you need to make sure you are in an Editor only environment by either using the _Editor magic folder_ or an _editor only assembly definition file_.
2. A class that should become a UtilityNode needs to implement `INode` & `IUtilityNode` interfaces.

### Example
```c#
using UnityEngine.UIElements;

namespace NewGraph {
    [Node("#00000001")]
    public class CommentNode : INode, IUtilityNode { // To create UtilityNode you'll need to implement the IUtilityNode interface in addition to INode

        // Should a menu for the inspector be created?
        public bool CreateInspectorUI() => false;
        
        // Should a UI for the name property be shown?
        public bool CreateNameUI() => true;

        // Initialization method where you can define any custom menu creation logic
        // Here you'll be provided with the controller object of this node which allows you to access any data.
        public void Initialize(NodeController nodeController) {
            
            NodeView nodeView = nodeController.nodeView;

            // we need auto resizing, so the comment node expands to the full width of the provided text...
            nodeView.style.width = StyleKeyword.Auto;
            nodeView.AddToClassList(nameof(CommentNode));

            // comment node is a very special snowflake... :D
            // So: We completely remove all the default ui
            nodeView.ExtensionContainer.RemoveFromHierarchy();
            nodeView.InputContainer.RemoveFromHierarchy();
            nodeView.OutputContainer.RemoveFromHierarchy();
        }
    }
}
```