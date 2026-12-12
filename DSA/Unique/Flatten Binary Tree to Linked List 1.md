---
topics:
  - Linked List
  - Stack
  - Tree
  - Binary Tree
patterns:
  - DFS
classification:
  - Unique
---
[114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)

Given the `root` of a binary tree, flatten the tree into a "linked list":

- The "linked list" should use the same `TreeNode` class where the `right` child pointer points to the next node in the list and the `left` child pointer is always `null`.
- The "linked list" should be in the same order as a [**pre-order** **traversal**](https://en.wikipedia.org/wiki/Tree_traversal#Pre-order,_NLR) of the binary tree.

**Example 1:**

![](https://assets.leetcode.com/uploads/2021/01/14/flaten.jpg)

**Input:** root = [1,2,5,3,4,null,6]
**Output:** [1,null,2,null,3,null,4,null,5,null,6]

**Example 2:**

**Input:** root = []
**Output:** []

**Example 3:**

**Input:** root = [0]
**Output:** [0]

**Constraints:**

- The number of nodes in the tree is in the range `[0, 2000]`.
- `-100 <= Node.val <= 100`

**Follow up:** Can you flatten the tree in-place (with `O(1)` extra space)?

# Solution 1: Brute Force
1. Pre-Order Traverse the Binary Tree 
2. Make a new Linked List(using Tree class) with the Pre-Order Traverse output 
3. Return Linked List
# Solution 2: 
## Intuition

The required pre-order traversal is:

`1 → 2 → 3 → 4 → 5 → 6`

Our goal is to rearrange the existing pointers so that:

- Every node's `left` pointer is `nullptr`.
- Every node's `right` pointer points to the next node in pre-order traversal.

**Key Observation:** If a node has a left subtree, that entire flattened left subtree must come before its original right subtree.

Therefore, we need to:

1. Flatten the left subtree.
2. Connect the end of the flattened left subtree to the original right subtree.
3. Move the flattened left subtree to the node's right.
4. Set the node's left pointer to `nullptr`.
5. Flatten the remaining right subtree.

### Algorithm

**Step 1: Handle the base case**

If the current node is `nullptr`, there is nothing to flatten, so we return immediately.

```cpp
if (root == nullptr) return root;
```

**Step 2: Flatten the left subtree**

We recursively flatten the left subtree.

Here, `flatten()` returns the **last node (tail)** of the flattened subtree.

We store this node in `curr` because we need it to connect the flattened left subtree with the original right subtree.

```cpp
if (root->left != nullptr) {
    curr = flatten(root->left);
```

**Step 3: Connect the flattened left subtree to the original right subtree**

Since `curr` is the last node of the flattened left subtree, we connect its `right` pointer to the original right subtree.

```cpp
curr->right = root->right;
```

**Step 4: Move the left subtree to the right**

We move the left subtree to the right side and set the left pointer to `nullptr`.

This ensures that the current node follows the required linked-list structure.

```cpp
root->right = root->left;
root->left = nullptr;
```

**Step 5: Flatten the remaining right subtree**

At this point, the left subtree has been flattened and connected to the original right subtree.

We recursively flatten the remaining right subtree.

Notice that we use `curr->right` instead of `root->right`.

This is because `curr` represents the tail of the flattened left subtree, whose `right` pointer now points to the original right subtree.

The recursive call returns the tail of the entire flattened subtree, which we store in `curr`.

```cpp
if (curr->right != nullptr) {
    curr = flatten(curr->right);
}
```

**Step 6: Return the tail**

We return the last node of the flattened subtree.

This allows the parent recursive call to connect its remaining subtree without traversing the flattened list again.

```cpp
return curr;
```

## Code (Mine)

```cpp
class Solution {
public:
    TreeNode* flatten(TreeNode* root) {
        TreeNode* curr = root;
        if (root == nullptr) return root;
        if (root->left != nullptr) {
            curr = flatten(root->left);
            curr->right = root->right;
            root->right = root->left;
            root->left = nullptr;
        }
        if (curr->right != nullptr) {
            curr = flatten(curr->right);
        }
        return curr;
    }
};
```

### Dry Run

Consider the following input:

```text
        1
       / \
      2   5
     / \   \
    3   4   6
```

The recursive calls flatten the subtrees from the bottom up.

| Current Node | Operation | Returned Tail |
|---|---|---|
| 3 | No children | 3 |
| 4 | No children | 4 |
| 2 | Connect 3 to 4 | 4 |
| 6 | No children | 6 |
| 5 | No left subtree | 6 |
| 1 | Connect 4 to 5 | 6 |

**Final Flattened Tree:**

```text
1
 \
  2
   \
    3
     \
      4
       \
        5
         \
          6
```

## Complexity Analysis

**Time Complexity: O(N)**

Each node is visited once, and we perform a constant number of pointer operations at each node.

**Space Complexity: O(H)**

The recursion stack requires space proportional to the height of the tree.

- Balanced Binary Tree: O(log N)
- Skewed Binary Tree: O(N)

Therefore, the worst-case space complexity is **O(N)**.

### Key Takeaway

The important idea behind this solution is that **each recursive call returns the tail of its flattened subtree**.

This allows us to connect the flattened left subtree to the original right subtree in constant time, without traversing the linked list to find its last node.

**Note:** Although the solution modifies the tree in-place, it does not achieve the follow-up's O(1) extra-space requirement because it uses recursion.
# Solution 3: O(1) Space

In order to properly connect the **linked list**, we'll need to start at the bottom and work up. This means that we'll need to move in _reverse_ **pre-order traversal** order through the **binary tree**. Since pre-order traversal is normally **"node, left, right"**, we'll have to move in the reverse order of **"right, left, node"**.

In order to complete this solution in **O(1) space**, we won't be able to conveniently backtrack via a **stack**, so the key to this solution will be to retreat all the way back up to the **root** each time we reach a leaf. This will push the **time complexity** to **O(N^2)**.

We'll want to first set up **head** and **curr** to keep track of the head of the linked list we're building and the current node we're visiting. We'll know we're finished once **head = root**.

To follow the reverse pre-order traversal order, we'll first attempt to go right and then left. Since we're backtracking to **root**, however, we'll eventually run back into the same node that we've set as **head** doing this. To prevent this, we'll stop _before_ moving to the **head** node and sever the connection.

Now that we can't run into already-completed territory, we can be confident that any leaf we move to must be the next value for **head**, so we should connect it to the old **head**, update **head**, and reset back to the **root**.

As noted before, once **head = root**, we've finished our traversal and can exit the function.

- _**Time Complexity: O(N^2)** where **N** is the number of **nodes** in the binary tree, due to repeated backtracking to root_
- _**Space Complexity: O(1)**_
## CODE
```cpp
class Solution {
public:
    void flatten(TreeNode* root) {
        TreeNode *head = nullptr, *curr = root;
        while (head != root) {
            if (curr->right == head) curr->right = nullptr;
            if (curr->left == head) curr->left = nullptr;
            if (curr->right) curr = curr->right;
            else if (curr->left) curr = curr->left;
            else curr->right = head, head = curr, curr = root;
        }
    }
};
```
# Solution 4: Morris Traversal Approach

There _is_ actually a way to traverse a binary tree with a **space complexity** of **O(1)** while staying at a **time complexity** of **O(N)**, though it does require modifying the tree's structure. In this problem that's specifically being called for, so it's a valid approach, though it won't always be appropriate to modify the source binary tree in other situations.

The approach is called the **Morris traversal**. At its heart, it takes advantage of the basic nature of ordered traversals to iterate through and unwind the tree. In a **pre-order traversal** of a binary tree, each vertex is processed in **(node, left, right)** order. This means that the entire left subtree could be placed between the node and its right subtree.

To do this, however, we'll first have to locate the last node in the left subtree. This is easy enough, since we know that the last node of a pre-order tree can be found by moving right as many times as possible from its root.

So we should be able to move through the binary tree, keeping track of the curent node (**curr**). Whenever we find a left subtree, we can dispatch a **runner** to find its last node, then stitch together both ends of the left subtree into the right path of **curr**, taking heed to sever the left connection at **curr**.

Once that's done, we can continue to move **curr** to the right, looking for the next left subtree. When **curr** can no longer move right, the tree will be successfully flattened.

![Morris Traversal Visual](https://i.imgur.com/sqnrz9m.gif)

- _**Time Complexity: O(N)** where **N** is the number of **nodes** in the binary tree_
- _**Space Complexity: O(1)**_

## CODE
```cpp
class Solution {
public:
    void flatten(TreeNode* root) {
        TreeNode* curr = root;
        while (curr) {
            if (curr->left) {
                TreeNode* runner = curr->left;
                while (runner->right != nullptr) runner = runner->right;
                runner->right = curr->right, curr->right = curr->left, curr->left = nullptr;
            }
            curr = curr->right;
        }
    }
};
```