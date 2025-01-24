<h1>
  <span class="headline">Trees in Java</span>
  <span class="subhead">Trees</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Describe a tree data structure
- Implement and use a tree data structure in Java programs

## Introduction to trees
A Tree is a non-linear and hierarchical data structure consisting of nodes where:
- One node is designated as the **root**.
- Each **parent node** may have multiple **child nodes** connected by **edges**.
- Nodes without children are **leaf nodes**.

![A visual representation of a tree data structure showing nodes and their relationships](./assets/Trees.png)
### Terminologies in tree data structures
- **Sibling nodes** : The nodes that share the same parent node are called sibling nodes.
- **Internal nodes** : Nodes with at least one child node are called internal nodes.
- **Ancestor node** : Any predecessor node on a path between a specific node and the root node is called it's ancestor node.
- **Descendant node** : The child nodes and all the successor nodes of a specific node are called its descendant nodes. 
- **Depth of a node** : The depth of a specific node in a tree is defined as the number of edges in the shortest path between the root node and the specified node.
- **Height of a leaf node** : The height of a leaf node is defined as the number of edges in the longest path between the root node and the specified leaf node.

### Properties of a tree data structure
- Recursion means reducing something in a self-similar manner. The tree is also known as a **recursive data structure** because, starting from the root node, the structure of a parent node with 0 or more child nodes keeps on repeating.
- A tree with **n nodes** will have **(n - 1) edges**.

## Operations in a tree data structure
|Operation|Description|Time Complexity|
|:---|:---|:---|
|**Insertion**| Adding a node.| A maximum of O(n) depending on the depth of the parent node where a child node needs to be added.|
|**Deletion**|Removing a node.| O(n)|
|**Traversal**|Visiting and reading all nodes.|O(n)|
|**Search**|Locating a particular node.|O(n)|

## Implementation of a tree node class
```java
class TreeNode {
    int data;
    List<TreeNode> children;

    public TreeNode(int data) {
        this.data = data;
        this.children = new ArrayList<>();
    }
}
```

## Implementation of a tree data structure class
```java
class GeneralTree {
    TreeNode root;

    public GeneralTree(int rootData) {
        root = new TreeNode(rootData);
    }

    public void addChild(TreeNode parent, int childData) {
        parent.children.add(new TreeNode(childData));
    }

    public void traverse(TreeNode node) {
        if (node == null) return;
        System.out.print(node.data + " ");
        for (TreeNode child : node.children) {
            traverse(child);
        }
    }
}
```

## Demonstration of a tree data structure usage
Let's understand how a tree data structure can be used in a program using an example of an org chart implementation.
```java
public class TreeDemo {
    public static void main(String[] args) {
        GeneralTree orgTree = new GeneralTree(1); // CEO
        TreeNode ceo = orgTree.root;

        // Add departments under CEO
        TreeNode sales = new TreeNode(2);
        TreeNode marketing = new TreeNode(3);
        TreeNode tech = new TreeNode(4);

        ceo.children.add(sales);
        ceo.children.add(marketing);
        ceo.children.add(tech);

        // Add employees under Sales
        sales.children.add(new TreeNode(5));
        sales.children.add(new TreeNode(6));

        // Traverse the tree
        System.out.println("Organization Hierarchy:");
        orgTree.traverse(orgTree.root);
    }
}
```
## Final reflections
- A tree is a non-linear data structure that represents data in a hierarchical manner, with nodes connected by edges, resembling a tree structure with a root node at the top and branches extending downwards. 
- The root node of the tree is considered the starting point for traversing the structure. 
- The average operational time complexity of a tree data structure is O(n).