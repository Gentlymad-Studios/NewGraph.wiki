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
After adding the required attributes and implementing the interface your node should be immidiatley available in the GraphView.

## Creating Utility Nodes
You can also create editor only utility nodes. See the source code for the [CommentNode](https://github.com/Gentlymad-Studios/NewGraph/blob/main/Editor/Views/Nodes/CommentNode.cs) to learn more about it. 