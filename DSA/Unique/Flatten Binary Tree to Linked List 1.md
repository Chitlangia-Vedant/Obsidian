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
2. Make a new Linked List() 
# Solution 1 (My Code)
```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
   
    TreeNode* flatten(TreeNode* root) {
        TreeNode* curr=root;
        if(root==nullptr) return root;
        if(root->left!=nullptr){
            curr=flatten(root->left);
            curr->right=root->right;
            root->right=root->left;
            root->left=nullptr; 
        }

        if(curr->right!=nullptr){
            curr=flatten(curr->right);
        }
        return curr;
    }
};
```