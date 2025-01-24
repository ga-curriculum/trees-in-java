<h1>
  <span class="headline">Trees in Java</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Solution for the independent practice task

```java
import java.util.Scanner;

class BSTNode {
    int id;
    BSTNode left, right;

    public BSTNode(int id) {
        this.id = id;
        left = right = null;
    }
}

class LibraryBST {
    private BSTNode root;

    // Insert a new Book ID into the BST
    public void insert(int id) {
        root = insertRec(root, id);
    }

    private BSTNode insertRec(BSTNode root, int id) {
        if (root == null) {
            root = new BSTNode(id);
            return root;
        }
        if (id < root.id)
            root.left = insertRec(root.left, id);
        else if (id > root.id)
            root.right = insertRec(root.right, id);
        return root;
    }

    // Print the Book IDs in ascending order
    public void printInOrder() {
        inOrderRec(root);
    }

    private void inOrderRec(BSTNode root) {
        if (root != null) {
            inOrderRec(root.left);
            System.out.print(root.id + " ");
            inOrderRec(root.right);
        }
    }

    // Search for a specific Book ID
    public boolean search(int id) {
        return searchRec(root, id);
    }

    private boolean searchRec(BSTNode root, int id) {
        if (root == null) return false;
        if (root.id == id) return true;
        return id < root.id ? searchRec(root.left, id) : searchRec(root.right, id);
    }
}

public class LibraryManager {
    public static void main(String[] args) {
        LibraryBST library = new LibraryBST();

        // Insert Book IDs
        int[] bookIDs = {101, 89, 145, 72, 99, 120, 160};
        for (int id : bookIDs) {
            library.insert(id);
        }

        // Print all Book IDs in sorted order
        System.out.println("Book IDs in Ascending Order:");
        library.printInOrder();

        // Search for a Book ID
        Scanner scanner = new Scanner(System.in);
        System.out.println("\n\nEnter a Book ID to search:");
        int searchID = scanner.nextInt();
        if (library.search(searchID)) {
            System.out.println("Book ID " + searchID + " is available.");
        } else {
            System.out.println("Book ID " + searchID + " is not available.");
        }
        scanner.close();
    }
}
```

---

#### **Expected Output**
1. **On inserting the given Book IDs and performing an in-order traversal:**
   ```
   Book IDs in Ascending Order:
   72 89 99 101 120 145 160
   ```

2. **On searching for an available Book ID (e.g., `120`):**
   ```
   Enter a Book ID to search:
   120
   Book ID 120 is available.
   ```

3. **On searching for an unavailable Book ID (e.g., `88`):**
   ```
   Enter a Book ID to search:
   88
   Book ID 88 is not available.
   ```