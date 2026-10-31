# Part 8: Advanced DSA Mastery (Pattern-First Thinking)

> **Chapter 8: Data Structures & Algorithms for Product Companies**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-Algorithmic%20Patterns%20%26%20Complexity-darkgreen?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"In a product company interview, the examiner doesn't want to see that you memorized solutions. They want to see that you recognize the pattern faster than other candidates and translate thinking to clean code under pressure."*

---

## Navigation
[← Previous: Part 7 — JVM Performance & Profiling](Part7_Chapter7_JVM_Performance.md) | [📚 Master Index](README.md) | [Next: Part 9 — Architecture & Interview Mastery →](Part9_Chapter9_Architecture_Interview.md)

---

## Table of Contents
- [8.1 Pattern Recognition Map](#81-pattern-recognition-map)
- [8.2 Array Patterns](#82-array-patterns)
  - [Two Pointers](#two-pointers)
  - [Sliding Window](#sliding-window)
  - [Prefix Sum](#prefix-sum)
- [8.3 Binary Search Patterns](#83-binary-search-patterns)
- [8.4 Linked List Patterns](#84-linked-list-patterns)
- [8.5 Stack and Queue Patterns](#85-stack-and-queue-patterns)
- [8.6 Tree Patterns](#86-tree-patterns)
- [8.7 Graph Patterns](#87-graph-patterns)
- [8.8 Heap Patterns](#88-heap-patterns)
- [8.9 Dynamic Programming Patterns](#89-dynamic-programming-patterns)
- [8.10 Backtracking Pattern](#810-backtracking-pattern)
- [8.11 Interval Patterns](#811-interval-patterns)
- [8.12 Interview Problem Complexity Cheatsheet](#812-interview-problem-complexity-cheatsheet)
- [8.13 MCQ Questions](#813-mcq-questions)
- [8.14 Additional Practice Problems by Pattern](#814-additional-practice-problems-by-pattern)
  - [Practice: Sliding Window](#practice-sliding-window)
  - [Practice: Binary Search](#practice-binary-search)
  - [Practice: Graphs](#practice-graphs)
  - [Practice: Trees](#practice-trees)
  - [Practice: Dynamic Programming](#practice-dynamic-programming)
- [Chapter Navigation](#chapter-navigation)

---

## 8.1 Pattern Recognition Map

```mermaid
flowchart TD
    Input["Input Characteristics & Constraints"] --> Eval{"Analyze Problem Invariants"}
    
    Eval -->|"Sorted / Monotonic Array"| BS["Binary Search / Two Pointers<br/>(O(log n) or O(n))"]
    Eval -->|"Contiguous Subarray / Substring"| SW["Sliding Window / Prefix Sum<br/>(O(n) linear scan)"]
    Eval -->|"Top K / Extremes / Running Median"| Heap["PriorityQueue / Min-Max Heap<br/>(O(n log k))"]
    Eval -->|"Exhaustive Search / All Permutations"| BT["Backtracking / DFS<br/>(Exponential / Branch & Bound)"]
    Eval -->|"Optimal Substructure & Overlapping Subproblems"| DP["Dynamic Programming<br/>(Memoization / Tabulation)"]
    Eval -->|"Shortest Path / Network Reachability"| Graph["BFS / Dijkstra / Topological Sort<br/>(O(V + E))"]

    style Input fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style BS fill:#e8f5e9,stroke:#2e7d32;
    style SW fill:#e0f2f1,stroke:#00695c;
    style Heap fill:#fff8e1,stroke:#ffa000;
    style DP fill:#f3e5f5,stroke:#7b1fa2;
    style Graph fill:#fbe9e7,stroke:#d84315;
```

```text
Input shape → Pattern to consider:

Array sorted / nearly sorted      → Binary Search, Two Pointers
Array unsorted, find pair/triplet → Two Pointers (sort first), Hashing
Subarray / substring problem      → Sliding Window, Prefix Sum
Top K elements                    → Heap (min-heap of size K)
All combinations / permutations   → Backtracking
Binary Tree                       → DFS (recursion), BFS (queue), LCA
Graph (explicit edges)            → BFS (shortest path), DFS (connected components)
Graph (implicit state space)      → BFS for min steps, DFS for all paths
Overlapping subproblems           → Dynamic Programming (memo or tabulation)
Interval problems                 → Sort by start, sweep line, min-heap for ends
Linked List                       → Two Pointers (fast/slow), reverse in-place
String matching                   → Sliding Window, Hashing (Rabin-Karp), KMP
Range queries on array            → Segment Tree, BIT (Fenwick Tree)
Streaming / data sketch           → Single pass, rolling hash, reservoir sampling
```

---

## 8.2 Array Patterns

### Two Pointers

**Intuition**: Use two pointers moving toward each other (or same direction) to reduce O(n²) to O(n).

```java
// Problem: 3Sum — find all triplets summing to 0
// O(n²) time, O(1) extra space
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);  // Sort enables two-pointer; also collapses duplicates
    List<List<Integer>> result = new ArrayList<>();
    
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue;  // Skip duplicate i
        
        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.add(List.of(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left+1]) left++;   // Skip dup
                while (left < right && nums[right] == nums[right-1]) right--; // Skip dup
                left++; right--;
            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    return result;
}
// Time: O(n²)  Space: O(1) extra (output excluded)
// Pattern: SORT first, then fix one index, two-pointer the rest
```

### Sliding Window

**Intuition**: Maintain a window over an array/string, expand/shrink based on constraint.

```java
// Problem: Longest substring without repeating characters
// O(n) time, O(min(m,n)) space where m = alphabet size
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int maxLen = 0, left = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        
        if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
            left = lastSeen.get(c) + 1;  // Shrink window past the duplicate
        }
        lastSeen.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}

// Problem: Minimum window substring containing all chars of t
// O(|s| + |t|) time
public String minWindow(String s, String t) {
    Map<Character, Integer> need = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);
    
    int have = 0, required = need.size();
    int left = 0, minLen = Integer.MAX_VALUE, minLeft = 0;
    Map<Character, Integer> window = new HashMap<>();
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        window.merge(c, 1, Integer::sum);
        
        if (need.containsKey(c) && window.get(c).equals(need.get(c))) {
            have++;  // This character's requirement is now satisfied
        }
        
        while (have == required) {  // Window is valid — try to shrink
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minLeft = left;
            }
            char rem = s.charAt(left);
            window.merge(rem, -1, Integer::sum);
            if (need.containsKey(rem) && window.get(rem) < need.get(rem)) {
                have--;
            }
            left++;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(minLeft, minLeft + minLen);
}
```

### Prefix Sum

```java
// Problem: Subarray sum equals k — count number of subarrays
// O(n) time, O(n) space
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1);  // Empty prefix: sum = 0, count = 1
    
    int sum = 0, count = 0;
    for (int num : nums) {
        sum += num;
        // If (sum - k) was seen before, there exists a subarray ending here with sum = k
        count += prefixCount.getOrDefault(sum - k, 0);
        prefixCount.merge(sum, 1, Integer::sum);
    }
    return count;
}
// Insight: sum[i..j] = prefix[j] - prefix[i-1] = k → prefix[i-1] = prefix[j] - k
// Count how many times we've seen (current prefix sum - k) before
```

---

## 8.3 Binary Search Patterns

> [!TIP]
> **Preventing Arithmetic Overflow in Binary Search**  
> Never calculate mid as `int mid = (low + high) / 2;` — for large arrays (`low + high > Integer.MAX_VALUE`), this overflows into negative numbers. Always write:  
> `int mid = low + (high - low) / 2;` or `int mid = (low + high) >>> 1;`

**Key insight**: Binary search applies not just on sorted arrays, but on any **monotonic predicate**.

```java
// Template for binary search on condition (not just value):
// Find MINIMUM x such that condition(x) is true
int left = minPossible, right = maxPossible;
while (left < right) {
    int mid = left + (right - left) / 2;  // Avoid overflow
    if (condition(mid)) {
        right = mid;         // mid might be answer, search left half
    } else {
        left = mid + 1;      // mid is NOT answer, discard
    }
}
return left;  // left == right is the answer

// Problem: Search in rotated sorted array
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        
        if (nums[left] <= nums[mid]) {  // Left half is sorted
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;  // Target in sorted left half
            } else {
                left = mid + 1;   // Target in right half
            }
        } else {  // Right half is sorted
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;   // Target in sorted right half
            } else {
                right = mid - 1;  // Target in left half
            }
        }
    }
    return -1;
}

// Problem: Find minimum in rotated sorted array
public int findMin(int[] nums) {
    int left = 0, right = nums.length - 1;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right]) {
            left = mid + 1;   // Min is in the right unsorted portion
        } else {
            right = mid;      // nums[mid] could be the minimum
        }
    }
    return nums[left];
}

// Problem: Koko eating bananas — minimum speed to eat all within h hours
public int minEatingSpeed(int[] piles, int h) {
    int left = 1, right = Arrays.stream(piles).max().getAsInt();
    while (left < right) {
        int mid = left + (right - left) / 2;
        // Can Koko eat all piles at speed mid in h hours?
        long hours = 0;
        for (int p : piles) hours += (p + mid - 1) / mid;  // ceil(p/mid)
        if (hours <= h) right = mid;  // speed mid works, try lower
        else left = mid + 1;          // too slow, need higher speed
    }
    return left;
}
```

---

## 8.4 Linked List Patterns

```java
// Node definition:
class ListNode {
    int val;
    ListNode next;
    ListNode(int x) { val = x; }
}

// Pattern 1: Fast/slow pointer — detect cycle
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}

// Find cycle entry point (Floyd's algorithm):
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            // Math: distance from head to cycle entry = distance from meeting point to cycle entry
            slow = head;
            while (slow != fast) { slow = slow.next; fast = fast.next; }
            return slow;
        }
    }
    return null;
}

// Pattern 2: Reverse linked list (iterative and recursive)
public ListNode reverse(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

// Reverse between positions left and right (1-indexed):
public ListNode reverseBetween(ListNode head, int left, int right) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode pre = dummy;
    
    for (int i = 1; i < left; i++) pre = pre.next;  // Move to node before left
    
    ListNode curr = pre.next;
    for (int i = 0; i < right - left; i++) {
        ListNode next = curr.next;
        curr.next = next.next;
        next.next = pre.next;
        pre.next = next;
    }
    return dummy.next;
}

// Pattern 3: Merge K sorted lists (min-heap)
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> heap = new PriorityQueue<>(Comparator.comparingInt(n -> n.val));
    
    for (ListNode node : lists) {
        if (node != null) heap.offer(node);
    }
    
    ListNode dummy = new ListNode(0), curr = dummy;
    while (!heap.isEmpty()) {
        ListNode min = heap.poll();
        curr.next = min;
        curr = curr.next;
        if (min.next != null) heap.offer(min.next);
    }
    return dummy.next;
}
// Time: O(N log K) where N = total nodes, K = number of lists
```

---

## 8.5 Stack and Queue Patterns

```mermaid
flowchart LR
    Incoming["Next Element: nums[i]"] --> Comp{"Is nums[i] > nums[stack.peek()]?"}
    Comp -->|"Yes"| Pop["Pop stack top!<br/>nums[i] is the Next Greater Element for popped index"]
    Pop --> Comp
    Comp -->|"No"| Push["Push current index i onto Stack<br/>Maintains strictly decreasing order"]

    style Incoming fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style Pop fill:#ffebee,stroke:#c62828,stroke-width:2px;
    style Push fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```


```java
// Pattern: Monotonic stack for "next greater element"
// Time: O(n) amortized — each element pushed/popped once
public int[] nextGreaterElement(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>();  // Stack of indices
    
    for (int i = 0; i < n * 2; i++) {  // Circular: traverse twice
        int idx = i % n;
        while (!stack.isEmpty() && nums[stack.peek()] < nums[idx]) {
            result[stack.pop()] = nums[idx];
        }
        if (i < n) stack.push(idx);
    }
    return result;
}

// Problem: Largest rectangle in histogram
// Monotonic stack: O(n) time
public int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();
    int maxArea = 0;
    int n = heights.length;
    
    for (int i = 0; i <= n; i++) {
        int h = i == n ? 0 : heights[i];
        
        while (!stack.isEmpty() && heights[stack.peek()] > h) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }
        stack.push(i);
    }
    return maxArea;
}

// Problem: Valid parentheses
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if (c == ')' && top != '(') return false;
            if (c == ']' && top != '[') return false;
            if (c == '}' && top != '{') return false;
        }
    }
    return stack.isEmpty();
}
```

---

## 8.6 Tree Patterns

```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int x) { val = x; }
}

// Pattern 1: DFS with return value
// Problem: Diameter of binary tree
private int maxDiameter = 0;

public int diameterOfBinaryTree(TreeNode root) {
    dfs(root);
    return maxDiameter;
}

private int dfs(TreeNode node) {
    if (node == null) return 0;
    int left = dfs(node.left);
    int right = dfs(node.right);
    maxDiameter = Math.max(maxDiameter, left + right);  // Path through this node
    return Math.max(left, right) + 1;  // Return height to parent
}

// Pattern 2: Lowest Common Ancestor
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    
    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);
    
    // If both sides returned non-null → this node is LCA
    if (left != null && right != null) return root;
    return left != null ? left : right;  // Return the side that found targets
}

// Pattern 3: Level-order traversal (BFS)
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int size = queue.size();  // Snapshot size = nodes at current level
        List<Integer> level = new ArrayList<>();
        
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}

// Binary Search Tree: validate
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) && validate(node.right, node.val, max);
}
```

---

## 8.7 Graph Patterns

```java
// Graph representation: adjacency list
Map<Integer, List<Integer>> graph = new HashMap<>();

// Pattern 1: BFS for shortest path (unweighted)
public int shortestPath(int start, int end, Map<Integer, List<Integer>> adj) {
    if (start == end) return 0;
    Queue<Integer> queue = new LinkedList<>();
    Set<Integer> visited = new HashSet<>();
    
    queue.offer(start);
    visited.add(start);
    int steps = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        steps++;
        for (int i = 0; i < size; i++) {
            int node = queue.poll();
            for (int neighbor : adj.getOrDefault(node, List.of())) {
                if (neighbor == end) return steps;
                if (!visited.contains(neighbor)) {
                    visited.add(neighbor);
                    queue.offer(neighbor);
                }
            }
        }
    }
    return -1;  // Not reachable
}

// Pattern 2: DFS for connected components
public int countComponents(int n, int[][] edges) {
    Map<Integer, List<Integer>> adj = new HashMap<>();
    for (int[] edge : edges) {
        adj.computeIfAbsent(edge[0], k -> new ArrayList<>()).add(edge[1]);
        adj.computeIfAbsent(edge[1], k -> new ArrayList<>()).add(edge[0]);
    }
    
    boolean[] visited = new boolean[n];
    int components = 0;
    
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            dfs(i, adj, visited);
            components++;
        }
    }
    return components;
}

private void dfs(int node, Map<Integer, List<Integer>> adj, boolean[] visited) {
    visited[node] = true;
    for (int neighbor : adj.getOrDefault(node, List.of())) {
        if (!visited[neighbor]) dfs(neighbor, adj, visited);
    }
}

// Pattern 3: Topological sort (cycle detection for DAG)
public int[] topologicalSort(int n, int[][] prerequisites) {
    int[] inDegree = new int[n];
    Map<Integer, List<Integer>> adj = new HashMap<>();
    
    for (int[] p : prerequisites) {
        adj.computeIfAbsent(p[1], k -> new ArrayList<>()).add(p[0]);
        inDegree[p[0]]++;
    }
    
    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < n; i++) {
        if (inDegree[i] == 0) queue.offer(i);  // Start with no dependencies
    }
    
    int[] order = new int[n];
    int idx = 0;
    
    while (!queue.isEmpty()) {
        int course = queue.poll();
        order[idx++] = course;
        
        for (int next : adj.getOrDefault(course, List.of())) {
            if (--inDegree[next] == 0) queue.offer(next);
        }
    }
    
    return idx == n ? order : new int[]{};  // Empty if cycle detected
}

// Pattern 4: Union-Find (Disjoint Set)
class UnionFind {
    int[] parent, rank;
    
    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // Path compression
        return parent[x];
    }
    
    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;  // Already connected → would form cycle
        if (rank[px] < rank[py]) { int t = px; px = py; py = t; }
        parent[py] = px;
        if (rank[px] == rank[py]) rank[px]++;
        return true;
    }
}
// Use for: number of islands, redundant connection, MST (Kruskal's)
```

---

## 8.8 Heap Patterns

```java
// Pattern: Top K elements
// Time: O(n log k)  Space: O(k)
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    
    // Min-heap of size k: keeps the k LARGEST frequencies
    PriorityQueue<Integer> heap = new PriorityQueue<>(Comparator.comparingInt(freq::get));
    
    for (int num : freq.keySet()) {
        heap.offer(num);
        if (heap.size() > k) heap.poll();  // Remove element with LOWEST frequency
    }
    
    return heap.stream().mapToInt(Integer::intValue).toArray();
}
// Key: min-heap of size k efficiently tracks top-k in streaming/large data

// Pattern: K closest points to origin
public int[][] kClosest(int[][] points, int k) {
    // Max-heap: keep k closest (remove the FARTHEST when heap exceeds k)
    PriorityQueue<int[]> heap = new PriorityQueue<>(
        (a, b) -> (b[0]*b[0] + b[1]*b[1]) - (a[0]*a[0] + a[1]*a[1])  // Max-heap by distance
    );
    
    for (int[] p : points) {
        heap.offer(p);
        if (heap.size() > k) heap.poll();
    }
    return heap.toArray(new int[0][]);
}

// Pattern: Kth largest element (quickselect O(n) average)
public int findKthLargest(int[] nums, int k) {
    return quickSelect(nums, 0, nums.length - 1, nums.length - k);
}

private int quickSelect(int[] nums, int left, int right, int target) {
    if (left == right) return nums[left];
    int pivot = partition(nums, left, right);
    if (pivot == target) return nums[pivot];
    else if (pivot < target) return quickSelect(nums, pivot + 1, right, target);
    else return quickSelect(nums, left, pivot - 1, target);
}

private int partition(int[] nums, int left, int right) {
    int pivot = nums[right];
    int i = left;
    for (int j = left; j < right; j++) {
        if (nums[j] <= pivot) { int t = nums[i]; nums[i] = nums[j]; nums[j] = t; i++; }
    }
    int t = nums[i]; nums[i] = nums[right]; nums[right] = t;
    return i;
}
```

---

## 8.9 Dynamic Programming Patterns

> [!IMPORTANT]
> **Space Optimization from O(N) to O(1)**  
> If state `dp[i]` only depends on a constant number of preceding states (`dp[i-1]` and `dp[i-2]` as in Fibonacci, House Robber, or Climbing Stairs), eliminate the full array and maintain 2 rolling variables. This drops memory footprint from O(N) heap allocations to zero allocations on registers.

```java
// Pattern 1: 0/1 Knapsack
// State: dp[i][w] = max value using first i items with weight capacity w
public int knapsack(int[] weights, int[] values, int capacity) {
    int n = weights.length;
    int[][] dp = new int[n + 1][capacity + 1];
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= capacity; w++) {
            dp[i][w] = dp[i-1][w];  // Don't take item i
            if (weights[i-1] <= w) {
                dp[i][w] = Math.max(dp[i][w], dp[i-1][w - weights[i-1]] + values[i-1]);
            }
        }
    }
    return dp[n][capacity];
}
// Space optimized to O(W): traverse w backwards in 1D array

// Pattern 2: Longest Common Subsequence
public int lcs(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;  // Extend LCS
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }
    return dp[m][n];
}

// Pattern 3: Coin Change (unbounded knapsack)
// Minimum coins to make amount
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);  // "Infinity"
    dp[0] = 0;
    
    for (int a = 1; a <= amount; a++) {
        for (int coin : coins) {
            if (coin <= a) {
                dp[a] = Math.min(dp[a], dp[a - coin] + 1);
            }
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}

// Pattern 4: Palindromic Substrings
// Count all palindromic substrings — expand from center
public int countSubstrings(String s) {
    int count = 0;
    for (int center = 0; center < 2 * s.length() - 1; center++) {
        int left = center / 2;
        int right = left + center % 2;
        
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            count++;
            left--;
            right++;
        }
    }
    return count;
}
// Iterate 2n-1 centers (n single chars + n-1 between chars)

// Pattern 5: Word Break (DP)
public boolean wordBreak(String s, List<String> wordDict) {
    Set<String> words = new HashSet<>(wordDict);
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;
    
    for (int i = 1; i <= s.length(); i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && words.contains(s.substring(j, i))) {
                dp[i] = true;
                break;
            }
        }
    }
    return dp[s.length()];
}
```

---

## 8.10 Backtracking Pattern

```java
// Template: explore all choices, backtrack when constraint violated
void backtrack(State state, List<Solution> results) {
    if (isComplete(state)) {
        results.add(state.snapshot());
        return;
    }
    for (Choice choice : getChoices(state)) {
        if (isValid(state, choice)) {
            applyChoice(state, choice);
            backtrack(state, results);
            undoChoice(state, choice);   // BACKTRACK
        }
    }
}

// Problem: All subsets of a set
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
    result.add(new ArrayList<>(current));  // Add current subset (including empty)
    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);
        backtrack(nums, i + 1, current, result);
        current.remove(current.size() - 1);  // Backtrack
    }
}

// Problem: N-Queens
public List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    int[] queens = new int[n];  // queens[row] = column of queen in that row
    Arrays.fill(queens, -1);
    backtrackQueens(0, n, queens, result, new HashSet<>(), new HashSet<>(), new HashSet<>());
    return result;
}

void backtrackQueens(int row, int n, int[] queens, List<List<String>> result,
                     Set<Integer> cols, Set<Integer> diag1, Set<Integer> diag2) {
    if (row == n) {
        result.add(buildBoard(queens, n));
        return;
    }
    for (int col = 0; col < n; col++) {
        int d1 = row - col, d2 = row + col;
        if (!cols.contains(col) && !diag1.contains(d1) && !diag2.contains(d2)) {
            queens[row] = col;
            cols.add(col); diag1.add(d1); diag2.add(d2);
            backtrackQueens(row + 1, n, queens, result, cols, diag1, diag2);
            cols.remove(col); diag1.remove(d1); diag2.remove(d2);
        }
    }
}
```

---

## 8.11 Interval Patterns

```java
// Problem: Merge overlapping intervals
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[0]));  // Sort by start
    List<int[]> merged = new ArrayList<>();
    
    for (int[] interval : intervals) {
        if (merged.isEmpty() || merged.getLast()[1] < interval[0]) {
            merged.add(interval);  // No overlap
        } else {
            merged.getLast()[1] = Math.max(merged.getLast()[1], interval[1]);  // Extend
        }
    }
    return merged.toArray(new int[0][]);
}

// Problem: Meeting rooms II (minimum rooms needed)
// Count max overlapping intervals at any point
public int minMeetingRooms(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[0]));
    PriorityQueue<Integer> ends = new PriorityQueue<>();  // Min-heap of end times
    
    for (int[] interval : intervals) {
        if (!ends.isEmpty() && ends.peek() <= interval[0]) {
            ends.poll();  // This room is free — reuse it
        }
        ends.offer(interval[1]);  // Assign room for this meeting
    }
    return ends.size();  // Rooms in use = peak overlap
}

// Problem: Insert interval
public int[][] insert(int[][] intervals, int[] newInterval) {
    List<int[]> result = new ArrayList<>();
    int i = 0, n = intervals.length;
    
    // Add all intervals ending before newInterval starts
    while (i < n && intervals[i][1] < newInterval[0]) result.add(intervals[i++]);
    
    // Merge overlapping intervals
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.add(newInterval);
    
    // Add remaining intervals
    while (i < n) result.add(intervals[i++]);
    
    return result.toArray(new int[0][]);
}
```

---

## 8.12 Interview Problem Complexity Cheatsheet

| Problem | Approach | Time | Space |
|---|---|---|---|
| Two Sum | HashMap | O(n) | O(n) |
| 3Sum | Sort + Two Pointers | O(n²) | O(1) |
| Binary Search | Binary Search | O(log n) | O(1) |
| Longest Subarray | Sliding Window / Prefix Sum | O(n) | O(n) |
| Subarray Sum = K | Prefix + HashMap | O(n) | O(n) |
| Top K Elements | Min-Heap size K | O(n log k) | O(k) |
| Kth Largest | QuickSelect | O(n) avg | O(1) |
| Next Greater | Monotonic Stack | O(n) | O(n) |
| Tree Diameter | DFS | O(n) | O(h) |
| Level Order | BFS + Queue | O(n) | O(w) |
| LCA | DFS | O(n) | O(h) |
| Shortest Path | BFS | O(V+E) | O(V) |
| Topological Sort | BFS (Kahn's) | O(V+E) | O(V) |
| Number of Islands | BFS/DFS/Union-Find | O(m×n) | O(m×n) |
| Merge Intervals | Sort + Sweep | O(n log n) | O(n) |
| Meeting Rooms II | Sort + Min-Heap | O(n log n) | O(n) |
| Coin Change | DP (1D) | O(amount×coins) | O(amount) |
| LCS | DP (2D) | O(m×n) | O(m×n) |
| Word Break | DP | O(n²) | O(n) |
| Subsets | Backtracking | O(2ⁿ) | O(n) |
| Permutations | Backtracking | O(n!) | O(n) |

---

## 8.13 MCQ Questions

**Q1.** For finding the Kth largest element in an unsorted array, which algorithm achieves O(n) average time complexity?

a) Merge sort and index  
b) Heap sort extract K times  
c) QuickSelect (partition-based selection)  
d) TreeSet insertion  

**Answer: c) QuickSelect** — Partition-based selection makes one call to partition per level, halving the search space each time on average: O(n) + O(n/2) + O(n/4) + ... = O(2n) = O(n) average. Worst case O(n²) but rare in practice with random pivot.

---

**Q2.** What is the time complexity of BFS to find the shortest path in an unweighted graph?

a) O(V²)  
b) O(V + E)  
c) O(V log V)  
d) O(E log E)  

**Answer: b) O(V + E)** — BFS visits each vertex once (O(V)) and processes each edge once from each endpoint (O(E) total). It's linear in the size of the graph.

---

**Q3.** Given a problem "find all unique combinations of numbers that sum to a target", what algorithm pattern applies?

a) Dynamic programming  
b) Binary search  
c) Greedy  
d) Backtracking  

**Answer: d) Backtracking** — Combinatorial search problems (all combinations, subsets, permutations) use backtracking: include an element, recurse, then exclude it. DP counts/optimizes; backtracking enumerates.

---

**Q4.** A monotonic stack is best used for which type of problem?

a) Finding the median in O(log n)  
b) Finding the next greater or previous smaller element for each element  
c) Detecting cycles in a directed graph  
d) Topological ordering of tasks  

**Answer: b)** — Monotonic stacks maintain elements in increasing or decreasing order. When you push an element and need to pop those that violate the monotonic property, you've found the "next greater/smaller" element for the popped items. O(n) overall.

---

**Q5.** Union-Find (Disjoint Set) is most efficiently used for which problem?

a) Shortest path in weighted graph  
b) Topological sort of dependencies  
c) Detecting cycles and counting connected components  
d) Finding the minimum spanning tree using Dijkstra  

**Answer: c)** — Union-Find efficiently answers "are these two nodes in the same component?" and "how many components exist?" in near-constant time per operation with path compression + union by rank.

---

**Q6.** When should you use BFS over DFS to find a path?

a) When the graph has cycles  
b) When you need the shortest path (fewest edges) in an unweighted graph  
c) When the graph is a tree  
d) When memory is limited  

**Answer: b)** — BFS explores level-by-level and guarantees the first path found is the shortest in terms of edge count. DFS finds A path but not necessarily the shortest. For minimum steps/hops problems, always use BFS.

---

**Q7.** What is the space complexity of DFS on a binary tree with height h?

a) O(n)  
b) O(h)  
c) O(log n) always  
d) O(1)  

**Answer: b) O(h)** — DFS uses the call stack, and the maximum stack depth is the tree height h. For a balanced tree, h = O(log n). For a skewed tree (degenerates to linked list), h = O(n). So the answer is O(h) where h varies with tree shape.

---

**Q8.** For overlapping subproblems, what is the difference between memoization and tabulation?

a) Memoization is bottom-up; tabulation is top-down  
b) Memoization (top-down) caches recursive calls; tabulation (bottom-up) fills table iteratively  
c) They produce different answers for the same problem  
d) Tabulation requires more space  

**Answer: b)** — Memoization = top-down DP (recursive + cache). You naturally express the recurrence and cache results. Tabulation = bottom-up DP (iterative, fill from base cases). Tabulation often avoids recursion overhead and stack overflow risk.

---

**Q9.** What is the time complexity of the sliding window approach for finding the maximum sum subarray of size k?

a) O(n²)  
b) O(n log n)  
c) O(n)  
d) O(k²)  

**Answer: c) O(n)** — Maintain a running sum: add the new element, subtract the element leaving the window. Each element is added and removed exactly once → O(n) total.

---

**Q10.** Given `n` items with weights and values and capacity `W`, the 0/1 knapsack DP has which time/space complexity?

a) O(n × W) time, O(W) space (optimized)  
b) O(n²) time, O(n) space  
c) O(n × W) time, O(n × W) space always  
d) O(2ⁿ × W) time, O(W) space  

**Answer: a)** — Full DP is O(n × W) time and O(n × W) space. Using a 1D array (traverse capacity in reverse) optimizes space to O(W) while maintaining O(n × W) time.

---

## 8.14 Additional Practice Problems by Pattern

### Practice: Sliding Window
1. Maximum sliding window (deque O(n))
2. Longest subarray with at most K distinct characters
3. Fruit into baskets
4. Permutation in string
5. Smallest subarray with sum ≥ S

### Practice: Binary Search
1. Split array largest sum
2. Median of two sorted arrays (O(log min(m,n)))
3. Find peak element
4. Search 2D matrix
5. Capacity to ship packages within D days

### Practice: Graphs
1. Number of islands (classic)
2. Word ladder (BFS on implicit graph)
3. Clone graph
4. Pacific Atlantic water flow
5. Number of provinces

### Practice: Trees
1. Serialize and deserialize binary tree
2. Binary tree maximum path sum
3. Construct tree from preorder + inorder
4. Right side view
5. Flatten binary tree to linked list

### Practice: Dynamic Programming
1. Longest increasing subsequence (O(n log n) with patience sort)
2. Edit distance (Levenshtein)
3. Regular expression matching
4. Burst balloons (interval DP)
5. Stone game

---

## Chapter Navigation

| [← Part 7: JVM Performance & Profiling](Part7_Chapter7_JVM_Performance.md) | [Master Index (README)](README.md) | [Part 9: Architecture & Interview Mastery →](Part9_Chapter9_Architecture_Interview.md) |
|:---:|:---:|:---:|
| 🔬 **GC Internals, JIT & Profiling** | 📚 **Curriculum Portal** | 🎯 **100 Staff-Level Interview Q&As** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
