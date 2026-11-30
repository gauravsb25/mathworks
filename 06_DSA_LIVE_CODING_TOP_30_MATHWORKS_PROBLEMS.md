# MathWorks OA & CodePair Live-Coding Top Problems Guide
**Based on:** Downloaded MathWorks LeetCode Company CSVs (`./downloaded_resources/`) + IIT Campus GFG/LeetCode Discuss Reports  
**Study Time:** Day 3 Full Day

---

## GOLDEN RULES FOR MATHWORKS HACKERRANK CODEPAIR
1. **Dual-Language OA Rule:** If you still have an Online Test, check whether Q1 and Q2 must be submitted in **two different languages** (e.g., Q1 in Python, Q2 in C or Java).
2. **Never Type in Silence in CodePair:**
   - Minute 0–2: Clarify constraints, input range, negative numbers, `NULL`/empty edge cases.
   - Minute 2–5: State brute force ($O(N^2)$) -> state optimal approach ($O(N)$ / $O(N \log N)$) + space complexity **before** writing code.
   - Minute 5–20: Write modular, readable code with meaningful variable names (`window_sum`, not `x1`).
   - Minute 20–25: Dry-run a small test case + 1 edge case line-by-line out loud!
3. **Embedded Bonus:** Whenever you write recursion (Tree/Graph DFS), add one sentence: *"In Python/desktop this recursion uses $O(H)$ call stack, whereas on a stack-constrained embedded MCU I would convert this to an explicit iterative queue/stack!"* — **Interviewers LOVE this!**

---

## TIER 1: Exact High-Frequency MathWorks Problems (Must Code Cold!)

### 1. Minimum Cost Tree From Leaf Values (LeetCode 1130 — #1 Historical MathWorks Tag!)
- **Problem:** Given array `arr` of positive integers representing leaves of an in-order binary tree where each internal node's value = `(max leaf in left subtree) * (max leaf in right subtree)`, minimize the sum of non-leaf node values.
- **Optimal Trick ($O(N)$ Monotonic Decreasing Stack!):**
  Every time we merge two adjacent values, the smaller one disappears as a max-representative and pays cost `smaller * min(left_neighbor, right_neighbor)`. Maintain a decreasing stack!
```python
def mctFromLeafValues(arr: list[int]) -> int:
    res = 0
    stack = [float('inf')]  # Sentinel
    for a in arr:
        while stack[-1] <= a:
            mid = stack.pop()
            res += mid * min(stack[-1], a)
        stack.append(a)
    while len(stack) > 2:
        res += stack.pop() * stack[-1]
    return res
```

### 2. Reshape the Matrix (LeetCode 566) & Rotate $N \times N$ Matrix 90° In-Place (LeetCode 48)
*(MATLAB literally means MATrix LABoratory — matrix indexing is a MathWorks staple!)*
```c
// 1D-to-2D Mapping for Reshape (r_old * cols_old + c_old == idx == r_new * cols_new + c_new):
// out[idx / new_cols][idx % new_cols] = mat[idx / old_cols][idx % old_cols];

// Rotate N x N Matrix 90 Degrees Clockwise In-Place: O(N^2) time, O(1) space!
void rotate_90_clockwise(int **mat, int n) {
    // Step 1: Transpose across main diagonal (swap mat[i][j] with mat[j][i] for j > i)
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int tmp = mat[i][j];
            mat[i][j] = mat[j][i];
            mat[j][i] = tmp;
        }
    }
    // Step 2: Reverse each row left-to-right
    for (int i = 0; i < n; i++) {
        for (int l = 0, r = n - 1; l < r; l++, r--) {
            int tmp = mat[i][l];
            mat[i][l] = mat[i][r];
            mat[i][r] = tmp;
        }
    }
}
```

### 3. Reverse Linked List (LC 206) & Reverse Nodes in $k$-Group (LC 25) & Cycle Detection (LC 141/142)
*(Pointer surgery in C is the #1 way Embedded panels test whether you truly understand pointers!)*
```c
struct ListNode {
    int val;
    struct ListNode *next;
};

// Iterative Reverse Linked List: O(N) time, O(1) space
struct ListNode* reverseList(struct ListNode* head) {
    struct ListNode *prev = NULL, *curr = head;
    while (curr != NULL) {
        struct ListNode *next_tmp = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next_tmp;
    }
    return prev;
}

// Reverse Nodes in k-Group: O(N) time, O(1) space
struct ListNode* reverseKGroup(struct ListNode* head, int k) {
    struct ListNode dummy = {0, head};
    struct ListNode *group_prev = &dummy;

    while (1) {
        struct ListNode *kth = group_prev;
        for (int i = 0; i < k && kth != NULL; i++) kth = kth->next;
        if (kth == NULL) break; // Fewer than k nodes left -> leave as-is!

        struct ListNode *group_next = kth->next;
        struct ListNode *prev = group_next, *curr = group_prev->next;
        while (curr != group_next) {
            struct ListNode *tmp = curr->next;
            curr->next = prev;
            prev = curr;
            curr = tmp;
        }
        struct ListNode *old_group_head = group_prev->next;
        group_prev->next = kth;
        group_prev = old_group_head;
    }
    return dummy.next;
}
```
- **Floyd's Cycle Entry Node (LC 142):** Advance `slow = slow->next`, `fast = fast->next->next`. When `slow == fast`, reset `ptr1 = head` and advance both `ptr1` and `slow` by 1 step until `ptr1 == slow` -> exact cycle start node!

### 4. Task Scheduler (LeetCode 621 — OS/CPU Cooldown Scheduling!)
- **Problem:** Given CPU tasks `['A','A','A','B','B','B']` and cooldown `n` between identical tasks, find minimum intervals needed.
- **$O(N)$ Math Formula:** Let `max_freq` be highest task count, and `num_max` be how many distinct tasks tie for `max_freq`:
  $$\text{ans} = \max\Big(\text{len(tasks)},\; (\text{max\_freq} - 1) \times (n + 1) + \text{num\_max}\Big)$$

### 5. Number of Islands (LC 200) / Max Area of Island (LC 695) — Iterative BFS Version!
```python
from collections import deque

def numIslands(grid: list[list[str]]) -> int:
    if not grid:
        return 0
    rows, cols = len(grid), len(grid[0])
    islands = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                islands += 1
                grid[r][c] = '0'
                q = deque([(r, c)])  # Iterative BFS avoids recursion stack overflow!
                while q:
                    cr, cc = q.popleft()
                    for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                        nr, nc = cr + dr, cc + dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1':
                            grid[nr][nc] = '0'
                            q.append((nr, nc))
    return islands
```

### 6. Valid Parentheses (LC 20) & Implement Queue Using Two Stacks (LC 232)
- **Queue Using Two Stacks (`in_stack`, `out_stack`):**
  - `push(x)` -> `in_stack.append(x)` ($O(1)$).
  - `pop()` / `peek()` -> If `out_stack` is empty, move all elements from `in_stack` to `out_stack`; then pop/peek `out_stack[-1]` (**Amortized $O(1)$** because each element moves at most twice!).

### 7. Counting Bits $0..n$ in $O(n)$ DP (LeetCode 338)
```c
// dp[i] = dp[i >> 1] + (i & 1)   OR   dp[i] = dp[i & (i - 1)] + 1
for (int i = 1; i <= n; i++) {
    ans[i] = ans[i >> 1] + (i & 1);
}
```

### 8. LRU Cache (LeetCode 146 — Favorite Low-Level Design Question!)
- **Data Structure:** `HashMap<key, Node*>` + **Doubly Linked List** (most-recently-used at `head`, least-recently-used at `tail`).
- Both `get(key)` and `put(key, val)` run in strict **$O(1)$** time! Always use dummy `head` and dummy `tail` sentinel nodes so `remove(node)` and `insert_front(node)` have zero `NULL` edge-case bugs!

### 9. Total Cost to Hire K Workers (LeetCode 2462 — Top Recent MathWorks OA Problem!)
- Maintain two Min-Heaps (`left_heap` of first `candidates` workers, `right_heap` of last `candidates` workers) with two pointers `l <= r` refilling whichever side gets popped in $O((k + \text{candidates}) \log(\text{candidates}))$!

### 10. Binary Search on Answer Pattern (LC 2861 Maximum Number of Alloys / Koko Bananas)
- Whenever a MathWorks OA asks *"Maximize $X$ subject to budget / time monotonic constraint"*, binary search `mid` in `[0, upper_bound]` with an $O(N)$ `can_make(mid)` feasibility check!

---

## TIER 2: Quick-Scan Checklist of Remaining MathWorks Tagged Problems
Review the 2-line core idea for each of these (from `./downloaded_resources/MathWorks_LeetCode_*.csv`):
1. **Degree of an Array (LC 697):** Track `first_idx[x]`, `last_idx[x]`, `count[x]` in 1 pass; minimize `last - first + 1` among elements with `count == max_count`.
2. **Group Anagrams (LC 49):** Map 26-char frequency tuple `tuple(counts)` -> list of strings in $O(N \cdot L)$.
3. **Validate Binary Search Tree (LC 98):** Pass `(low, high)` strict range down recursion (`-inf, +inf`); never check only immediate children!
4. **Verify Preorder Sequence in BST (LC 255):** Monotonic decreasing stack tracking `lower_bound` popped whenever we enter a right subtree!
5. **Unique Paths II (LC 63) & House Robber (LC 198):** 1D space-optimized DP (`O(cols)` / `O(1)` extra RAM!).
6. **Number of Operations to Make Network Connected (LC 1319):** If `len(edges) < n - 1` return `-1`; else count connected components $C$ via Union-Find / BFS and return $C - 1$.
7. **Longest Palindromic Substring (LC 5) / Subsequence (LC 516):** Expand around $2N - 1$ centers in $O(N^2)$ time & $O(1)$ space (LC 5); 2D interval DP `dp[i][j]` for subsequence (LC 516).
8. **Maximum Difference `arr[j] - arr[i]` ($j > i$):** Track `min_so_far` in one pass ($O(N)$ time, $O(1)$ space).
9. **Count Subarrays With Fixed Bounds (LC 2444):** Sliding window tracking `last_min_k`, `last_max_k`, and `last_bad_idx`: add `max(0, min(last_min_k, last_max_k) - last_bad_idx)` at each step!
10. **Circular Buffer / Producer-Consumer Queue:** Review Part 6.1 of `03_EMBEDDED_C_POINTERS_BITWISE_SNIPPETS_BIBLE.md`!
