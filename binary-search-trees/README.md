<h1>
  <span class="headline">Trees in Java</span>
  <span class="subhead">Binary Search Trees</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Describe a binary search tree data structure
- Implement and use a binary search tree data structure in Java programs

## The need for binary search trees
A normal tree data structure requires a time complexity of O(n) for insert, search and delete operations. A binary search tree uses divide and conquer approach to optimize the time complexity of these operations to O(n).

## The binary search tree (BST)
The binary search tree is a type of tree data structure with the following additional rules.
### Rule no. 1
Any parent node can have at the most two possible child nodes.
  - A **left node**
  - A **right node**

In other words, a node can have only one of the three possible descendent structures:
- No child nodes.
- One child node - either a left node or a right node.
- Two child nodes - both left node and right node.

If this rule is satisfied, then the tree data structure is called a **binary tree**.

### Rule no. 2
In a binary tree, the value in any left node must be lesser than the value in its parent node and, the value in any right node must be greater than the value in its parent node.

```
left node < parent node < right node
```
If this rule is also satisfied, then the binary tree can be called as a **binary search tree**.

![Image showing the difference between binary tree and binary search tree](./assets/BST.png)

### Advantages of BST
- Searching an element in the binary search tree is easy as we always have a hint that which subtree has the desired element.
- Insertion and deletion operations are faster in BST compared to even linear data structures such as array and linked lists.
- A binary search tree is a data structure that naturally lends itself to recursive operations. Its structure mirrors the way recursive algorithms would traverse it, effectively creating a "recursion tree" that visually represents the recursive calls made during operations like searching or traversing the BST. 

## Types of BST
### Full BST
![Two images showing examples of full binary search trees](./assets/FullBST.png)
A full BST, also known as a strict BST or proper BST, is one in which all the nodes contain either 0 or 2 children.

### Balanced BST
![Two images showing examples of balanced binary search trees](./assets/BalancedBST.png)
A Balanced BST is one in which the height of the left and right subtrees of any node differ by at most one. It ensures that traversing the height of the tree is always `𝑂(log⁡ 𝑛)` where `n` is the number of nodes. This structure guarantees optimal time complexity for all BST operations. Balanced BSTs are also full BSTs.


### Perfect BST
![An image showing an example of a perfect binary search tree](./assets/PerfectBST.png)
A perfect BST is one in which all the internal nodes have 2 child nodes and all the leaf nodes are at the same depth. Perfect BSTs are also full and Balanced BSTs.

### Unbalanced BST
![Two images showing examples of unbalanced binary search trees](./assets/UnbalancedBST.png)
An Unbalanced BST does not maintain strict conditions regarding the height of the left and right subtrees. Consequently, unbalanced BSTs can have a much greater height for large datasets, leading to inefficiencies. The average time complexity of operations in unbalanced BSTs are always above `O(log n)`. 

### Degenerate BST
![Three images showing examples of degenerate binary search trees](./assets/DegenerateBST.png)
A degenerate BST is a type of unbalanced BST in which all the internal nodes have only one child node. They are termed as degenerate because they have the worst time complexity `O(n)` of insert, delete and search operations among all types of BSTs. In other words, a BST that has degenerated into a singly linked list is called a degenerate BST. If all the internal nodes have only a left child node, then its called left-skewed degenerate BST. If all the internal nodes have only a right child node, then its called right-skewed degenerate BST. 

## Implementation of a BST node class
```java
class BSTNode {
    int data;
    BSTNode left, right;

    public BSTNode(int data) {
        this.data = data;
        left = right = null;
    }
}
```

## Implementation of a BST data structure class
```java
class BinarySearchTree {
    private BSTNode root;

    public void insert(int key) {
        root = insertRec(root, key);
    }

    private BSTNode insertRec(BSTNode root, int key) {
        if (root == null) {
            root = new BSTNode(key);
            return root;
        }
        if (key < root.data)
            root.left = insertRec(root.left, key);
        else if (key > root.data)
            root.right = insertRec(root.right, key);
        return root;
    }

    public void inorderTraversal() {
        inorderRec(root);
    }

    private void inorderRec(BSTNode root) {
        if (root != null) {
            inorderRec(root.left);
            System.out.print(root.data + " ");
            inorderRec(root.right);
        }
    }

    public boolean search(int key) {
        return searchRec(root, key);
    }

    private boolean searchRec(BSTNode root, int key) {
        if (root == null) return false;
        if (root.data == key) return true;
        return key < root.data ? searchRec(root.left, key) : searchRec(root.right, key);
    }
}
```
## Demonstration of a BST data structure usage
Let's understand how a BST data structure can be used in a program using an example of a phone book implementation.
```java
public class BSTDemo {
    public static void main(String[] args) {
        BinarySearchTree phoneBook = new BinarySearchTree();

        // Add numbers to the phone book
        phoneBook.insert(5551234);
        phoneBook.insert(5555678);
        phoneBook.insert(5559012);
        phoneBook.insert(5553456);

        // Display numbers in sorted order
        System.out.println("Phone Numbers in Sorted Order:");
        phoneBook.inorderTraversal();

        // Search for a number
        int searchKey = 5555678;
        System.out.println("\nSearching for " + searchKey + ": " + 
            (phoneBook.search(searchKey) ? "Found" : "Not Found"));
    }
}
```
## Final reflections
A Binary Search Tree (BST):
1. Is a tree where each node can have at most two children, and the left child's value is smaller, while the right child's value is larger than the parent node.
2. Implements insertion, in-order traversal, and search using recursive helper methods.
3. Might have varied time complexity for its operations, depending on its type. The best case is O(log n) for a Balanced BST. The worst case is O(n) for a degenerate BST, which is equivalent to a linked list.

## Independent practice
(20 min)

Implement a library management program using Binary Search Tree (BST) to handle the following tasks:
- Define a `BSTNode` class to represent each node of the BST.
- Define a `LibraryBST` class with methods for:
   - Insertion (`insert`).
   - In-order Traversal (`printInOrder`).
   - Searching (`search`).
- In the `main` method:
  1. Insert the following Book IDs into the BST: `101`, `89`, `145`, `72`, `99`, `120`, `160`.
  2. Print the Book IDs in **ascending order** using an **in-order traversal**.
  3. Search for a Book ID (user input) to determine if it is available in the library.

