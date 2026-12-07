<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Blind 75 in Java: a binary tree is visited level by level.">
  </picture>
</p>

Java solutions to problems from Striver's Blind 75 sheet. Each file explains the approach and the time and space cost in a header comment, then solves the problem with a small `main` to try it.

![Java](https://img.shields.io/badge/Java-1A2F3F?logo=openjdk&logoColor=FF9E64)
![Solved](https://img.shields.io/badge/solved-9_files-1A2F3F?labelColor=1A2F3F&color=B4F8C8)

## Solutions

| Problem | Approach | Time | Space |
|---|---|---|---|
| Two Sum | Brute force, then HashMap | O(n^2), then O(n) | O(1), then O(n) |
| Container With Most Water | Brute force, then two pointers moving the shorter side | O(n^2), then O(n) | O(1) |
| Next Permutation | In-place rearrangement | O(n) | O(1) |
| Balanced Binary Tree | Post-order DFS returning height | O(n) | O(h) |
| Diameter of Binary Tree | Post-order DFS | O(n) | O(h) |
| Binary Tree Maximum Path Sum | Post-order DFS | O(n) | O(h) |
| Binary Tree Level Order Traversal | BFS with a queue | O(n) | O(n) |
| Binary Tree ZigZag Level Order Traversal | BFS with a queue | O(n) | O(n) |
| Boundary Traversal of a Binary Tree | Left boundary, leaves, right boundary | O(n) | O(h) |

`h` is the height of the tree. The level order file is named `Binary Tree Level Order Traversal` without an extension.

## Run a solution

Most files declare a `public class Solution` with a `main`, so Java needs the file to be called `Solution.java`:

```bash
mkdir -p /tmp/run && cp TwoSum.java /tmp/run/Solution.java
javac -d /tmp/run /tmp/run/Solution.java && java -cp /tmp/run Solution
```

`NextPermutation.java` has no `main`, and `ContainerwithMostWater.java` and `TwoSum.java` compile under their own names. The tree solutions define their own `TreeNode` class.

Related: [Interview-DSA-Playbook](https://github.com/Nayeemshaik29/Interview-DSA-Playbook).

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
