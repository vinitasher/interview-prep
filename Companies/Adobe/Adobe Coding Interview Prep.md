# Adobe Coding Interview Prep

### Contents

- [The short version](#the-short-version)
- [What the coding rounds look like](#what-the-coding-rounds-look-like)
- [How to read the evidence](#how-to-read-the-evidence)
- [How often each topic comes up](#how-often-each-topic-comes-up)
- [Priority index](#priority-index)
- [Problems by topic](#problems-by-topic)
- [Java patterns](#java-patterns)
- [7-day practice plan](#7-day-practice-plan)
- [Sources](#sources)

Candidate reports, LeetCode practice links, short solution approaches and a 7-day plan. Research checked November 6, 2026.

Use this guide to prepare for Adobe software engineering coding rounds (MTS-2, Computer Scientist, Senior and above). Problems are grouped by topic and ranked by how often they show up. Each one says what candidates reported, which LeetCode problem to practise, and how to solve it.

------------------------------------------------------------------------

## The short version

- **Adobe still asks classic LeetCode problems.** Unlike Coinbase or Intuit, most Adobe rounds are standard data structures and algorithms, usually two problems per 45–60 minute round, starting brute force and moving to optimal \[S2, S3, S5\].
- **The most repeated problems** are LRU Cache, Merge Intervals, Reverse Nodes in k-Group, the two longest-substring window problems, and House Robber or knapsack DP \[S2\].
- **The OA is hard.** 2025 reports describe three problems in 90 minutes on graphs, trees, stacks and DP on arrays, rated medium to hard \[S6, S7\].
- **Coded low-level design is common from MTS-2 up.** In-memory file system, autocomplete with top-K, configuration service, LFU cache and a rate limiter all appear in 2025–2026 loops \[S2, S3, S5\].
- **Manager and director rounds also code.** Reports show DSA problems even in the hiring-manager and director rounds (2D matrix search, Reverse k-Group) \[S4\].
- **Language fundamentals are tested.** C++ roles get virtual destructors, the diamond problem and smart pointers; Java roles get concurrency, shallow vs deep copy and JDBC \[S3\].
- **US senior loops lean more on design.** 2025–2026 US reports describe API design, system design, debugging an application, and one hands-on Python or Go coding hour \[S6, S8\].

## What the coding rounds look like

| Stage                              | Format reported                            | What candidates were asked                                                                                           | Sources    |
|------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------|------------|
| Online assessment                  | HackerRank-style, 90 minutes, 2–3 problems | Graphs, trees, stacks and DP on arrays; medium to hard. One 2025 report called all three hard.                       | S6, S7     |
| Recruiter or hiring-manager screen | 30–45 minutes                              | Background, team fit; some US recruiters ask light system design                                                     | S6, S8     |
| DSA rounds (1–2)                   | 45–60 minutes, two problems each           | LRU, intervals, sliding window, linked lists, DP, heaps, union-find, trees                                           | S2, S3, S5 |
| Low-level design (coded)           | 60 minutes                                 | In-memory file system, Linux commands in Java, autocomplete with top-K, configuration service, C++ garbage collector | S3, S5     |
| Fundamentals                       | Mixed into DSA rounds                      | C++: virtual destructors, diamond problem, smart pointers. Java: concurrency, copies, JDBC. Also SQL and B+ trees.   | S3         |
| System design                      | 60 minutes (not coding)                    | BookMyShow schema, master-slave consistency, CMS dashboard with real-time updates, warehouse system                  | S2, S3, S4 |
| Manager and director rounds        | 45–60 minutes                              | Project discussion plus 1–2 DSA problems (2D matrix search, unique paths with obstacles, Reverse k-Group)            | S4         |

## How to read the evidence

| Label                    | Meaning                                                                                                          |
|--------------------------|------------------------------------------------------------------------------------------------------------------|
| **Named report**         | A first-person candidate write-up names or clearly describes the problem.                                        |
| **Variant report**       | The candidate describes a related or modified problem. The LeetCode link is the closest practice match.          |
| **Tag and topic report** | On Adobe's LeetCode tag, and candidates name the topic without the exact question.                               |
| **Tag only**             | On Adobe's LeetCode company tag (from a mirror of LeetCode's frequency data), with no first-person report found. |

Priority 1 = reported by several candidates, or reported and high on the LeetCode tag. Priority 2 = reported once, or high on the tag with recent activity. Priority 3 = weaker or older evidence. None of these sources is an official Adobe question bank. Most reports come from India-based MTS and Computer Scientist loops, which publish far more write-ups than US loops. “Premium” marks LeetCode problems that need a subscription; a free alternative is given where one exists.

## How often each topic comes up

Count of problems in this guide per topic, and how many are Priority 1. Design-as-code and sliding window carry the most repeated problems.

| Topic                                                                     | Problems in this guide | Priority 1 |
|---------------------------------------------------------------------------|------------------------|------------|
| [Design and low-level design (coded)](#design-and-low-level-design-coded) | 4                      | 2          |
| [Strings and sliding window](#strings-and-sliding-window)                 | 3                      | 2          |
| [Dynamic programming](#dynamic-programming)                               | 4                      | 1          |
| [Linked lists](#linked-lists)                                             | 2                      | 1          |
| [Intervals and sorting](#intervals-and-sorting)                           | 1                      | 1          |
| [Graphs, union-find and trees](#graphs-union-find-and-trees)              | 5                      | 0          |
| [Arrays, two pointers and matrices](#arrays-two-pointers-and-matrices)    | 5                      | 0          |
| [Heaps and streams](#heaps-and-streams)                                   | 4                      | 0          |
| [Stacks and parsing](#stacks-and-parsing)                                 | 2                      | 0          |
| [Frontend track (JavaScript)](#frontend-track-javascript)                 | 1                      | 0          |

## Priority index

[TABLE]

## Problems by topic

### Design and low-level design (coded)

Adobe asks LRU/LFU cache and file-system style problems as coded low-level design. This is the most repeated area for MTS-2 and above.

#### A1. LRU Cache (and LFU as a follow-up) P1Named report

**Practice:** [146 LRU Cache](https://leetcode.com/problems/lru-cache/); [460 LFU Cache](https://leetcode.com/problems/lfu-cache/) (follow-up)

**What was reported:** The most consistent Adobe problem. Reported as asked more than once on interviewexperiences.in, in a July 2025 Release Engineer loop, and as LFU Cache in a 2026 MTS-2 loop. It is also near the top of Adobe's LeetCode tag. \[S1, S2, S3\]

**Approach:** Hash map from key to node, plus a doubly linked list ordered by recency with sentinel head and tail. `get` moves the node to the front; `put` inserts at the front and evicts `tail.prev` when full. O(1) per operation. For LFU, keep a map from frequency to a linked list and track the current minimum frequency.

**Follow-ups to expect:** Make it thread-safe (one lock, or segment the map); add TTL; explain why you didn't just extend `LinkedHashMap`.

#### A25. In-memory file system / Linux commands P1Named report

**Practice:** [588 Design In-Memory File System](https://leetcode.com/problems/design-in-memory-file-system/) (Premium); [1166 Design File System](https://leetcode.com/problems/design-file-system/) (Premium)

**What was reported:** Two Nov 2025 MTS-2 loops: an in-memory file system design, and implementing `mkdir`, `ls` and `delete` in Java. A 2026 MTS-2 loop asked an external sorting design problem. \[S3, S5\]

**Approach:** A tree of `Node{name, isFile, content, TreeMap children}`. Split the path on `/` and walk it, creating nodes for `mkdir -p`. `ls` on a file returns its name; on a directory, returns sorted children (TreeMap). Keep the class small and finish one command fully before starting the next; the candidate who reported it ran out of time.

**Follow-ups to expect:** `rm -r`, `mv`, permissions, size of a directory, and the Composite pattern.

#### A26. Autocomplete with top-K suggestions P2Named report

**Practice:** [642 Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system/) (Premium); [208 Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/)

**What was reported:** Nov 2025 MTS-2 low-level design round, ranked by search frequency. A separate MTS-II round asked to implement a trie node and insert. \[S2, S5\]

**Approach:** Trie with a frequency count on terminal nodes. For each prefix, either DFS the subtree and keep a size-k heap, or cache the top k at every node and update it on insert (faster reads, more memory). Ties break by lexical order.

#### A27. Flatten Nested List Iterator P2Tag only

**Practice:** [341 Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/)

**What was reported:** On the Adobe tag and asked in the last three months. \[S1\]

**Approach:** Stack of iterators. `hasNext()` peeks: while the top iterator has a next element that is a list, push that list's iterator; pop exhausted iterators. Lazy, O(depth) memory.

### Linked lists

Short problems, often asked in manager or director rounds as a quick check.

#### A3. Reverse Nodes in k-Group P1Named report

**Practice:** [25 Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/); [206 Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) (warm-up)

**What was reported:** Reported more than once, including the director round of a 2025 MTS-2 frontend loop, where the follow-up was “now do it iteratively in O(1) extra space.” \[S2, S4\]

**Approach:** Dummy head. For each group: walk k nodes to find the k-th (stop if fewer than k remain), reverse the group in place pointing the first node at the next group, then reconnect. O(n) time, O(1) space. Full Java below.

**Follow-ups to expect:** Recursive vs iterative; leave the last partial group reversed too.

#### A8. Intersection of Two Linked Lists P2Named report

**Practice:** [160 Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/)

**What was reported:** Reported more than once (CS1). \[S2\]

**Approach:** Two pointers; when one reaches the end, restart it at the other list's head. They meet at the intersection or both reach null after at most m + n steps. O(1) space.

### Strings and sliding window

Classic window problems; expect to explain why the window shrinks.

#### A4. Longest Substring Without Repeating Characters P1Named report

**Practice:** [3 Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

**What was reported:** Reported more than once (MTS-1 write-ups) and in the top frequency tier of the Adobe LeetCode tag. \[S1, S2, S9\]

**Approach:** Sliding window with a map from character to last index. When you see a repeat inside the window, move the left edge to `last[c] + 1`. O(n).

#### A5. Longest Substring with At Most K Distinct Characters P1Named report

**Practice:** [340 Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) (Premium); [904 Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) (free version with k = 2)

**What was reported:** Reported more than once in Adobe CS1 write-ups. \[S2\]

**Approach:** Sliding window with a count map. Expand right; while the map has more than k keys, shrink from the left and drop keys whose count hits zero. Track the best width. O(n).

#### A23. Reverse words in a sentence (and in a file) P2Named report

**Practice:** [151 Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)

**What was reported:** Aug 2025 CS1; a 2026 MTS-2 loop asked to reverse each sentence in a file word by word. \[S2, S3\]

**Approach:** Trim and split on whitespace, reverse, join. In-place version: reverse the whole char array, then reverse each word, then compact the spaces. For a file, stream it line by line or sentence by sentence; don't load it all.

### Intervals and sorting

Sorting plus a single pass.

#### A2. Merge Intervals P1Named report

**Practice:** [56 Merge Intervals](https://leetcode.com/problems/merge-intervals/)

**What was reported:** Reported more than once (CS1 write-ups, and an MTS-2 loop as “merge overlapping intervals”). On the Adobe LeetCode tag. \[S1, S2\]

**Approach:** Sort by start. Walk the list and either extend the last merged interval (`end = max(end, cur.end)`) or start a new one. O(n log n).

**Follow-ups to expect:** Insert a new interval into a sorted list (57); minimum meeting rooms (253); intervals arriving as a stream.

### Dynamic programming

The OA and CS1 loops use 1D and 2D DP; knapsack variants come up.

#### A6. House Robber and knapsack variants P1Named report

**Practice:** [198 House Robber](https://leetcode.com/problems/house-robber/); [494 Target Sum](https://leetcode.com/problems/target-sum/) (subset-sum counting)

**What was reported:** House Robber was reported more than once. A Nov 2025 MTS-2 round had a 0/1 knapsack variant, and another MTS-II loop asked to count subsets with sum K. \[S2, S3, S5\]

**Approach:** House Robber: `dp[i] = max(dp[i-1], dp[i-2] + a[i])`, kept in two variables. Knapsack and subset-sum: 1D DP over capacity, iterating capacity downward so each item is used once.

**Follow-ups to expect:** Circular street (213); return the chosen houses, not just the total.

#### A7. Best Time to Buy and Sell Stock III P2Named report

**Practice:** [123 Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/); [121 Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (warm-up)

**What was reported:** Reported more than once (Computer Scientist 1, Bangalore). \[S2\]

**Approach:** Four running states: `buy1, sell1, buy2, sell2`. For each price, `buy1 = max(buy1, -p)`, `sell1 = max(sell1, buy1 + p)`, `buy2 = max(buy2, sell1 - p)`, `sell2 = max(sell2, buy2 + p)`. O(n), O(1). Generalise to k transactions (188).

#### A21. Grid paths with obstacles (one removal allowed) P3Variant report

**Practice:** [63 Unique Paths II](https://leetcode.com/problems/unique-paths-ii/); [1293 Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) (related)

**What was reported:** 2025 MTS-2 manager round: count unique paths from top-left to bottom-right when at most one obstacle may be removed. \[S4\]

**Approach:** Add a state bit: `dp[r][c][used]`. Entering an obstacle is allowed only from `used = 0` and moves to `used = 1`. Answer = `dp[m-1][n-1][0] + dp[m-1][n-1][1]`.

#### A22. Palindrome Partitioning II P3Named report

**Practice:** [132 Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/); [5 Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) (on the Adobe tag)

**What was reported:** 2025 MTS-2 director round bonus, discussed verbally. \[S1, S4\]

**Approach:** Expand around each centre; whenever `s[l..r]` is a palindrome, `cuts[r+1] = min(cuts[r+1], cuts[l] + 1)`. O(n²) time, O(n) space.

### Heaps and streams

Top-k, running median and time-window counting.

#### A9. Find Median from Data Stream P2Named report

**Practice:** [295 Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

**What was reported:** July 2025 Release Engineer loop. \[S3\]

**Approach:** Max-heap for the lower half, min-heap for the upper half. Push to the lower heap, move its top to the upper heap, then rebalance so the lower heap has the same size or one more. Median is the top (odd) or the mean of both tops (even). O(log n) add, O(1) median.

**Follow-ups to expect:** Sliding-window median (480); values in a small fixed range (counting array).

#### A10. Minimize array sum after K ceil-halving operations P2Named report

**Practice:** [1962 Remove Stones to Minimize the Total](https://leetcode.com/problems/remove-stones-to-minimize-the-total/) (same idea)

**What was reported:** Nov 2025 MTS-2 round 1: repeatedly take an element, replace it with `ceil(x / 2)`, K times; minimise the final sum. \[S3, S5\]

**Approach:** Greedy with a max-heap: always halve the current largest. Track the running sum instead of re-summing. O((n + k) log n). Java below.

#### A11. K Closest Points to Origin P2Named report

**Practice:** [973 K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)

**What was reported:** Sept 2025 MTS2 (C++) loop. \[S3\]

**Approach:** Max-heap of size k on squared distance (no square roots); pop when it grows past k. O(n log k). Quickselect gives average O(n).

#### A24. Sliding-window rate limiter / active users in a time window P2Named report

**Practice:** [933 Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/); [359 Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter/) (Premium)

**What was reported:** Nov 2025 CS1: active users in a sliding time window. A 2026 MTS-2 loop asked for a sliding-window rate limiter. \[S2, S3\]

**Approach:** Per user, a deque of timestamps; on each event pop anything older than `now − window`. Active-user count = number of users whose deque is non-empty (keep a count as you go). For high volume, use fixed buckets (for example, 60 one-second buckets) instead of raw timestamps.

**Follow-ups to expect:** Thread safety, memory bounds, and distributed counting (Redis).

### Graphs, union-find and trees

Union-find, DFS/BFS, topological sort and tree recursion. 2025 OA reports name graphs and trees as standard.

#### A12. Most Stones Removed with Same Row or Column (union-find) P2Named report

**Practice:** [947 Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)

**What was reported:** Nov 2025 CS1 (4 YOE). A separate Nov 2025 MTS-2 (C++) round 1 was “one medium disjoint-set problem with follow-ups.” \[S3\]

**Approach:** Union each stone's row with its column (store columns as `~col` so they don't collide with rows). Answer = stones − connected components. Near O(n). Java below.

#### A13. Minimum time for a message to reach all employees P2Named report

**Practice:** [1376 Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees/)

**What was reported:** Nov 2025 MTS-2 tree round, asked twice: once where a manager informs all reports in parallel, once where they call them one at a time. \[S3\]

**Approach:** Parallel: DFS from the head; time(node) = informTime(node) + max over children. Sequential: a manager calls children one by one, so sort children by their own subtree time in descending order and take `max(i + 1 + childTime[i])` (one unit per call). Both O(n log n) or better.

#### A14. Course schedule and job scheduling with dependencies P2Named report

**Practice:** [207 Course Schedule](https://leetcode.com/problems/course-schedule/); [210 Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)

**What was reported:** July 2025 Release Engineer: job scheduling with dependencies, and with two schedulers. Course Schedule is on the Adobe tag. \[S1, S3, S9\]

**Approach:** Kahn's algorithm: in-degree counts, a queue of zero in-degree nodes, pop and decrement. A cycle exists if you output fewer than n nodes. With limited workers, simulate time steps and take at most w ready jobs per step (related: 1494, 2050).

#### A15. Number of Islands and grid DFS P2Tag and topic report

**Practice:** [200 Number of Islands](https://leetcode.com/problems/number-of-islands/); [79 Word Search](https://leetcode.com/problems/word-search/)

**What was reported:** Both on the Adobe tag. The 2025 OA reports say graphs and trees are a standard OA topic. \[S1, S6, S7, S9\]

**Approach:** DFS or BFS from every unvisited land cell and mark visited in place. Word Search: backtracking DFS, mark the cell, recurse into four neighbours, unmark.

#### A16. Binary tree basics (level order, max path sum) P2Tag and topic report

**Practice:** [102 Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/); [124 Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

**What was reported:** Both on the Adobe tag (124 asked in the last six months). One Nov 2025 MTS-2 DSA round was all tree problems; another asked to flip (mirror) a BST. \[S1, S2, S3\]

**Approach:** Level order: BFS with a queue, process `size` nodes per level. Max path sum: post-order DFS returning the best single-branch gain `max(0, left, right) + val` while updating a global best with `left + right + val`.

### Stacks and parsing

Calculator and bracket problems.

#### A17. Basic Calculator I and II P2Named report

**Practice:** [227 Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/); [224 Basic Calculator](https://leetcode.com/problems/basic-calculator/)

**What was reported:** Sept 2026 MTS (C++) loop asked Basic Calculator. Basic Calculator II is on the Adobe tag and was asked in the last six months. \[S1, S2\]

**Approach:** II (no parentheses): keep the last operator; on `+`/`-` push ±num, on `*`/`/` pop and combine; the answer is the stack sum. I (parentheses, + and −): running result and sign, push both on `(`, pop on `)`. A recursive-descent parser handles both (see the Intuit guide).

#### A18. Valid Parentheses and Asteroid Collision P3Named report

**Practice:** [20 Valid Parentheses](https://leetcode.com/problems/valid-parentheses/); [735 Asteroid Collision](https://leetcode.com/problems/asteroid-collision/)

**What was reported:** Asteroid Collision in a CS1 Bangalore hiring drive. Valid Parentheses is in the top tier of the Adobe tag. \[S1, S2, S9\]

**Approach:** Stack. For asteroids, push right-movers; when a left-mover arrives, pop smaller right-movers, drop both if equal, and push the left-mover only if the stack top is not a right-mover.

### Arrays, two pointers and matrices

High-frequency LeetCode tag problems.

#### A19. Trapping Rain Water and Container With Most Water P2Variant report

**Practice:** [42 Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/); [11 Container With Most Water](https://leetcode.com/problems/container-with-most-water/)

**What was reported:** Aug 2025 CS1: a max-water-trapped variation. Both problems are on the Adobe tag. \[S1, S3, S9\]

**Approach:** Two pointers from both ends. Trapping: move the side with the lower max; water at that index = side max − height. Container: area = min height × width; move the shorter side. Both O(n), O(1).

#### A20. Search a 2D sorted matrix P2Named report

**Practice:** [240 Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/)

**What was reported:** 2025 MTS-2 manager round. The follow-up was to replace the found element and restore sorted order with minimal moves. \[S4\]

**Approach:** Start at the top-right corner: move left if the value is too big, down if too small. O(m + n). For the follow-up, sift the new value left/up or right/down like a Young tableau.

#### A28. Classic tag problems: Two Sum, 3Sum, Group Anagrams P2Tag only

**Practice:** [1 Two Sum](https://leetcode.com/problems/two-sum/); [15 3Sum](https://leetcode.com/problems/3sum/); [49 Group Anagrams](https://leetcode.com/problems/group-anagrams/)

**What was reported:** All three are in the top tier of the Adobe LeetCode tag and were asked in the last six months. \[S1, S9\]

**Approach:** Two Sum: one-pass hash map of value to index. 3Sum: sort, fix i, two pointers on the rest, skip duplicates. Group Anagrams: key each word by its sorted letters or a 26-count signature.

#### A29. Gas Station and Game of Life P2Tag only

**Practice:** [134 Gas Station](https://leetcode.com/problems/gas-station/); [289 Game of Life](https://leetcode.com/problems/game-of-life/)

**What was reported:** Both on the Adobe tag and asked in the last three months. \[S1\]

**Approach:** Gas Station: if total gas ≥ total cost a solution exists; reset the start to `i + 1` whenever the running tank goes negative. Game of Life in place: encode the next state in a second bit (for example, 2 = alive to dead, 3 = dead to alive), then decode.

#### A30. Median of Two Sorted Arrays P3Tag only

**Practice:** [4 Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/)

**What was reported:** Top tier of the Adobe tag but not in any first-person report found. Know the idea; don't over-invest. \[S1, S9\]

**Approach:** Binary search the partition in the shorter array so both left halves together hold half the elements and `maxLeft ≤ minRight` on both sides. O(log min(m, n)).

### Frontend track (JavaScript)

Only for frontend roles.

#### A31. Frontend: debounce, flatten an object, compose async functions P2Named report

**Practice:** [2627 Debounce](https://leetcode.com/problems/debounce/); [2625 Flatten Deeply Nested Array](https://leetcode.com/problems/flatten-deeply-nested-array/); [2629 Function Composition](https://leetcode.com/problems/function-composition/)

**What was reported:** 2025 MTS-2 frontend round 1: implement debounce, flatten a nested object into dot-notation keys, and `composeAsync` with chaining. Round 2 built a nested comment section in React. \[S4\]

**Approach:** Debounce: keep a timer in a closure; clear and reset it on every call. Flatten: recursive walk building `prefix + '.' + key`. composeAsync: `(...fns) => x => fns.reduce((p, f) => p.then(f), Promise.resolve(x))`.

## Java patterns

Java versions of the problems most worth having in muscle memory. Say the complexity out loud after each one.

    // A1. LRU Cache: hash map + doubly linked list, O(1) get and put
    class LRUCache {
        private static final class Node {
            int key, val; Node prev, next;
            Node(int k, int v) { key = k; val = v; }
        }
        private final int capacity;
        private final Map<Integer, Node> map = new HashMap<>();
        private final Node head = new Node(0, 0), tail = new Node(0, 0); // sentinels

        LRUCache(int capacity) { this.capacity = capacity; head.next = tail; tail.prev = head; }

        public int get(int key) {
            Node n = map.get(key);
            if (n == null) return -1;
            unlink(n); addFront(n);
            return n.val;
        }

        public void put(int key, int value) {
            Node n = map.get(key);
            if (n != null) { n.val = value; unlink(n); addFront(n); return; }
            if (map.size() == capacity) { Node lru = tail.prev; unlink(lru); map.remove(lru.key); }
            n = new Node(key, value);
            map.put(key, n); addFront(n);
        }

        private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
        private void addFront(Node n) { n.next = head.next; n.prev = head; head.next.prev = n; head.next = n; }
    }

    // A3. Reverse Nodes in k-Group: iterative, O(1) extra space
    ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(0, head), groupPrev = dummy;
        while (true) {
            ListNode kth = groupPrev;
            for (int i = 0; i < k && kth != null; i++) kth = kth.next;
            if (kth == null) return dummy.next;          // fewer than k left: done

            ListNode groupNext = kth.next;
            ListNode prev = groupNext, cur = groupPrev.next;
            while (cur != groupNext) {                    // reverse this group
                ListNode nxt = cur.next; cur.next = prev; prev = cur; cur = nxt;
            }
            ListNode oldFirst = groupPrev.next;           // becomes the group's tail
            groupPrev.next = kth;
            groupPrev = oldFirst;
        }
    }

    // A10. Minimise the array sum after k ceil-halving operations
    long minSumAfterK(int[] nums, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>(Comparator.reverseOrder());
        long sum = 0;
        for (int x : nums) { pq.add(x); sum += x; }
        while (k-- > 0 && !pq.isEmpty()) {
            int top = pq.poll();
            int half = (top + 1) / 2;                     // ceil(top / 2)
            sum -= top - half;
            pq.add(half);
        }
        return sum;
    }

    // A12. Most Stones Removed: union rows with columns, answer = stones - components
    class StoneRemover {
        private final Map<Integer, Integer> parent = new HashMap<>();
        private int components = 0;

        public int removeStones(int[][] stones) {
            for (int[] s : stones) union(s[0], ~s[1]);   // ~col keeps column ids apart from row ids
            return stones.length - components;
        }
        private int find(int x) {
            if (!parent.containsKey(x)) { parent.put(x, x); components++; }
            int p = parent.get(x);
            if (p != x) { p = find(p); parent.put(x, p); }  // path compression
            return p;
        }
        private void union(int a, int b) {
            int ra = find(a), rb = find(b);
            if (ra != rb) { parent.put(ra, rb); components--; }
        }
    }

## 7-day practice plan

| Day | Focus                        | Problems                                                                                                                      |
|-----|------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| 1   | Caches and design-as-code    | A1 LRU (write it twice, from scratch), then LFU; A27 nested iterator                                                          |
| 2   | Sliding window and strings   | A4, A5, A23, A24                                                                                                              |
| 3   | Linked lists and intervals   | A3 (iterative and recursive), A8, A2 plus 57 Insert Interval                                                                  |
| 4   | Dynamic programming          | A6, A7, A21, A22; one knapsack variant from scratch                                                                           |
| 5   | Graphs and union-find        | A12, A13 (both variants), A14, A15                                                                                            |
| 6   | Heaps, trees and calculators | A9, A10, A11, A16, A17                                                                                                        |
| 7   | Coded LLD and a timed mock   | A25 file system in 45 minutes, A26 autocomplete; then a 90-minute mock OA with three unseen tag problems (A28–A30, 761, 2055) |

## Sources

- **S1** LeetCode Adobe company tag, “most asked first” order and recency, via the fleetcode mirror. Checked Nov 6, 2026. <https://www.talentd.in/fleetcode/companies/adobe>
- **S2** interviewexperiences.in: Adobe questions asked more than once, across 61 write-ups (MTS, SDE 2, Staff, Frontend). <https://interviewexperiences.in/company/adobe/interview-questions>
- **S3** CodingKaro: Adobe interview experiences from LeetCode Discuss, Jul–Nov 2025 (MTS-2, CS1, Release Engineer). <https://www.codingkaro.in/jobs-internships/leetcode-interview-experience/Adobe>
- **S4** LeetCode Discuss: Adobe MTS-2 frontend interview experience, 2025 (five rounds, offer). <https://leetcode.com/discuss/post/6938276/adobe-mts-2-interview-experience-fe-by-a-5h33/>
- **S5** interviewexperiences.in: Adobe MTS-2 interview experience (heap, knapsack, LLD rounds). <https://interviewexperiences.in/experience/adobe/adobe-interview-experience-mts-2>
- **S6** Glassdoor: Adobe Software Engineer, Dallas, March 2025 (OA, HM, 3-hour panel). <https://static.glassdoor.de/Interview/Adobe-Software-Engineer-Interview-Questions-EI_IE1090.0,5_KO6,23_IP4.htm>
- **S7** Taro: Adobe Software Engineer, Gurgaon, August 2025 (three hard OA problems in 90 minutes). <https://www.jointaro.com/interviews/companies/adobe/experiences/software-engineer-gurgaon-haryana-august-25-2025-no-offer-positive-50cb7f3b>
- **S8** Glassdoor: Adobe Senior Software Engineer reviews, Jan–May 2026 (US; API and system design, debugging). <https://www.glassdoor.co.in/Interview/Adobe-Senior-Software-Engineer-Interview-Questions-EI_IE1090.0,5_KO6,30.htm>
- **S9** Hack-MNC: Adobe LeetCode frequency tiers (secondary; method not published). <https://hack-mnc.vercel.app/companies/adobe/leetcode-interview-questions>
