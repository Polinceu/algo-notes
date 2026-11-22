# 算法：二叉树的三种遍历

```python
class Node:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def preorder(n, out):
    if n:
        out.append(n.val)
        preorder(n.left, out)
        preorder(n.right, out)

def inorder(n, out):
    if n:
        inorder(n.left, out)
        out.append(n.val)
        inorder(n.right, out)

root = Node(1, Node(2), Node(3))
out = []
inorder(root, out)
print(out)  # [2, 1, 3]
```

- 前序：根-左-右；中序：左-根-右；后序：左-右-根。
- 二叉搜索树的中序遍历就是排好序的序列。
- 递归写起来短，但深度大的树会爆栈，生产代码用显式栈。
