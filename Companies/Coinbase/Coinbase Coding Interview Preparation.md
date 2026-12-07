# Coinbase Coding Interview Preparation

## Contents

- [Coinbase Coding Interview Preparation](#coinbase-coding-interview-preparation)
  - [The short version](#the-short-version)
  - [What the coding rounds look like](#what-the-coding-rounds-look-like)
  - [How to read the evidence](#how-to-read-the-evidence)
  - [Part 1: Coinbase-reported problems](#part-1-coinbase-reported-problems)
  - [Part 2: General practice problems (not reported as asked by Coinbase)](#part-2-general-practice-problems-not-reported-as-asked-by-coinbase)
  - [Java patterns](#java-patterns)
  - [10-day practice plan](#10-day-practice-plan)
  - [Sources](#sources)

Candidate reports, LeetCode practice links and a 10-day plan. Research checked October 24, 2026.

Use this guide to prepare for Coinbase software engineering coding rounds. Part 1 lists problems that candidates say Coinbase asked, with sources. Part 2 lists general practice problems that build the same skills; Coinbase is not reported to have asked those. Every LeetCode link was checked against LeetCode’s own problem data on October 24, 2026.

------------------------------------------------------------------------

## The short version

- **Coinbase grades production-quality code, not clever algorithms.** Its own engineering blog says it is “not looking for a minimal Leetcode-style optimal solution.” Readable names, small classes, error handling, tests and a calm debugging process are what pass \[S1\].
- **Every coding round is multi-part.** The CodeSignal assessment has four levels that build on each other, and the live rounds add a new requirement after each part. Code that is easy to extend beats code that is fast \[S2, S3, S4, S9\].
- **Three problem families come up again and again.** These are interleaving iterators (Tech Execution round), an in-memory key-value store with timestamps and TTL (CodeSignal), and a transaction search API with cursor pagination (Domain round) \[S2–S5, S9\].
- **Speed matters in CodeSignal.** Candidates advise solving levels 1–2 with brute force as fast as possible and saving time for levels 3–4 \[S3, S4\].
- **2026 reports add AI-assisted rounds.** One April 2026 candidate had an AI-assisted coding task in the assessment and an onsite round of bug-finding, PR review and production debugging while using AI tools \[S16\].
- **No standalone concurrency round was found.** Thread safety came up as a follow-up question in one 2026 round \[S15\]. API design shows up as the Domain round (filters plus pagination) \[S2–S4\].

------------------------------------------------------------------------

## What the coding rounds look like

Names and order vary by team, level and year. This table merges the reports; check the details with your recruiter.

| Stage                                | Format reported                                                                            | What candidates were asked                                                                                                                                                                   | Sources              |
|--------------------------------------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|
| Aptitude screen                      | 40–50 questions in 15–20 minutes (CCAT-style), plus a personality test in 2026             | Logic, maths, verbal and pattern questions. Not coding, but it is a gate.                                                                                                                    | S2, S3, S4, S10, S16 |
| CodeSignal assessment                | 90 minutes, 4 progressive levels; each level adds features and must pass all earlier tests | In-memory key-value store with prefix search and TTL; a two-key timestamped store; a file system. One candidate passed with level 3 partly failing.                                          | S2, S3, S4, S10, S11 |
| CodeSignal (older or other variants) | 4 independent medium DSA questions in 90 minutes; or 2 maths-heavy problems                | Data structures and algorithms; dynamic programming; intervals and prefix sums                                                                                                               | S9, S13              |
| Tech Execution (pair programming)    | 60 minutes, live, 3–4 parts                                                                | Interleaving iterator over n lists, then range, list, cycle or skip iterators, then an iterator over iterators                                                                               | S2–S5, S9, S12       |
| Domain round                         | 60 minutes, live coding plus discussion; depends on frontend or backend track              | Filter a list of transactions by field and operator, then add cursor-based pagination (limit, filters, next link)                                                                            | S2, S3, S4, S9       |
| Other live coding (2025–2026)        | 60 minutes each                                                                            | Fixed-order task scheduling with cooldown; moving average over a window; leaderboard with k-th highest score; block mining with transaction dependencies; prioritized job queue with retries | S13, S15, S16        |
| AI-assisted round (2026)             | Screen share while using AI tools                                                          | Find a bug, plan a feature, review a PR and debug a production issue in a database-cursor codebase                                                                                           | S16                  |
| System design                        | 60 minutes (not coding)                                                                    | Crypto price dashboard; trading system; crypto exchange; order placement through third-party matching providers                                                                              | S3, S4, S5, S7, S16  |

### How Coinbase grades code

From Coinbase’s own engineering blog \[S1\]. The post is from 2021, but recent candidates describe the same emphasis \[S4, S9, S15\].

| They look for                    | What to do in the room                                                                                                  |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Production-grade, idiomatic code | Small classes with single jobs, clear names, no dead variables, early input validation                                  |
| A method, not trial and error    | State the plan, write the simplest correct version, then extend. Use the debugger or targeted prints, not random edits. |
| Evidence it works                | Write a few tests or a `main` with asserts as you go, especially at each new level                                      |
| Good questions                   | Clarify inputs, edge cases and output format before coding                                                              |
| Taking feedback                  | Treat hints as requirements and adapt quickly                                                                           |
| Not finishing is OK              | Problems are designed to overrun the time. Code quality and process fail people more often than an unfinished solution. |

> **Key insight:** Coinbase’s blog shows two sample answers. It leans toward passing the one with a bug but good structure, docstrings and tests. It says it would probably reject the correct, optimal but terse one \[S1\].

**Money and concurrency follow-ups.** Store money as `long` minor units (cents, satoshis) or `BigDecimal`, never `double`. If asked to make a class thread-safe, start with `synchronized` methods or one `ReentrantLock` around all state that changes together. Explain why a single atomic variable is not enough when two fields must change together, then discuss finer-grained locking or `ConcurrentHashMap` if asked.

------------------------------------------------------------------------

## How to read the evidence

| Label                 | Meaning                                                                                                                                   |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Named report**      | A first-person candidate account names or links the problem.                                                                              |
| **Variant report**    | The candidate describes a related problem or a modified version. The LeetCode link is the closest practice match, not the exact question. |
| **Topic-only report** | The account names an algorithm family without enough detail to rebuild the question.                                                      |
| **Secondary**         | A prep site, aggregator or question page without a first-person account. Weaker evidence.                                                 |

None of these sources is an official Coinbase question bank. Most accounts are anonymous and self-reported. “Premium” marks LeetCode problems that need a LeetCode Premium subscription; a free alternative is given where one exists.

------------------------------------------------------------------------

## Part 1: Coinbase-reported problems

### Priority index

Priority 1 = reported by several candidates, or recent and repeated. Priority 2 = reported once or with less detail. Priority 3 = older or weakly supported.

| ID  | Problem                                       | Closest LeetCode                                                                                                | Difficulty             | Priority |
|-----|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------|------------------------|----------|
| R1  | Interleaving iterator and iterator family     | [281 Zigzag Iterator](https://leetcode.com/problems/zigzag-iterator/) (Premium)                                 | Medium                 | 1        |
| R2  | Key-value store with timestamps and TTL       | [981 Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/)                     | Medium                 | 1        |
| R3  | Transaction search API with cursor pagination | No direct match                                                                                                 | Medium                 | 1        |
| R4  | In-memory banking system                      | [2043 Simple Bank System](https://leetcode.com/problems/simple-bank-system/)                                    | Medium                 | 1        |
| R5  | File system                                   | [1166 Design File System](https://leetcode.com/problems/design-file-system/) (Premium)                          | Medium                 | 2        |
| R6  | Flatten a nested list iterator                | [341 Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/)                 | Medium                 | 2        |
| R7  | Currency conversion and best exchange rate    | [399 Evaluate Division](https://leetcode.com/problems/evaluate-division/)                                       | Medium                 | 2        |
| R8  | Fixed-order task scheduling with cooldown     | [2365 Task Scheduler II](https://leetcode.com/problems/task-scheduler-ii/)                                      | Medium                 | 2        |
| R9  | Moving average over the last k values         | [346 Moving Average from Data Stream](https://leetcode.com/problems/moving-average-from-data-stream/) (Premium) | Easy                   | 2        |
| R10 | Leaderboard with k-th highest score           | [703 Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)           | Easy (harder as asked) | 2        |
| R11 | Order book                                    | [1801 Number of Orders in the Backlog](https://leetcode.com/problems/number-of-orders-in-the-backlog/)          | Medium                 | 2        |
| R12 | Block mining with transaction dependencies    | [210 Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) (related)                           | Medium to Hard         | 2        |
| R13 | Prioritized job queue with retry limits       | [1834 Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu/) (related)                        | Medium                 | 3        |
| R14 | K-th element                                  | [215 Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)           | Medium                 | 3        |
| R15 | Connect Four game                             | [348 Design Tic-Tac-Toe](https://leetcode.com/problems/design-tic-tac-toe/) (Premium, related)                  | Medium                 | 3        |
| R16 | Longest common subarray                       | [718 Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)   | Medium                 | 3        |

### Iterators (Tech Execution round)

#### R1. Interleaving iterator and iterator family

**Variant report** • Priority 1 • LeetCode: [281 Zigzag Iterator](https://leetcode.com/problems/zigzag-iterator/) (Medium, Premium). Related free practice: [284 Peeking Iterator](https://leetcode.com/problems/peeking-iterator/) (Medium).

**Question:** Given a list of lists, return elements in round-robin order: `[[0,1,2],[],[3,4],[5]]` gives `0,3,5,1,4,2`. Later parts reported: - a range iterator with start, end and step, including a negative step \[S2, S3, S5\]; - a plain list iterator \[S2, S3\]; - a cycle iterator that repeats another iterator \[S5\]; - a skip iterator \[S12\]; - the interleaving iterator rebuilt to take a list of iterators of mixed types \[S2, S4, S5\].

**Key insight:** Define one `Iterator` interface first. Keep a queue of iterators that still have elements. `next()` takes the front iterator, reads one value and puts the iterator at the back only if it has more. Skip empty inputs when you build the queue. Because the interleaver is itself an iterator, the final part needs no new code. That composability is what the round is testing \[S4\].

**Complexity:** O(1) per `next()` and `hasNext()`, O(k) extra space for k iterators.

**Clarify:** Is the range end inclusive? Two reports show `0..10` step 2 giving `0,2,…,10` (inclusive) \[S2, S5\]. What should step 0 do? What happens when `next()` is called with nothing left? A cycle iterator needs a way to restart its source, such as a factory or a buffered copy.

**Sources:** S2 (Feb 2025, IC4, offer), S3 (Oct 2024, L5), S4 (May 2024, IC5, offer), S5 (Mar 2022, IC5), S9 (May 2024, backend), S12 (Aug 2025). A Java version is in the Java patterns section.

#### R6. Flatten a nested list iterator

**Named report** • Priority 2 • LeetCode: [341 Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/) (Medium)

**Question:** Flatten `[1,[2,[3,4]],5]` behind `hasNext()` and `next()`. Follow-ups asked about other data types and lazy evaluation. The account is a frontend IC4 CodeSignal assessment \[S14\].

**Key insight:** Keep a stack of iterators, not a pre-flattened list. `hasNext()` does the work: it peeks, pushes an iterator for any nested list, pops exhausted iterators and stops at the next integer. This is lazy by design, which answers the follow-up.

**Complexity:** O(1) amortized per call. O(d) extra space for nesting depth d, compared with O(n) for eager flattening.

**Sources:** S14 (Apr 2025)

### Stateful in-memory systems (CodeSignal assessment)

#### R2. Key-value store with timestamps and TTL

**Variant report** • Priority 1 • LeetCode: [981 Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (Medium)

**Question:** Four progressive levels. Version A \[S3\]: 1. set, get, update and delete. 2. Prefix search and contains search over keys. 3. An optional TTL on each write, with every operation run “as of” a timestamp. 4. Not reached by the candidate.

Version B \[S2\] uses two keys (key, sub-key) and asks for: - all values for a key; - the latest value for a key and sub-key; - the value at a given timestamp; - delete by key or by sub-key.

**Key insight:** Use `Map<String, Map<String, TreeMap<Long, Entry>>>`, where an entry holds a value and an optional expiry time. A read “at time t” is `floorEntry(t)` followed by an expiry check. Store expiry as `timestamp + ttl` and check it on read, so no cleanup thread is needed. If history must survive deletes, write a tombstone instead of removing data. Shape the classes for level 4 from the start, but do not optimize levels 1–2.

**Complexity:** O(log v) per timestamped write or read, where v is the number of versions of one field. A prefix scan over n keys is O(n·p) for prefix length p, plus sorting if output order matters. A `TreeMap` over keys makes it O(log n + matches).

**Clarify:** Are timestamps strictly increasing? If so, appending to an `ArrayList` plus binary search beats a `TreeMap`. Is the TTL end inclusive or exclusive? What output order do scans need?

**Sources:** S2 (Feb 2025), S3 (Oct 2024). Secondary: S19 lists “in-memory database with TTL and backups” (Nov 2025).

#### R4. In-memory banking system

**Secondary** • Priority 1 • LeetCode: [2043 Simple Bank System](https://leetcode.com/problems/simple-bank-system/) (Medium). For historical balances: [1146 Snapshot Array](https://leetcode.com/problems/snapshot-array/) (Medium).

**Question as described by prep sites:** The levels are: 1. Create an account, deposit and transfer. 2. Rank the top spenders. 3. Schedule and cancel payments. 4. Merge accounts and look up a balance at a past timestamp.

No first-hand account in this research named the banking task. It ranks first on the Coinbase-tagged LeetCode list \[S17\], and a prep-site question list includes an in-memory banking system \[S19\].

**Key insight:** Validate before you change anything. A transfer fails if either account is missing, both accounts are the same, or funds are short. Keep `Map<String, Account>`, with outgoing totals for ranking. Store scheduled payments in a priority queue keyed by (due time, sequence) and process them before each new operation. Answer historical balance queries from a per-account list of (timestamp, balance) with binary search.

**Complexity:** O(1) expected for create, deposit and transfer. Top-k is O(n log k) with a heap. Scheduled payments are O(log s) each. A historical lookup is O(log h).

**Sources:** S17, S19 (secondary)

#### R5. File system

**Named report (limited detail)** • Priority 2 • LeetCode: [1166 Design File System](https://leetcode.com/problems/design-file-system/) (Medium, Premium) and [588 Design In-Memory File System](https://leetcode.com/problems/design-in-memory-file-system/) (Hard, Premium)

**Question:** A Senior Software Engineer candidate (New York, April 2025) reports “Build a filesystem in code signal” with no other detail \[S10\]. Both LeetCode problems appear on the Coinbase-tagged list \[S17\]. A secondary listing describes in-memory cloud storage with per-user quotas, eviction and compression \[S19\].

**Key insight:** Build a trie keyed by path segment, where each node is a directory or a file. Creating a path requires its parent to exist. `ls` returns sorted child names, or the file name for a file path. Later levels such as size, quotas, copy and move become fields and methods on the node.

**Complexity:** O(L) per operation for path length L. `ls` is O(L + c log c) for c children.

**Sources:** S10 (Apr 2025), S17, S19

### API design and data access (Domain round)

#### R3. Transaction search API with cursor pagination

**Named report (no LeetCode equivalent)** • Priority 1

**Question:** Given transactions such as `{id, time, userId, currency, amount}`, write a generic search that filters on combinations of fields with `=`, `>`, `<` and similar. The input format is open-ended; you design it \[S2\]. Then: - explain why pagination is needed; - compare offset and cursor pagination; - choose a cursor column; - add cursor pagination with a limit, several filters and a next link \[S2, S3, S4\].

**Key insight:** Model a `Filter(field, op, value)` and combine filters with AND. Return a `Page(items, nextCursor)`. Offset pagination is simple but skips or repeats rows when data changes, and it costs O(offset) to reach a page. A cursor is the last row’s sort key. That key must be unique and stable, such as the `id`, or (time, id) when sorting by time. Encode it as an opaque token so clients cannot depend on its format.

**Complexity:** O(log n + r) per page, where r is the number of rows scanned to fill the page, when data is sorted by the cursor key. A full scan is O(n).

> **Watch out:** One L5 candidate coded all of it but had no time to test and received “No Hire” for this round \[S3\]. Another candidate says part 1 has no catch, so implement it quickly \[S4\]. Write two or three tests as you go.

**Sources:** S2 (Feb 2025), S3 (Oct 2024), S4 (May 2024). Related: S16 (an April 2026 AI-assisted round on a database-cursor codebase). A Java version is in the Java patterns section.

### Graphs

#### R7. Currency conversion and best exchange rate

**Named / variant report** • Priority 2 • LeetCode: [399 Evaluate Division](https://leetcode.com/problems/evaluate-division/) (Medium). For the best-rate variant: [1514 Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/) (Medium).

**Question:** Given currency pairs and rates (for example BTC-USD), convert one currency to another \[S5\]. In a variant with several quotes and paths, find the best rate \[S6\].

**Key insight:** Treat currencies as nodes. A rate gives an edge a→b with weight r, and b→a with weight 1/r if quotes are two-way. If rates are consistent, any path works, so DFS or BFS and multiply. For the best rate, maximize the product. Dijkstra works only when every rate is at most 1, as with probabilities. With real rates above 1, use Bellman-Ford (relax all edges V−1 times). An improvement on one more pass means an arbitrage cycle, which is a good point to raise for a crypto exchange.

**Complexity:** DFS is O(V + E) per query. Bellman-Ford is O(V·E).

**Sources:** S5 (Mar 2022), S6 (Jul 2021). A Java version is in the Java patterns section.

#### R12. Block mining with transaction dependencies

**Variant report** • Priority 2 • Related LeetCode: [210 Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) (Medium)

**Question:** Choose transactions for a block of limited size to maximize fees, where some transactions depend on a parent. The problem statement was vague, with no input or output format \[S16\].

**Key insight:** Without dependencies this is greedy by fee per byte, which is an approximation of knapsack. A child is only valid if its parent is in the block. Score each transaction together with its not-yet-included ancestors as one package, and add packages in topological order. Say out loud that greedy is not optimal and ask whether an exact answer is required.

**Complexity:** O(n log n) without dependencies. O(n²) with simple package re-scoring.

**Sources:** S16 (Apr 2026)

### Streams, scheduling and heaps

#### R8. Fixed-order task scheduling with cooldown

**Named report** • Priority 2 • LeetCode: [2365 Task Scheduler II](https://leetcode.com/problems/task-scheduler-ii/) (Medium)

**Question:** Tasks must run in the given order. The same task type needs at least n days between runs. Return the minimum number of days \[S15\].

**Key insight:** Keep a map from task to the earliest day it may run next. The day becomes `max(day + 1, nextAllowed[task])`, then set `nextAllowed[task] = day + n + 1`. Follow-ups covered n = 0, an empty list, string task IDs, and where a maintainer would introduce a bug. The candidate named the `n + 1` offset as a variable.

**Complexity:** O(m) time and O(u) space for m tasks and u task types. Use `long` for days.

**Sources:** S15 (May 2026)

#### R9. Moving average over the last k values

**Named report** • Priority 2 • LeetCode: [346 Moving Average from Data Stream](https://leetcode.com/problems/moving-average-from-data-stream/) (Easy, Premium)

**Question:** `next(val)` returns the average of the last k values, or of all values if fewer than k \[S15\].

**Key insight:** Use a circular array of size k and a running sum. Subtract the value being overwritten. Follow-ups covered: - unit tests for a partial window, a full window, wraparound, k = 1 and negative values; - floating-point drift (keep a `long` sum); - rejecting k ≤ 0; - thread safety.

For thread safety, make `next` `synchronized` or use one lock, because the sum, the index and the count must change together.

**Complexity:** O(1) per call, O(k) space.

**Sources:** S15 (May 2026)

#### R10. Leaderboard with k-th highest score, updates and removals

**Variant report** • Priority 2 • LeetCode: [703 Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) (Easy). Closer but Premium: [1244 Design A Leaderboard](https://leetcode.com/problems/design-a-leaderboard/) (Medium).

**Question:** Add or update a user’s score, remove a user, and query the current k-th highest score, or null if there are fewer than k users \[S15\].

**Key insight:** A size-k min-heap solves LC 703 but cannot remove arbitrary users. Use two ordered sets of (score, userId): one for the top k and one for the rest, and rebalance after each change. Keep `Map<user, score>` so an update deletes the old entry first. The candidate missed that until asked.

**Complexity:** O(log n) per operation, O(n) space.

**Sources:** S15 (May 2026)

#### R11. Order book

**Topic and question-page reports** • Priority 2 • LeetCode: [1801 Number of Orders in the Backlog](https://leetcode.com/problems/number-of-orders-in-the-backlog/) (Medium)

**Question:** Reports include: - order book reconstruction from the Coinbase Exchange market data feed (Glassdoor question page, no date shown) \[S18\]; - maximum trader profit from a list of buy and sell orders (2021 intern) \[S8\].

LC 1801 is on the Coinbase-tagged list \[S17\]. Secondary listings describe a crypto order manager with order states \[S19\].

**Key insight:** Keep bids in a max-heap and asks in a min-heap. Match while best bid ≥ best ask, and allow partial fills. To rebuild a book from a feed, keep a `TreeMap<price, size>` per side (bids in descending order). Apply the snapshot, then each level update. A size of 0 removes the level.

**Complexity:** O(log P) per update for P price levels. LC 1801 is O(n log n).

**Sources:** S8 (Feb 2021), S17, S18, S19

#### R13. Prioritized job queue with retry limits

**Named report (no LeetCode equivalent)** • Priority 3 • Related LeetCode: [1834 Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu/) (Medium)

**Question:** “Implement a function to simulate a prioritized job queue with retry limits” (Canada, July 2025) \[S13\].

**Key insight:** Use a `PriorityQueue<Job>` ordered by (priority, sequence number), so equal priorities run first-in first-out. When a job fails, increase its attempt count. Requeue it if it is under the limit, optionally with a backoff time. Otherwise move it to a dead-letter list. Ask whether retries keep their priority.

**Complexity:** O(log n) per enqueue or dequeue.

**Sources:** S13 (Jul 2025)

#### R14. K-th element

**Topic-only report** • Priority 3 • LeetCode: [215 Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (Medium)

**Key insight:** A size-k min-heap is O(n log k). Quickselect is O(n) on average, O(n²) at worst unless the pivot is randomized. Mention the heap for streams.

**Sources:** S13 (Jul 2025, “a k-th element type problem”)

### Older or one-off reports

#### R15. Connect Four game

**Named report** • Priority 3 • Related LeetCode: [348 Design Tic-Tac-Toe](https://leetcode.com/problems/design-tic-tac-toe/) (Medium, Premium)

**Question:** Implement Connect Four in a 90-minute round (India, SDE2, 2021) \[S7\].

**Key insight:** Track the height of each column so a drop is O(1). After each move, check only the four directions through the last piece, counting outward both ways. Separate the `Board`, `Game` and `Player` classes, and reject moves on full columns or after the game ends.

**Complexity:** O(1) per move (4 directions × up to 3 steps each way). O(R·C) board.

**Sources:** S7 (Nov 2021)

#### R16. Longest common subarray

**Named report** • Priority 3 • LeetCode: [718 Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) (Medium)

**Key insight:** `dp[i][j] = dp[i-1][j-1] + 1` when `a[i-1] == b[j-1]`, else 0. The answer is the maximum cell. A single row works if you iterate j backwards.

**Complexity:** O(m·n) time, O(n) space.

**Sources:** S7 (Nov 2021, Karat screen)

### Other problems on the Coinbase-tagged LeetCode list

These appear on a third-party list of LeetCode problems tagged to Coinbase \[S17\]. No first-hand account in this research describes them, so practise them after the problems above. The list also includes R1, R2, R4, R5, R7 and R11.

| Problem                                                                                                                                    | Difficulty | Key insight                                                                                                                            | Complexity                                 |
|--------------------------------------------------------------------------------------------------------------------------------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| [2325 Decode the Message](https://leetcode.com/problems/decode-the-message/)                                                               | Easy       | Map each letter to the next unused alphabet letter on its first appearance in the key; keep spaces.                                    | O(K + M) time, O(1) space                  |
| [2369 Check if There is a Valid Partition For The Array](https://leetcode.com/problems/check-if-there-is-a-valid-partition-for-the-array/) | Medium     | `dp[i]` is true if `dp[i-2]` and a valid pair, or `dp[i-3]` and three equal or three consecutive values.                               | O(n) time, O(1) space with three variables |
| [528 Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight/)                                                      | Medium     | Prefix sums, then binary search for the first prefix greater than or equal to a random number in \[1, total\].                         | O(n) setup, O(log n) per pick              |
| [3043 Find the Length of the Longest Common Prefix](https://leetcode.com/problems/find-the-length-of-the-longest-common-prefix/)           | Medium     | Put every numeric prefix of `arr1` in a HashSet (or digit trie), then test the prefixes of each `arr2` value from longest to shortest. | O((n + m)·D) for D ≤ 9 digits              |
| [68 Text Justification](https://leetcode.com/problems/text-justification/)                                                                 | Hard       | Fill each line greedily, then spread the spaces with extra ones on the left. Left-justify the last line and single-word lines.         | O(total characters)                        |

------------------------------------------------------------------------

## Part 2: General practice problems (not reported as asked by Coinbase)

These build the skills behind the reported problems. Do Priority A first.

### Stateful design, time and versions

| Problem                                                                                            | Difficulty | Priority | Why it helps / key insight                                                                        | Complexity              |
|----------------------------------------------------------------------------------------------------|------------|----------|---------------------------------------------------------------------------------------------------|-------------------------|
| [1797 Design Authentication Manager](https://leetcode.com/problems/design-authentication-manager/) | Medium     | A        | TTL with lazy expiry: store expiry times and check them on read. This is level 3 of R2.           | O(1) per op, O(n) count |
| [1146 Snapshot Array](https://leetcode.com/problems/snapshot-array/)                               | Medium     | A        | Versioned reads with binary search over (snapId, value) per index, as in historical balances (R4) | O(log s) get            |
| [2034 Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/)             | Medium     | A        | Out-of-order corrections: a map plus a sorted multiset, or heaps with lazy deletion               | O(log n) per op         |
| [146 LRU Cache](https://leetcode.com/problems/lru-cache/)                                          | Medium     | B        | HashMap plus doubly linked list, a classic extension level for a KV store                         | O(1) per op             |
| [2241 Design an ATM Machine](https://leetcode.com/problems/design-an-atm-machine/)                 | Medium     | B        | Validate before mutating; roll back on failure (as for bank transfers)                            | O(1) per op             |
| [380 Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/)      | Medium     | B        | Array plus index map; swap with the last element to delete                                        | O(1) per op             |

### Iterators

| Problem                                                                                       | Difficulty       | Priority | Why it helps / key insight                                      | Complexity                 |
|-----------------------------------------------------------------------------------------------|------------------|----------|-----------------------------------------------------------------|----------------------------|
| [284 Peeking Iterator](https://leetcode.com/problems/peeking-iterator/)                       | Medium           | A        | Cache one lookahead value. This is the core of a skip iterator. | O(1) per op                |
| [173 Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) | Medium           | B        | A lazy iterator with an explicit stack                          | O(1) amortized, O(h) space |
| [900 RLE Iterator](https://leetcode.com/problems/rle-iterator/)                               | Medium           | B        | An iterator over a compressed form, similar to a range iterator | O(1) amortized             |
| [251 Flatten 2D Vector](https://leetcode.com/problems/flatten-2d-vector/)                     | Medium (Premium) | B        | Skip empty inner lists in `hasNext()`                           | O(1) amortized             |

### Graphs

| Problem                                                                                            | Difficulty | Priority | Why it helps / key insight                                                         | Complexity |
|----------------------------------------------------------------------------------------------------|------------|----------|------------------------------------------------------------------------------------|------------|
| [1514 Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/) | Medium     | A        | Max-product path; Dijkstra is valid because every weight is ≤ 1 (contrast with R7) | O(E log V) |
| [743 Network Delay Time](https://leetcode.com/problems/network-delay-time/)                        | Medium     | B        | Plain Dijkstra with a heap                                                         | O(E log V) |
| [207 Course Schedule](https://leetcode.com/problems/course-schedule/)                              | Medium     | B        | Kahn’s algorithm and cycle detection for dependency problems                       | O(V + E)   |

### Heaps, streams and scheduling

| Problem                                                                                                     | Difficulty | Priority | Why it helps / key insight                                       | Complexity               |
|-------------------------------------------------------------------------------------------------------------|------------|----------|------------------------------------------------------------------|--------------------------|
| [295 Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)             | Hard       | A        | The two-heap split behind the leaderboard (R10)                  | O(log n) add, O(1) query |
| [621 Task Scheduler](https://leetcode.com/problems/task-scheduler/)                                         | Medium     | B        | Cooldown when reordering is allowed, to contrast with R8         | O(n)                     |
| [480 Sliding Window Median](https://leetcode.com/problems/sliding-window-median/)                           | Hard       | B        | Two ordered sets with arbitrary removal, the exact R10 technique | O(n log k)               |
| [23 Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)                              | Hard       | B        | A heap of k cursors, also used for merging price feeds           | O(N log k)               |
| [121 Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)       | Easy       | B        | Running minimum; the warm-up for trader-profit prompts           | O(n), O(1)               |
| [122 Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | Medium     | B        | Sum every positive day-to-day difference                         | O(n), O(1)               |

### Concurrency (for thread-safety follow-ups)

| Problem                                                                                            | Difficulty       | Priority | Why it helps / key insight                                                   | Complexity     |
|----------------------------------------------------------------------------------------------------|------------------|----------|------------------------------------------------------------------------------|----------------|
| [1114 Print in Order](https://leetcode.com/problems/print-in-order/)                               | Easy             | B        | `CountDownLatch` or `Semaphore` ordering; warm-up for Java concurrency tools | O(1)           |
| [1188 Design Bounded Blocking Queue](https://leetcode.com/problems/design-bounded-blocking-queue/) | Medium (Premium) | B        | `ReentrantLock` plus two `Condition`s; always wait in a `while` loop         | O(1) per op    |
| [1242 Web Crawler Multithreaded](https://leetcode.com/problems/web-crawler-multithreaded/)         | Medium (Premium) | B        | `ExecutorService` plus a concurrent visited set; know when the work is done  | O(V + E) total |

------------------------------------------------------------------------

## Java patterns

### Iterator family (R1)

```java
interface IntIterator {
    boolean hasNext();
    int next();
}

final class ListIntIterator implements IntIterator {
    private final List<Integer> values;
    private int index;

    ListIntIterator(List<Integer> values) { this.values = List.copyOf(values); }

    public boolean hasNext() { return index < values.size(); }

    public int next() {
        if (!hasNext()) throw new NoSuchElementException();
        return values.get(index++);
    }
}

/** Inclusive end, as in the reported examples; confirm with the interviewer. */
final class RangeIterator implements IntIterator {
    private final long end;
    private final int step;
    private long current;

    RangeIterator(int start, int end, int step) {
        if (step == 0) throw new IllegalArgumentException("step must be non-zero");
        this.current = start;
        this.end = end;
        this.step = step;
    }

    public boolean hasNext() { return step > 0 ? current <= end : current >= end; }

    public int next() {
        if (!hasNext()) throw new NoSuchElementException();
        int value = (int) current;
        current += step;
        return value;
    }
}

/** Round-robin over any iterators, including other InterleavingIterators. */
final class InterleavingIterator implements IntIterator {
    private final Deque<IntIterator> active = new ArrayDeque<>();

    InterleavingIterator(List<? extends IntIterator> iterators) {
        for (IntIterator it : iterators) {
            if (it.hasNext()) active.addLast(it);
        }
    }

    public boolean hasNext() { return !active.isEmpty(); }

    public int next() {
        if (active.isEmpty()) throw new NoSuchElementException();
        IntIterator it = active.pollFirst();
        int value = it.next();
        if (it.hasNext()) active.addLast(it);
        return value;
    }
}
```

Test: `[[0,1,2],[],[3,4],[5]]` gives `0,3,5,1,4,2`. Mixing `new RangeIterator(0, 4, 2)` with `List.of(7, 8)` gives `0,7,2,8,4`.

### Filter and cursor pagination (R3)

```java
record Transaction(long id, long time, long userId, String currency, long amountMinor) {}

enum Op { EQ, GT, GTE, LT, LTE }

record Filter(String field, Op op, long value) {
    private static final Map<String, ToLongFunction<Transaction>> FIELDS = Map.of(
            "id", Transaction::id,
            "time", Transaction::time,
            "userId", Transaction::userId,
            "amount", Transaction::amountMinor);

    Filter {
        if (!FIELDS.containsKey(field)) {
            throw new IllegalArgumentException("unknown field: " + field);
        }
    }

    boolean matches(Transaction tx) {
        long actual = FIELDS.get(field).applyAsLong(tx);
        return switch (op) {
            case EQ -> actual == value;
            case GT -> actual > value;
            case GTE -> actual >= value;
            case LT -> actual < value;
            case LTE -> actual <= value;
        };
    }
}

record Page(List<Transaction> items, String nextCursor) {}

final class TransactionStore {
    private final List<Transaction> byId;

    TransactionStore(Collection<Transaction> transactions) {
        byId = new ArrayList<>(transactions);
        byId.sort(Comparator.comparingLong(Transaction::id));
    }

    Page search(List<Filter> filters, int limit, String cursor) {
        if (limit <= 0) throw new IllegalArgumentException("limit must be positive");
        int i = cursor == null ? 0 : firstIndexAfter(decode(cursor));
        List<Transaction> items = new ArrayList<>();
        while (i < byId.size() && items.size() < limit) {
            Transaction tx = byId.get(i++);
            if (filters.stream().allMatch(f -> f.matches(tx))) items.add(tx);
        }
        boolean mayHaveMore = items.size() == limit && i < byId.size();
        String next = mayHaveMore ? encode(items.get(items.size() - 1).id()) : null;
        return new Page(items, next);
    }

    private int firstIndexAfter(long id) {
        int lo = 0, hi = byId.size();
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (byId.get(mid).id() <= id) lo = mid + 1; else hi = mid;
        }
        return lo;
    }

    private static String encode(long id) {
        byte[] bytes = Long.toString(id).getBytes(StandardCharsets.UTF_8);
        return Base64.getUrlEncoder().encodeToString(bytes);
    }

    private static long decode(String cursor) {
        byte[] bytes = Base64.getUrlDecoder().decode(cursor);
        return Long.parseLong(new String(bytes, StandardCharsets.UTF_8));
    }
}
```

Talking points: the cursor encodes the last `id` and is opaque to clients. New rows never shift a page. The last page may be empty when the final rows do not match; fetching `limit + 1` rows avoids that. To sort by time, make the cursor `(time, id)` so it stays unique.

### Best exchange rate with arbitrage check (R7)

```java
record Quote(String from, String to, double rate) {}

static OptionalDouble bestRate(List<Quote> quotes, String source, String target) {
    Set<String> currencies = new HashSet<>(List.of(source, target));
    for (Quote q : quotes) {
        currencies.add(q.from());
        currencies.add(q.to());
    }
    Map<String, Double> best = new HashMap<>(Map.of(source, 1.0));
    for (int round = 1; round < currencies.size(); round++) {
        boolean changed = false;
        for (Quote q : quotes) {
            Double fromRate = best.get(q.from());
            if (fromRate == null) continue;
            double candidate = fromRate * q.rate();
            if (candidate > best.getOrDefault(q.to(), 0.0)) {
                best.put(q.to(), candidate);
                changed = true;
            }
        }
        if (!changed) break;
    }
    for (Quote q : quotes) {
        Double fromRate = best.get(q.from());
        if (fromRate == null) continue;
        double current = best.getOrDefault(q.to(), 0.0);
        if (fromRate * q.rate() > current * (1 + 1e-9)) {
            throw new IllegalStateException("arbitrage cycle reachable from " + source);
        }
    }
    Double rate = best.get(target);
    return rate == null ? OptionalDouble.empty() : OptionalDouble.of(rate);
}
```

Add a reverse quote with rate `1 / r` only if the interviewer says quotes are two-way. Real exchanges have separate bid and ask prices, so the reverse rate is not exactly `1 / r`.

------------------------------------------------------------------------

## 10-day practice plan

Write every solution as you would in the interview: classes, names, input checks and a few tests. Use the language you write most fluently; Coinbase asks for idiomatic code in your chosen language \[S1\]. Time each session.

| Day | Focus                                       | Problems                                                                                    | Done when                                                                                |
|-----|---------------------------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| 1   | How Coinbase grades; set up                 | Read S1. Build a Java or Python scratch project with a test runner. Do 121 and 2325.        | Your template project compiles and runs tests in under a minute                          |
| 2   | Iterators (Tech Execution)                  | R1 in all four levels in 60 minutes; 284; 341                                               | The interleaver accepts mixed range, list and nested interleaving iterators              |
| 3   | CodeSignal simulation: KV store             | R2 in four levels in 90 minutes; 981; 1797                                                  | Levels 1–2 take under 25 minutes with no optimizing                                      |
| 4   | CodeSignal simulation: bank and file system | R4 (2043, then add top spenders, scheduling and history); R5 (1166 or a free trie version)  | Each level passes your own tests before you move on                                      |
| 5   | Domain round                                | R3 from a blank file: filters, then offset pagination, then cursor pagination               | You can explain offset vs cursor trade-offs and the choice of cursor column in 2 minutes |
| 6   | Graphs                                      | 399, 1514, R7 with an arbitrage check, 210                                                  | You can say why Dijkstra fails when rates exceed 1                                       |
| 7   | Streams and scheduling                      | 2365, R9 (346 or a free version), 703, then R10 with removals; 295                          | R10 handles updates and removals at the top-k boundary                                   |
| 8   | Order book and tag list                     | 1801, R11 feed rebuild, 528, 2369, 3043                                                     | You can match orders with partial fills                                                  |
| 9   | Thread safety and money                     | Make R2 and R9 thread-safe; 1114; switch R4 to `long` minor units                           | You can explain why the lock must cover the sum, the index and the count together        |
| 10  | Mock interviews                             | One 90-minute four-level simulation and one 60-minute pair-programming mock, thinking aloud | You finish with a short self-review against the grading table                            |

**If you have only 3 days:** Do day 2, then days 3 and 5 together, then day 10.

**In the room:** - Restate the problem and ask two or three clarifying questions. - Agree the interface, then code the simplest version. - Run a test after every level. - Mention where you would extend the code, but build only what is asked. - If time runs short, explain the approach for the remaining part, as one candidate advises \[S9\].

------------------------------------------------------------------------

## Sources

All sources were accessed October 24, 2026. “First-person” means the author describes their own interview. None of these sources was independently verified.

| ID  | Source                                                                                                                                                                                                                 | Date                           | Type                 | Used for                                                                                             |
|-----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|----------------------|------------------------------------------------------------------------------------------------------|
| S1  | [Coinbase blog: How Coinbase interviews for engineering roles](https://www.coinbase.com/blog/how-coinbase-interviews-for-engineering-roles)                                                                            | Sep 7, 2021                    | Official             | Grading criteria, round types                                                                        |
| S2  | [LeetCode Discuss: Coinbase IC4, India, Offer](https://leetcode.com/discuss/post/6392076/)                                                                                                                             | Feb 12, 2025                   | First-person         | Two-key KV store (CodeSignal); iterator levels; transaction filter and cursor pagination             |
| S3  | [LeetCode Discuss: Coinbase L5 Interview](https://leetcode.com/discuss/interview-experience/5911625/Coinbase-L5-Interview/)                                                                                            | Oct 14, 2024                   | First-person         | KV store with prefix search and TTL; iterators; pagination (No Hire)                                 |
| S4  | [LeetCode Discuss: Coinbase IC5, Offer](https://leetcode.com/discuss/interview-experience/5117593/Coinbase-IC5-or-Offer/)                                                                                              | May 5, 2024                    | First-person         | Transaction filters and pagination; zigzag iterator in 3 parts                                       |
| S5  | [LeetCode Discuss: Coinbase Onsite SWE IC5](https://leetcode.com/discuss/interview-question/1877108/coinbase-onsite-swe-ic5/)                                                                                          | Mar 23, 2022                   | First-person         | Interleaving, range and cycle iterators; currency conversion                                         |
| S6  | [LeetCode Discuss: Find best exchange rate](https://leetcode.com/discuss/interview-experience/1335225/)                                                                                                                | Jul 13, 2021                   | First-person (brief) | Best exchange rate variant                                                                           |
| S7  | [LeetCode Discuss: SDE2, Coinbase, India, Offer](https://leetcode.com/discuss/interview-experience/1557665/sde2-coinbase-india-offer/)                                                                                 | Nov 3, 2021                    | First-person         | Connect Four; longest common subarray                                                                |
| S8  | [LeetCode Discuss: Coinbase (reject), SWE Intern](https://leetcode.com/discuss/interview-experience/1076690/Coinbase)                                                                                                  | Feb 21, 2021                   | First-person         | Max profit from buy and sell orders                                                                  |
| S9  | [Medium: Coinbase Interview Experience, Software Engineer Backend](https://medium.com/@varshareddyarrabelli2003/coinbase-interview-experience-backend-3a523d97e15f)                                                    | May 27, 2024                   | First-person         | 4-question CodeSignal; transaction machine coding; iterator round                                    |
| S10 | [Taro: Senior Software Engineer, New York](https://www.jointaro.com/interviews/companies/coinbase/experiences/senior-software-engineer-new-york-ny-april-29-2025-no-offer-neutral-967fd20f/)                           | Apr 29, 2025                   | First-person (brief) | File system on CodeSignal                                                                            |
| S11 | [Taro: Software Engineer, Seattle](https://www.jointaro.com/interviews/companies/coinbase/experiences/software-engineer-seattle-wa-february-17-2025-no-offer-positive-a016f50e/)                                       | Feb 17, 2025                   | First-person (brief) | 4-part CodeSignal; streaming-data question                                                           |
| S12 | [Taro: Software Engineer, Bengaluru](https://www.jointaro.com/interviews/companies/coinbase/experiences/software-engineer-bengaluru-august-1-2025-no-offer-positive-6f088b75/)                                         | Aug 1, 2025                    | First-person (brief) | List and skip iterators                                                                              |
| S13 | [Taro: Software Engineer, Canada](https://www.jointaro.com/interviews/companies/coinbase/experiences/software-engineer-canada-july-29-2025-no-offer-positive-c6b45b41/)                                                | Jul 29, 2025                   | First-person (brief) | Prioritized job queue; k-th element; DP and prefix-sum OA                                            |
| S14 | [FrontendLead: Coinbase Frontend CodeSignal OA](https://discuss.frontendlead.com/t/coinbase-software-engineer-frontend-codesignal-oa/1729)                                                                             | Apr 15, 2025                   | First-person         | Nested list iterator                                                                                 |
| S15 | [PracHub: Four onsite rounds, mostly production code](https://prachub.com/interview-experiences/coinbase-software-engineer-interview-experience-four-onsite-rounds-mostly-production-code-not-leetcode)                | May 2026 (posted Aug 25, 2026) | First-person         | Task cooldown; moving average and thread safety; leaderboard                                         |
| S16 | [PracHub: Three OAs, block mining, two AI-assisted rounds](https://prachub.com/interview-experiences/coinbase-software-engineer-interview-experience-three-oas-a-block-mining-coding-round-and-two-ai-assisted-rounds) | Apr 2026 (posted Aug 24, 2026) | First-person         | AI-assisted OA and onsite; block mining                                                              |
| S17 | [CodeJeet: Coinbase LeetCode problems](https://codejeet.com/company/coinbase)                                                                                                                                          | Checked Oct 24, 2026           | Secondary list       | Coinbase-tagged LeetCode problems; basis of its frequency figures not stated                         |
| S18 | [Glassdoor question: Order book reconstruction](https://www.glassdoor.com/Interview/Please-implement-order-book-reconstruction-based-on-the-Coinbase-Exchange-market-data-feed-QTN_1398535.htm)                        | Not shown                      | Question page        | Order book from market data feed                                                                     |
| S19 | [PracHub: Coinbase coding questions](https://prachub.com/companies/coinbase/categories/coding-and-algorithms)                                                                                                          | Jul 2025 – Jun 2026            | Secondary list       | Banking, KV with TTL and backups, cloud storage, order manager (entries not labeled as first-person) |

## Extra practice questions

Short cues for questions specific to Coinbase, moved here from the general practice bank.

1.  **Which Coinbase tenet fits you best?** Pick from the 2021 culture doc: clear communication, act like an owner, or repeatable innovation, with a story each (S4, S1, S1).
2.  **Are you comfortable with mission first and not discussing politics at work?** Coinbase states this explicitly. Answer directly and honestly.
3.  **AI-assisted round: find a bug, plan a feature, review a PR, debug a production issue.** Narrate how you verify AI output, and keep the same evidence discipline you use for evals.
