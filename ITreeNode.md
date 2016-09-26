[Home](Home) > [Trees](Trees) > [ITree](ITree) > ITreeNode

# ITreeNode

`ITreeNode` is the interface used to represent the nodes of an [ITree](ITree) instance.  A `ITreeNode` provides properties for storing a key and value at the node and obtaining information about it's children.

# API

Again we assume a `ITreeNode<String, int>` for simplicity in our examples:

```csharp

//Get the Key
String key = node.Key;

//Get the Value
int value = node.Value;

//Does the node have children?
bool hasChildren = node.HasChildren;

//How many children does the node have
int childCount = node.ChildCount;
```