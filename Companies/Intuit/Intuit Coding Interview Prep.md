# Intuit Coding Interview Prep

### Contents

- [The short version](#the-short-version)
- [What the coding rounds look like](#what-the-coding-rounds-look-like)
- [How to read the evidence](#how-to-read-the-evidence)
- [How often each topic comes up](#how-often-each-topic-comes-up)
- [Priority index](#priority-index)
- [Problems by topic](#problems-by-topic)
- [Craft demo and AI round](#craft-demo-and-ai-round)
- [Java patterns](#java-patterns)
- [7-day practice plan](#7-day-practice-plan)
- [Sources](#sources)

Candidate reports, LeetCode practice links, short solution approaches, a craft-demo checklist and a 7-day plan. Research checked November 6, 2026.

Use this guide to prepare for Intuit software engineering interviews (SWE 2, Senior, Staff and above). Problems are grouped by topic and ranked by how often they show up. Intuit's most important coding round is not a LeetCode round: it is the craft demo, so that has its own section.

------------------------------------------------------------------------

## The short version

- **The craft demo decides most loops.** You build a small working application (often a REST API in Spring Boot) and then present it and extend it live for 90 minutes or more. A strong design with an unfinished end-to-end flow is a common reason for rejection \[S2, S3, S5, S10\].
- **The LeetCode rounds are mostly easy to medium.** The most reported problems are Valid Parentheses, Plus One with variations, Edit Distance, Two Sum, grid path counting, and linked-list reversal \[S1, S2, S3\].
- **Calculators lead the LeetCode tag.** Basic Calculator III is number two on Intuit's tag and was asked recently; practise a recursive-descent parser \[S1\].
- **There is now an AI round.** 2025 loops ask about GenAI tools, RAG, temperature and system prompts; ask you to write a prompt that always returns a JSON API body; add an LLM endpoint to a Flask or Spring app; and debug an ML model that dropped from 95% to 10% accuracy in production \[S2, S3\].
- **Write runnable code with tests.** One SDE 2 had to write a full Java program with `main`; craft graders look for validation on every API and high test coverage \[S3, S5\].
- **The OA varies.** Reports range from four HackerEarth medium problems in 90 minutes, to Glider, to a 2026 Uptime Crew assessment with one hard LeetCode problem, one SQL and one Bash question \[S2, S4, S7\].
- **Staff loops follow the same shape.** A Nov 2025 Staff report: 75-minute phone screen with one LeetCode medium, then coding (extend a Spring Boot app with new APIs), AI, system design, craft demo and behavioural rounds \[S2\].

## What the coding rounds look like

| Stage                              | Format reported                                                                  | What candidates were asked                                                                                                               | Sources             |
|------------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| Online assessment                  | 60–90 minutes on HackerEarth, Glider or an Uptime Crew HackerRank test           | 4 medium DSA problems; or 1 hard LeetCode problem plus SQL and Bash; sometimes Java and OOP multiple choice                              | S2, S4, S7, S8      |
| Technical phone interview (TPI)    | 45–90 minutes                                                                    | 1–2 easy or medium problems (Plus One variants, Validate IP, graph BFS) and some design discussion                                       | S2                  |
| Eliminator / problem-solving round | 60 minutes                                                                       | Grid path count, Edit Distance, Valid Parentheses, pair with target sum; plus scaling questions (load balancers, rate limiters, backoff) | S3                  |
| Craft demo                         | Take-home build (a few hours to a week), then a 90-minute or longer presentation | Build or extend a REST API with service layer, pagination, validation, logging, caching and tests; demo in Postman; then add an API live | S2, S3, S5, S6, S10 |
| AI round                           | 30–60 minutes                                                                    | GenAI tools you use; RAG, temperature, system prompts; a prompt that returns only JSON; an LLM API for a feature; ML debugging           | S2, S3              |
| System design                      | 60 minutes                                                                       | Extend and scale an existing service, AI recommendation API, role-based data visibility, key generation service                          | S2                  |
| Hiring manager and team rounds     | 30 minutes each                                                                  | Behavioural, “Why Intuit?”, past projects                                                                                                | S2, S3              |

## How to read the evidence

| Label                    | Meaning                                                                                                           |
|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Named report**         | A first-person candidate write-up names or clearly describes the problem.                                         |
| **Topic report**         | A write-up describes the problem type without the exact question.                                                 |
| **Tag and topic report** | On Intuit's LeetCode tag, and candidates describe the topic.                                                      |
| **Tag only**             | On Intuit's LeetCode company tag (from a mirror of LeetCode's frequency data), with no first-person report found. |

Priority 1 = reported by several candidates, or reported and high on the LeetCode tag. Priority 2 = reported once, or high on the tag with recent activity. Priority 3 = weaker or older evidence. None of these sources is an official Intuit question bank. Two of the 2025 SDE 2 reports (June and July) appear to describe the same loop and are counted once. “Premium” marks LeetCode problems that need a subscription; a free alternative is given where one exists.

## How often each topic comes up

Count of problems in this guide per topic, and how many are Priority 1. Stacks, digit arithmetic, DP and linked lists carry the most repeated problems; graphs have the most tagged problems.

| Topic                                                               | Problems in this guide | Priority 1 |
|---------------------------------------------------------------------|------------------------|------------|
| [Dynamic programming](#dynamic-programming)                         | 4                      | 2          |
| [Stacks and expression parsing](#stacks-and-expression-parsing)     | 2                      | 2          |
| [Hash maps and prefix sums](#hash-maps-and-prefix-sums)             | 3                      | 1          |
| [Digit arithmetic and validation](#digit-arithmetic-and-validation) | 2                      | 1          |
| [Linked lists](#linked-lists)                                       | 1                      | 1          |
| [Graphs, grids and trees](#graphs-grids-and-trees)                  | 5                      | 0          |
| [Strings and sliding window](#strings-and-sliding-window)           | 3                      | 0          |
| [Design-style coding](#design-style-coding)                         | 3                      | 0          |
| [Concurrency and async](#concurrency-and-async)                     | 2                      | 0          |

## Priority index

[TABLE]

## Problems by topic

### Stacks and expression parsing

The top two problems on Intuit's tag are bracket matching and calculators.

#### I1. Valid Parentheses (balanced brackets) P1Named report

**Practice:** [20 Valid Parentheses](https://leetcode.com/problems/valid-parentheses/); [32 Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/) (on the tag); [22 Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) (on the tag)

**What was reported:** The number one problem on Intuit's LeetCode tag (asked in the last three months). Asked in the June 2025 SDE 2 problem-solving round, where the lead engineer pushed back and the candidate proved it with a test case, and in a March 2025 SE2 technical screen. \[S1, S2, S3\]

**Approach:** Stack of expected closers: push the matching closer for each opener; on a closer, the stack must be non-empty and its top must match. Valid if the stack ends empty. O(n). Easy problems at Intuit are graded on clean code and tests, so write a few asserts.

**Follow-ups to expect:** Return the minimum insertions to balance (921); ignore characters inside quotes.

#### I2. Basic Calculator (with + − \* / and parentheses) P1Tag only

**Practice:** [772 Basic Calculator III](https://leetcode.com/problems/basic-calculator-iii/) (Premium); [227 Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) (free); [224 Basic Calculator](https://leetcode.com/problems/basic-calculator/) (free); [770 Basic Calculator IV](https://leetcode.com/problems/basic-calculator-iv/) (on the tag)

**What was reported:** Number two on Intuit's LeetCode tag, asked in the last three months. Basic Calculator IV is also tagged. It fits Intuit's tax and finance domain (evaluate a formula). \[S1\]

**Approach:** Recursive descent: `expr = term (± term)*`, `term = factor (*/ factor)*`, `factor = number | (expr) | −factor`. One index walks the string. O(n). Java below. Without parentheses, a single stack with a last-operator variable is enough.

**Follow-ups to expect:** Variables (a lookup map), decimals and rounding for money, division by zero, operator precedence tests.

### Digit arithmetic and validation

Digit-by-digit arithmetic and input validation, often with “variations” added live.

#### I3. Plus One, with variations P1Named report

**Practice:** [66 Plus One](https://leetcode.com/problems/plus-one/); [989 Add to Array-Form of Integer](https://leetcode.com/problems/add-to-array-form-of-integer/); [415 Add Strings](https://leetcode.com/problems/add-strings/); [2 Add Two Numbers](https://leetcode.com/problems/add-two-numbers/)

**What was reported:** Third on Intuit's LeetCode tag. An Oct 2025 SWE-2 loop (selected) asked “Plus One with variations” in the technical phone interview. \[S1, S2\]

**Approach:** Walk from the last digit: if it is below 9, increment and return; otherwise set it to 0 and carry. If every digit was 9, return a new array with a leading 1. Variations add an arbitrary number, a second digit array, or digits in a linked list; all use the same carry loop. Java below.

**Follow-ups to expect:** Subtract one; digits in a linked list (369, Premium); very large inputs as strings; negative numbers.

#### I4. Validate IP Address P2Named report

**Practice:** [468 Validate IP Address](https://leetcode.com/problems/validate-ip-address/)

**What was reported:** Oct 2025 SWE-2 loop (selected). Also on the Intuit tag. \[S1, S2\]

**Approach:** Split on `.` or `:` with limit −1 so empty parts survive. IPv4: exactly 4 parts, 1–3 digits, no leading zero unless the part is “0”, value ≤ 255. IPv6: exactly 8 parts of 1–4 hex digits. Write a test table of tricky inputs (“1.1.1.”, “01.1.1.1”, “2001:db8::1”).

### Dynamic programming

Edit Distance and grid-path DP each appear in more than one 2025 loop.

#### I5. Edit Distance (and edit-distance-style problems) P1Named report

**Practice:** [72 Edit Distance](https://leetcode.com/problems/edit-distance/)

**What was reported:** Two separate 2025 SDE 2 / SWE-2 reports: the June 2025 eliminator round (recursion first, then DP), and the Oct 2025 loop (“a problem similar to Edit Distance”). \[S2, S3\]

**Approach:** `dp[i][j]` = edits to turn the first i characters of a into the first j of b. Equal characters: `dp[i-1][j-1]`; otherwise 1 + min(replace, delete, insert). Roll it into two rows for O(n) space. Present recursion with memo first, then bottom-up, as the candidate did. Java below.

**Follow-ups to expect:** Only insert and delete (583); one edit apart (161, Premium); reconstruct the actual edits.

#### I6. Count paths in a 0/1 grid (right and down only) P1Named report

**Practice:** [63 Unique Paths II](https://leetcode.com/problems/unique-paths-ii/); [62 Unique Paths](https://leetcode.com/problems/unique-paths/)

**What was reported:** June 2025 SDE 2 eliminator round, written as a full Java program with `main`: count paths from top-left to bottom-right that only step on 1s. \[S3\]

**Approach:** 1D DP across columns: a 0 cell resets `dp[c]` to 0; otherwise `dp[c] += dp[c-1]`. Use `long` for large grids. O(mn) time, O(n) space. Java below.

**Follow-ups to expect:** All four directions (becomes DFS with visited); return one path; obstacles that can be removed once.

#### I7. Word Break and Coin Change P2Tag only

**Practice:** [139 Word Break](https://leetcode.com/problems/word-break/); [322 Coin Change](https://leetcode.com/problems/coin-change/)

**What was reported:** Both high on Intuit's tag and asked in the last three to six months. Coin Change is a natural fit for a payments company. \[S1\]

**Approach:** Word Break: `ok[i]` is true if some `ok[j]` is true and `s[j..i)` is in the dictionary set. Coin Change: `dp[a] = 1 + min(dp[a − coin])` over coins, initialised to infinity. Both O(n · k).

**Follow-ups to expect:** Count the ways (518 Coin Change II); return the actual split (140).

#### I8. Other tagged DP: Palindromic Substrings, Decode Ways, House Robber, LIS P3Tag only

**Practice:** [647 Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/); [91 Decode Ways](https://leetcode.com/problems/decode-ways/); [198 House Robber](https://leetcode.com/problems/house-robber/); [300 Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)

**What was reported:** All on Intuit's tag. An Intuit SDE II reviewer failed an “easy DP problem” in the DSA round after a strong craft round. \[S1, S8\]

**Approach:** Palindromic Substrings: expand around 2n − 1 centres. Decode Ways: `dp[i] = dp[i-1]` if the digit is 1–9, plus `dp[i-2]` if the last two digits make 10–26. LIS: patience sorting with binary search, O(n log n).

### Linked lists

Asked as a warm-up ladder: easy to hard in one round.

#### I9. Reverse a linked list, middle node, and Reverse Nodes in k-Group P1Named report

**Practice:** [206 Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/); [876 Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/); [25 Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/)

**What was reported:** Two separate reports: an Aug 2025 Software Engineer 2 loop (Bangalore) asked all three in one round, building up from easy to hard; an SE1 technical round asked Reverse Nodes in k-Group. \[S2, S4\]

**Approach:** Reverse: three pointers (prev, cur, next). Middle: slow and fast pointers. k-Group: find the k-th node, reverse that group in place, reconnect, repeat (full Java is in the Adobe guide, A3).

### Strings and sliding window

In-place string manipulation and frequency counting.

#### I10. Reverse words in a string, in place P2Named report

**Practice:** [151 Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)

**What was reported:** Aug 2025 Software Engineer 2 loop, with a time-complexity discussion. \[S2\]

**Approach:** Reverse the whole char array, then reverse each word, then squeeze out extra spaces with a write pointer. O(n) time, O(1) extra space.

#### I11. Minimum Deletions to Make Character Frequencies Unique P2Named report

**Practice:** [1647 Minimum Deletions to Make Character Frequencies Unique](https://leetcode.com/problems/minimum-deletions-to-make-character-frequencies-unique/)

**What was reported:** April 2025 SDE 2 craft coding round, dressed up as a musical-instrument problem. Also on the tag. \[S1, S2\]

**Approach:** Count the 26 frequencies and sort them in descending order. Walk down, keeping the largest allowed value: each frequency becomes `min(freq, allowed)`, deletions add the difference, and `allowed = max(0, newFreq − 1)`. O(n).

#### I12. Find a string or word in a file P3Named report

**Practice:** [28 Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/); [692 Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/) (related)

**What was reported:** SE1 technical round 1: count occurrences of a string in a file with case sensitivity, then optimise (Rabin-Karp, KMP). A 2024 SDE II screen asked an easy “find words in a file” problem. \[S4, S8\]

**Approach:** Stream the file with a buffered reader instead of loading it. Use KMP (prefix function) so overlapping matches and chunk boundaries are handled without backtracking. Mention the case-folding choice and the character encoding.

### Hash maps and prefix sums

Hash map and prefix-sum counting; brute force times out in the OA.

#### I13. Two Sum / pair with target sum P1Named report

**Practice:** [1 Two Sum](https://leetcode.com/problems/two-sum/)

**What was reported:** June 2025 SDE 2 problem-solving round: given key-value pairs, find a pair whose values sum to a target. The candidate gave three approaches (brute force, sort plus binary search, hash map). Also on the tag. \[S1, S3\]

**Approach:** Lead with the trade-offs, as the candidate did: O(n²) brute force; sort plus two pointers in O(n log n) with O(1) extra space; one-pass hash map in O(n) time and O(n) space. Code the hash map version.

**Follow-ups to expect:** Return all pairs without duplicates; the input does not fit in memory; three numbers (3Sum).

#### I14. Count subarrays that meet a condition (prefix sums) P2Topic report

**Practice:** [974 Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/); [560 Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/); [3719 Longest Balanced Subarray I](https://leetcode.com/problems/longest-balanced-subarray-i/) (on the tag, recent)

**What was reported:** A 2026 OA review says one question counted subarrays meeting a condition; brute force timed out and prefix sums with remainder counting passed. Longest Balanced Subarray I is on the tag and recent. \[S1, S9\]

**Approach:** Running prefix sum; a map counts how often each prefix (or prefix mod k) has been seen. For each index add `count[prefix − k]` (or `count[prefix mod k]`, normalised to be non-negative). O(n).

#### I15. Top K, Insert Delete GetRandom, Daily Temperatures P3Tag only

**Practice:** [347 Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/); [380 Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/); [739 Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)

**What was reported:** All on Intuit's LeetCode tag. \[S1\]

**Approach:** Top K: count, then bucket by frequency (O(n)) or a size-k heap. GetRandom: array plus a map from value to index; delete by swapping with the last element. Daily Temperatures: monotonic decreasing stack of indices.

### Graphs, grids and trees

Grid BFS/DFS, matrix DP, tree construction and dependency graphs.

#### I16. Grid BFS: Rotting Oranges, Max Area of Island, Safest Path P2Tag and topic report

**Practice:** [994 Rotting Oranges](https://leetcode.com/problems/rotting-oranges/); [695 Max Area of Island](https://leetcode.com/problems/max-area-of-island/); [2812 Find the Safest Path in a Grid](https://leetcode.com/problems/find-the-safest-path-in-a-grid/); [3619 Count Islands With Total Value Divisible by K](https://leetcode.com/problems/count-islands-with-total-value-divisible-by-k/)

**What was reported:** All on the tag (2812 in the last six months). A May 2025 Senior SWE phone screen was a graph BFS question; a 2026 OA review describes BFS framed as payment routing or account-transfer networks. \[S1, S2, S9\]

**Approach:** Rotting Oranges: multi-source BFS, one minute per level, then check for fresh oranges left. Islands: DFS or BFS with a visited mark, summing area or values. Safest Path: multi-source BFS from thieves to get distances, then binary search the answer or run a max-bottleneck Dijkstra.

#### I17. Longest Increasing Path in a Matrix P2Named report

**Practice:** [329 Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)

**What was reported:** Aug 2025 online assessment (four problems). \[S2\]

**Approach:** DFS from each cell with memo: `best[r][c] = 1 + max(best of strictly larger neighbours)`. No visited set is needed, because strictly increasing paths can't cycle. O(mn).

#### I18. Maximum Difference Score in a Grid P2Named report

**Practice:** [3148 Maximum Difference Score in a Grid](https://leetcode.com/problems/maximum-difference-score-in-a-grid/)

**What was reported:** July 2025 SE1 online assessment (selected), and on the tag. \[S1, S2\]

**Approach:** Moving right or down, the score telescopes to `end − start`. Track the minimum value reachable above or to the left of each cell (`min(prefixMin[r-1][c], prefixMin[r][c-1])`) and maximise `grid[r][c] − thatMin`. O(mn); at least one move is required.

#### I19. Construct Binary Tree from Preorder and Inorder P2Named report

**Practice:** [105 Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/); [236 Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) (on the tag)

**What was reported:** Aug 2025 interview round after the OA. \[S1, S2\]

**Approach:** The next preorder value is the root; look up its inorder index in a map; build the left subtree from the inorder range to its left, then the right. O(n).

#### I20. Dependency order and network problems P2Tag and topic report

**Practice:** [210 Course Schedule II](https://leetcode.com/problems/course-schedule-ii/); [787 Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/); [1319 Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/)

**What was reported:** All on the tag. A 2026 OA review mentions graph problems framed as dependency chains and transfer networks. \[S1, S9\]

**Approach:** Course Schedule II: Kahn's topological sort. Cheapest Flights: Bellman-Ford for k + 1 rounds (copy the distance array each round) or BFS by stops. Network Connected: union-find; need n − 1 cables, answer = components − 1.

### Design-style coding

Small stateful classes and finance-flavoured problems from the tag.

#### I22. LRU Cache P2Tag only

**Practice:** [146 LRU Cache](https://leetcode.com/problems/lru-cache/)

**What was reported:** On Intuit's tag. Caching also comes up in craft-demo follow-ups. \[S1\]

**Approach:** Hash map plus doubly linked list (full Java in the Adobe guide, A1).

#### I21. Logger Rate Limiter and My Calendar P3Tag only

**Practice:** [359 Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter/) (Premium); [933 Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) (free); [729 My Calendar I](https://leetcode.com/problems/my-calendar-i/)

**What was reported:** On Intuit's tag. Small stateful classes like these are good warm-ups for the craft round's “add a feature” pressure. \[S1\]

**Approach:** Logger: map from message to the next allowed timestamp. My Calendar: a `TreeMap` from start to end; check `floorEntry` and `ceilingEntry` for overlap. O(log n) per booking.

#### I23. Optimal Account Balancing (settle debts) P3Tag only

**Practice:** [465 Optimal Account Balancing](https://leetcode.com/problems/optimal-account-balancing/) (Premium)

**What was reported:** On the tag; a very on-brand problem for Intuit (splitting expenses). \[S1\]

**Approach:** Reduce to net balances and drop zeros. Backtrack: settle the first non-zero balance against each later balance of the opposite sign, recurse, undo. Skip duplicate balances to prune. Exponential, but n is small.

### Concurrency and async

Rare, but reported for backend and frontend screens.

#### I24. Producer-consumer (multithreaded) P3Named report

**Practice:** [1188 Design Bounded Blocking Queue](https://leetcode.com/problems/design-bounded-blocking-queue/) (Premium); [1115 Print FooBar Alternately](https://leetcode.com/problems/print-foobar-alternately/) (free)

**What was reported:** March 2025 SE2 technical screen. \[S2\]

**Approach:** Bounded queue with a `ReentrantLock` and two conditions, `notFull` and `notEmpty`; always wait in a `while` loop. Or just say `ArrayBlockingQueue` and explain what it does underneath.

#### I25. Run async functions in parallel and in sequence (frontend) P3Named report

**Practice:** [2721 Execute Asynchronous Functions in Parallel](https://leetcode.com/problems/execute-asynchronous-functions-in-parallel/)

**What was reported:** May 2025 Senior Frontend technical phone interview, with a class hierarchy and a to-do app. \[S2\]

**Approach:** Parallel: build your own `Promise.all` with a counter and an index-preserving results array; reject on the first error. Sequential: `for … of` with `await`, or a `reduce` over a promise chain. Follow-up: a concurrency limit of n.

## Craft demo and AI round

Every recent Intuit loop with details has a craft round, and it carries the most weight. These are the points candidates and Blind commenters say made the difference \[S2, S3, S5, S6, S10\].

### What to build

- **Scope it to what you can finish end to end.** The rejected candidate in S5 had a strong high-level design but no working flow. A thin, complete slice beats a broad, half-built one.
- **Use Java Spring Boot (or React for frontend) unless told otherwise.** That is what Intuit uses internally, and interviewers may ask you to extend an existing Spring Boot or Flask repo \[S2, S6\].
- **Layering:** controller, service and repository; DTOs separate from entities; an H2 or Postgres database.
- **Validation on every API** (`@Valid`, bounds on page size), one global error handler with a consistent error body, and correct status codes (201 with a Location header, 400, 404, 409).
- **Pagination** on list endpoints, logging with a request id, and a simple cache where reads dominate.
- **Tests:** unit tests for the service, slice tests for the controller (`@WebMvcTest`), and one integration test. Candidates recommend aiming for 90% or more coverage \[S5\].
- **A README and a Postman collection** so the demo runs without fumbling.

### In the room

- Open with one slide: who you are, the problem, your assumptions, and the design.
- Expect 15 minutes of design grilling before code: high load, very large result sets, caching and consistency \[S3\].
- Expect to add an API or change a response shape live. Keep the code easy to extend.
- If you mention a missing feature, you may be asked to build it on the spot, so only promise what you can add \[S6\].
- Save the last 10 minutes for the full demo. That is where gaps showed for the candidate in S10.

### Spring Boot skeleton worth having ready

    @RestController
    @RequestMapping("/api/v1/invoices")
    @Validated
    class InvoiceController {
        private final InvoiceService service;
        InvoiceController(InvoiceService service) { this.service = service; }

        @GetMapping
        Page<InvoiceDto> list(@RequestParam(defaultValue = "0") @Min(0) int page,
                              @RequestParam(defaultValue = "20") @Min(1) @Max(100) int size,
                              @RequestParam(required = false) InvoiceStatus status) {
            return service.list(status, PageRequest.of(page, size, Sort.by("createdAt").descending()));
        }

        @PostMapping
        ResponseEntity<InvoiceDto> create(@Valid @RequestBody CreateInvoiceRequest req) {
            InvoiceDto created = service.create(req);
            return ResponseEntity.created(URI.create("/api/v1/invoices/" + created.id())).body(created);
        }
    }

    @RestControllerAdvice
    class ApiErrors {
        @ExceptionHandler(MethodArgumentNotValidException.class)
        ResponseEntity<Map<String, Object>> invalid(MethodArgumentNotValidException e) {
            List<String> fields = e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + ": " + f.getDefaultMessage()).toList();
            return ResponseEntity.badRequest().body(Map.of("error", "VALIDATION_FAILED", "fields", fields));
        }

        @ExceptionHandler(NotFoundException.class)
        ResponseEntity<Map<String, Object>> notFound(NotFoundException e) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("error", "NOT_FOUND", "message", e.getMessage()));
        }
    }

### AI round: the JSON-only prompt

The June 2025 SDE 2 was asked to write a prompt that always returns only a JSON object shaped like an API response body, and to cover edge cases \[S3\]. A version you can adapt and say out loud:

> You are an API that returns JSON only. Reply with exactly one JSON object that matches this schema and nothing else: no prose, no Markdown, no code fences. Schema: {"status": "ok" \| "error", "data": object \| null, "error": {"code": string, "message": string} \| null}. If the input is empty, ambiguous or asks for something outside this task, return status "error" with code "INVALID_INPUT" and data null. Never invent fields. Use null for unknown values.

Then say what you would do in code, because prompts alone are not a guarantee: use the model's structured-output or JSON mode with the schema, set a low temperature, validate the response against the schema, and retry once with the validation error before failing closed. This is the kind of production answer your agent work at Expedia gives you a strong story for.

## Java patterns

Java versions of the problems most worth having in muscle memory. Intuit interviewers run your code against their own test cases, so practise writing a `main` with checks, as in I6.

    // I2. Calculator with + - * / and parentheses (recursive descent)
    class Calculator {
        private String s;
        private int i;

        public int calculate(String s) { this.s = s; this.i = 0; return parseExpr(); }

        private int parseExpr() {                       // expr := term (('+' | '-') term)*
            int value = parseTerm();
            while (true) {
                skipSpaces();
                if (i < s.length() && (s.charAt(i) == '+' || s.charAt(i) == '-')) {
                    char op = s.charAt(i++);
                    int rhs = parseTerm();
                    value = op == '+' ? value + rhs : value - rhs;
                } else return value;
            }
        }

        private int parseTerm() {                       // term := factor (('*' | '/') factor)*
            int value = parseFactor();
            while (true) {
                skipSpaces();
                if (i < s.length() && (s.charAt(i) == '*' || s.charAt(i) == '/')) {
                    char op = s.charAt(i++);
                    int rhs = parseFactor();
                    value = op == '*' ? value * rhs : value / rhs;
                } else return value;
            }
        }

        private int parseFactor() {                     // factor := number | '(' expr ')' | '-' factor
            skipSpaces();
            char c = s.charAt(i);
            if (c == '(') { i++; int v = parseExpr(); skipSpaces(); i++; return v; }
            if (c == '-') { i++; return -parseFactor(); }
            int v = 0;
            while (i < s.length() && Character.isDigit(s.charAt(i))) v = v * 10 + (s.charAt(i++) - '0');
            return v;
        }

        private void skipSpaces() { while (i < s.length() && s.charAt(i) == ' ') i++; }
    }

    // I3. Plus One, and the "add two digit arrays" variation
    int[] plusOne(int[] digits) {
        for (int i = digits.length - 1; i >= 0; i--) {
            if (digits[i] < 9) { digits[i]++; return digits; }
            digits[i] = 0;                              // 9 rolls over, carry continues
        }
        int[] result = new int[digits.length + 1];      // all nines: 999 -> 1000
        result[0] = 1;
        return result;
    }

    List<Integer> addDigitArrays(int[] a, int[] b) {
        LinkedList<Integer> out = new LinkedList<>();
        int i = a.length - 1, j = b.length - 1, carry = 0;
        while (i >= 0 || j >= 0 || carry > 0) {
            int sum = carry + (i >= 0 ? a[i--] : 0) + (j >= 0 ? b[j--] : 0);
            out.addFirst(sum % 10);
            carry = sum / 10;
        }
        return out;
    }

    // I5. Edit Distance, two rolling rows
    int minDistance(String a, String b) {
        int m = a.length(), n = b.length();
        int[] prev = new int[n + 1], cur = new int[n + 1];
        for (int j = 0; j <= n; j++) prev[j] = j;       // "" -> b[0..j): j inserts
        for (int i = 1; i <= m; i++) {
            cur[0] = i;                                 // a[0..i) -> "": i deletes
            for (int j = 1; j <= n; j++) {
                if (a.charAt(i - 1) == b.charAt(j - 1)) cur[j] = prev[j - 1];
                else cur[j] = 1 + Math.min(prev[j - 1],             // replace
                                  Math.min(prev[j], cur[j - 1]));   // delete, insert
            }
            int[] t = prev; prev = cur; cur = t;
        }
        return prev[n];
    }

    // I6. Count right/down paths through cells equal to 1, as a full program
    public class GridPaths {
        static long countPaths(int[][] g) {
            int m = g.length, n = g[0].length;
            long[] dp = new long[n];
            dp[0] = g[0][0] == 1 ? 1 : 0;
            for (int r = 0; r < m; r++)
                for (int c = 0; c < n; c++) {
                    if (g[r][c] == 0) dp[c] = 0;         // blocked cell
                    else if (c > 0) dp[c] += dp[c - 1];  // from above (dp[c]) + from left
                }
            return dp[n - 1];
        }

        public static void main(String[] args) {
            check(countPaths(new int[][]{{1, 1}, {1, 1}}), 2);
            check(countPaths(new int[][]{{1, 1, 1}, {1, 0, 1}, {1, 1, 1}}), 2);
            check(countPaths(new int[][]{{0, 1}, {1, 1}}), 0);
            check(countPaths(new int[][]{{1}}), 1);
            System.out.println("all tests passed");
        }
        static void check(long got, long want) {
            if (got != want) throw new AssertionError("got " + got + ", want " + want);
        }
    }

## 7-day practice plan

| Day | Focus                           | Problems                                                                                                                                                 |
|-----|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | Stacks and parsing              | I1, then I2: write the calculator parser twice, from scratch                                                                                             |
| 2   | Digit arithmetic and validation | I3 plus three variations, I4 with a test table, I13 with all three approaches                                                                            |
| 3   | Dynamic programming             | I5 (recursion, memo, then bottom-up), I6 as a full program with `main`, I7                                                                               |
| 4   | Linked lists and strings        | I9 ladder in one sitting, I10, I11, I12                                                                                                                  |
| 5   | Graphs, grids and trees         | I16, I17, I18, I19, I20                                                                                                                                  |
| 6   | Craft demo build                | Build a small Spring Boot API from the checklist (CRUD, pagination, validation, errors, tests) in four hours; rehearse a live “add an endpoint” change   |
| 7   | AI round and a timed mock       | Rehearse the JSON-only prompt answer and the 95% to 10% accuracy drop answer; then a 90-minute mock with four unseen tag problems (546, 664, 2467, 3148) |

## Sources

- **S1** LeetCode Intuit company tag, “most asked first” order and recency (64 problems), via the fleetcode mirror. Checked Nov 6, 2026. <https://www.talentd.in/fleetcode/companies/intuit>
- **S2** CodingKaro: Intuit interview experiences from LeetCode Discuss, Mar–Nov 2025 (SE1, SWE-2, SDE 2, Senior, Staff, Frontend). <https://www.codingkaro.in/jobs-internships/leetcode-interview-experience/Intuit>
- **S3** LeetCode Discuss: Intuit SDE 2 interview experience, June 2025 (eliminator, craft and problem-solving rounds; offer declined). <https://leetcode.com/discuss/interview-experience/6991433/>
- **S4** Roundz: Intuit Software Development Engineer SE1 interview experience (HackerEarth OA, two technical rounds). <https://roundz.substack.com/p/interview-experience-46-intuit-software-development-engineer-se1>
- **S5** LeetCode Discuss: Intuit craft round experience (take-home, HLD vs end-to-end, test coverage advice). <https://leetcode.com/discuss/interview-experience/1949930/intuit-craft-round-experience>
- **S6** Blind: Intuit craft interview discussion (scope, stack, follow-up features). <https://www.teamblind.com/post/intuit-craft-interview-ayf4nzdk>
- **S7** Glassdoor: Intuit SDE reviews, including January 2026 (Uptime Crew OA with LeetCode, SQL and Bash). <https://static.glassdoor.be/Interview/Intuit-Software-Development-Engineer-SDE-Interview-Questions-EI_IE2293.0,6_KO7,40.htm>
- **S8** Glassdoor: Intuit SDE II reviews (2023–2024; craft round, DSA, find words in a file). <https://www.glassdoor.ca/Interview/Intuit-Software-Development-Engineer-SDE-II-Interview-Questions-EI_IE2293.0,6_KO7,43.htm>
- **S9** DEV Community: Intuit OA high-frequency question review, 2026 (secondary; problem types only). <https://dev.to/net_programhelp_e160eef28/intuit-oa-high-frequency-questions-review-2026-4il7>
- **S10** Taro: Intuit Senior Software Engineer, Canada, April 2025 (half-day craft demo, standardised questions). <https://www.jointaro.com/interviews/companies/intuit/experiences/senior-software-engineer-canada-april-28-2025-no-offer-neutral-9fdc08df>
