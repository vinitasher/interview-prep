# C3 AI Coding Interview Questions

## Contents

- [How to read the evidence](#how-to-read-the-evidence)
- [Guide map](#guide-map)
- [Arrays sorting and grouping](#arrays-sorting-and-grouping)
  - [Q1 Sort integers by frequency](#q1-sort-integers-by-frequency)
  - [Q2 Group people by required group size](#q2-group-people-by-required-group-size)
  - [Q3 Top K frequent words](#q3-top-k-frequent-words)
- [Stacks and two pointer problems](#stacks-and-two-pointer-problems)
  - [Q4 Daily Temperatures variant](#q4-daily-temperatures-variant)
  - [Q5 Valid Parentheses](#q5-valid-parentheses)
  - [Q6 Trapping Rain Water](#q6-trapping-rain-water)
- [Graphs and nested structures](#graphs-and-nested-structures)
  - [Q7 Course Schedule](#q7-course-schedule)
  - [Q8 Count islands](#q8-count-islands)
  - [Q9 Flatten a nested list to a depth](#q9-flatten-a-nested-list-to-a-depth)
- [Dynamic programming and indexed insertion](#dynamic-programming-and-indexed-insertion)
  - [Q10 Count Vowels Permutation](#q10-count-vowels-permutation)
  - [Q11 Perfect Squares](#q11-perfect-squares)
  - [Q12 Photo Album](#q12-photo-album)
- [Linked lists and partially specified coding](#linked-lists-and-partially-specified-coding)
  - [Q13 Reverse a linked list subrange](#q13-reverse-a-linked-list-subrange)
  - [Q14 Hash map traversal and aggregation](#q14-hash-map-traversal-and-aggregation)
  - [Q15 Balanced parentheses with unspecified twist](#q15-balanced-parentheses-with-unspecified-twist)
- [Recent topic reports and weaker evidence](#recent-topic-reports-and-weaker-evidence)
  - [Q16 Sliding window with a hash map](#q16-sliding-window-with-a-hash-map)
  - [Q17 Greedy array variation](#q17-greedy-array-variation)
  - [Q18 REST API assessment task](#q18-rest-api-assessment-task)
- [Secondhand and partially accessible reports](#secondhand-and-partially-accessible-reports)
  - [Q19 Binary palindromic subsequences of length five](#q19-binary-palindromic-subsequences-of-length-five)
  - [Q20 Merge overlapping intervals](#q20-merge-overlapping-intervals)
  - [Why these items are separate](#why-these-items-are-separate)
- [Design prompts that may involve coding](#design-prompts-that-may-involve-coding)
  - [Q21 Flight seat booking system](#q21-flight-seat-booking-system)
  - [Q22 Elevator](#q22-elevator)
  - [Q23 Book shop with class design](#q23-book-shop-with-class-design)
- [General preparation recommendations](#general-preparation-recommendations)
- [Java examples for reported problem families](#java-examples-for-reported-problem-families)
  - [Daily Temperatures for Q4](#daily-temperatures-for-q4)
  - [Count Vowels Permutation for Q10](#count-vowels-permutation-for-q10)
- [Java graph implementation](#java-graph-implementation)
  - [Course Schedule for Q7](#course-schedule-for-q7)
  - [Tests to explain aloud](#tests-to-explain-aloud)
  - [Java habits that transfer across questions](#java-habits-that-transfer-across-questions)
- [A focused preparation plan](#a-focused-preparation-plan)
  - [Session 1 Arrays and maps](#session-1-arrays-and-maps)
  - [Session 2 Stacks and windows](#session-2-stacks-and-windows)
  - [Session 3 Graphs and parsing](#session-3-graphs-and-parsing)
  - [Session 4 Dynamic programming](#session-4-dynamic-programming)
  - [Session 5 Data structures and practical tasks](#session-5-data-structures-and-practical-tasks)
  - [Session 6 Object oriented design](#session-6-object-oriented-design)
  - [Session 7 Mock interview](#session-7-mock-interview)
  - [Current process signals](#current-process-signals)
- [Source register 1](#source-register-1)
  - [S1 FDE early professional experience](#s1-fde-early-professional-experience)
  - [S2 Software Engineer Data experience](#s2-software-engineer-data-experience)
  - [S3 OA and phone interview for FDE](#s3-oa-and-phone-interview-for-fde)
  - [S4 Applications and FDE online assessment](#s4-applications-and-fde-online-assessment)
  - [S5 C3 AI OA Arrays](#s5-c3-ai-oa-arrays)
  - [S6 Depth limited flattening phone interview](#s6-depth-limited-flattening-phone-interview)
- [Source register 2](#source-register-2)
  - [S7 Full Stack Developer question report](#s7-full-stack-developer-question-report)
  - [S8 Senior application and Lead offer experience](#s8-senior-application-and-lead-offer-experience)
  - [S9 Solutions Engineer loop](#s9-solutions-engineer-loop)
  - [S10 FDE interview process discussion](#s10-fde-interview-process-discussion)
  - [S11 FDE coding and technical design discussion](#s11-fde-coding-and-technical-design-discussion)
  - [S12 C3 AI OA and virtual onsite experience](#s12-c3-ai-oa-and-virtual-onsite-experience)
- [Source register 3 and research scope](#source-register-3-and-research-scope)
  - [S13 New graduate OA secondhand report](#s13-new-graduate-oa-secondhand-report)
  - [S14 Photo Album linked problem](#s14-photo-album-linked-problem)
  - [S15 Current C3 AI candidate reports](#s15-current-c3-ai-candidate-reports)
  - [S16 SDET phone interview report](#s16-sdet-phone-interview-report)
  - [S17 AI Solution Engineer offer experience](#s17-ai-solution-engineer-offer-experience)
  - [Scope and selection](#scope-and-selection)

Candidate reports and Java preparation guide

Research checked October 23, 2026

Use this guide to prepare for C3 AI software engineering, forward deployed engineering, solutions engineering, and related coding rounds. Start with the named problems and documented variants, then use the topic-only reports to choose broader practice. The collection includes 23 reported items or topic families, plus 8 explicitly recommended exercises.

## How to read the evidence

Verified report means that a public candidate account and its relevant text were inspected. It does not mean the candidate identity, interview event, or question has been independently authenticated. None of these reports is an official C3 AI question bank, and public sources cannot establish every question ever asked.

- Named report: a first-person candidate explicitly names or links a problem. The practice wording below is a concise paraphrase, not a recovered interview transcript.

- Variant report: the candidate describes a related problem or a modification. Only the stated similarities are supported.

- Topic-only report: the account identifies an algorithm family without enough detail to reconstruct a question.

- Limited evidence: secondhand accounts or search-index-only text. These are kept separate from inspected first-person reports.

- Recommendation: an editorial practice exercise, never evidence that C3 AI asked that exact question.

Difficulty labels are preparation estimates unless a candidate or linked LeetCode page is explicitly identified. Java approaches, tests, and suggested follow-ups are editorial guidance, not candidate testimony. Unknown constraints are not filled in as facts.

## Guide map

Pages 2–7: reported algorithms and topics. Page 8: weaker evidence. Page 9: design prompts. Page 10: recommended practice. Pages 11–12: Java examples. Page 13: study plan. Pages 14–16: sources.

Difficulty index: Easy: Q5. Easy to Medium: Q1. Medium: Q2–Q4, Q7–Q9, Q11, Q13, Q16, Q20. Hard: Q6, Q10, Q19. Variable or unclear: Q12, Q14–Q15, Q17–Q18, Q21–Q23. See each entry for the basis of its label.

## Arrays sorting and grouping

### Q1 Sort integers by frequency

Variant report • Difficulty: Easy to Medium

Question: Reorder integers using occurrence counts as the primary key. A January 2021 report specifies ascending value order for ties; a 2020 account describes original-array order ambiguously. The 2022 account links a variation of LC 1636.

Java approach: Build HashMap\<Integer,Integer\> counts. Sort boxed values or distinct keys with a comparator, then emit duplicates. Use Integer.compare rather than subtraction. O(n log n) time and O(n) auxiliary space for a boxed implementation.

Clarify and test: Ask whether frequency increases or decreases and whether ties use value or first appearance. LC 1636 uses increasing frequency but decreasing value; do not copy that tie rule into the reported ascending variant.

Report evidence: [S1](https://leetcode.com/discuss/post/1988156/c3ai-forward-deployed-software-engineer-early-professional-redwood-city-april-2022/) \| [S4](https://leetcode.com/discuss/post/1033856/c3ai-jan-2021-oa/) \| [S5](https://leetcode.com/discuss/post/955149/c3ai-oa-arrays/) \| [LeetCode practice problem](https://leetcode.com/problems/sort-array-by-increasing-frequency/)

### Q2 Group people by required group size

Named report • Difficulty: Medium on LeetCode

Question: Each person has a required group size. Partition people so that every person belongs to exactly one group of that size. S3 names LC 1282 in the OA.

Java approach: Map each size to a growing ArrayList\<Integer\>. Emit a bucket when its length reaches that size, and replace the bucket. O(n) time and O(n) space including output.

Clarify and test: Do not clear a list already stored in the result. Test singleton groups and several groups with the same size. The canonical problem guarantees a valid partition; clarify whether the interview does.

Report evidence: [S3](https://leetcode.com/discuss/post/836952/c3ai-oa-and-phone-interview-forward-deployed-engineer/) \| [LeetCode practice problem](https://leetcode.com/problems/group-the-people-given-the-group-size-they-belong-to/)

### Q3 Top K frequent words

Named report • Difficulty: Medium on LeetCode

Question: Return the k most frequent words, ordering equal-frequency words lexicographically. S3 identifies LC 692 in the OA.

Java approach: Count with HashMap\<String,Integer\>. Keep a size-k PriorityQueue whose root is the least desirable retained word: smaller count, then lexicographically larger word. Reverse extraction order. O(n + u log k) heap operations, O(u + k) space; string comparisons also depend on word length.

Clarify and test: Test ties at the kth boundary, k=1, and k=u. Confirm case sensitivity. A full sort of unique words is a simpler O(n + u log u) alternative.

Report evidence: [S3](https://leetcode.com/discuss/post/836952/c3ai-oa-and-phone-interview-forward-deployed-engineer/) \| [LeetCode practice problem](https://leetcode.com/problems/top-k-frequent-words/)

## Stacks and two pointer problems

### Q4 Daily Temperatures variant

Variant report • Difficulty: Medium estimate

Question: For each observation, find how long until a later, strictly larger observation. November 2021 and April 2022 reports link Daily Temperatures but explicitly describe a similar or modified problem.

Java approach: Use ArrayDeque\<Integer\> as a stack of unresolved indices. When a new value is larger, pop each smaller value and record the index difference. Each index is pushed and popped once: O(n) time, O(n) space.

Clarify and test: Clarify whether equality qualifies, whether the output is a distance or value, and the sentinel when no answer exists. Test equal, decreasing, and increasing sequences.

Report evidence: [S1](https://leetcode.com/discuss/post/1988156/c3ai-forward-deployed-software-engineer-early-professional-redwood-city-april-2022/) \| [S2](https://leetcode.com/discuss/post/1587019/c3ai-software-engineer-data-redwood-city-nov-2021-reject/) \| [LeetCode practice problem](https://leetcode.com/problems/daily-temperatures/)

### Q5 Valid Parentheses

Named report • Difficulty: Easy estimate

Question: Decide whether brackets are correctly matched and nested. S3 names LC 20 in the OA. This simple problem is distinct from the unspecified harder parentheses question in Q15.

Java approach: Push expected closing characters onto ArrayDeque\<Character\>. Every closing character must match the stack top; the stack must finish empty. O(n) time and O(n) space.

Clarify and test: Test an empty string, a closing bracket first, mismatched nesting, and leftover opening brackets. Ask whether non-bracket characters should be ignored or rejected.

Report evidence: [S3](https://leetcode.com/discuss/post/836952/c3ai-oa-and-phone-interview-forward-deployed-engineer/) \| [LeetCode practice problem](https://leetcode.com/problems/valid-parentheses/)

### Q6 Trapping Rain Water

Named report • Difficulty: Hard on LeetCode

Question: Given unit-width bars with nonnegative heights, compute total water retained between them. S3 names LC 42 for the phone interview.

Java approach: Maintain left and right pointers and running boundary maxima. Advance the side with the smaller current boundary and accumulate its deficit. O(n) time and O(1) extra space. Explain why the opposite side provides a sufficient barrier.

Clarify and test: Test monotone heights, plateaus, fewer than three bars, and multiple basins. Use long if relaxed constraints could make total water exceed an int.

Report evidence: [S3](https://leetcode.com/discuss/post/836952/c3ai-oa-and-phone-interview-forward-deployed-engineer/) \| [LeetCode practice problem](https://leetcode.com/problems/trapping-rain-water/)

## Graphs and nested structures

### Q7 Course Schedule

Named report • Difficulty: Medium estimate

Question: Given courses and directed prerequisite relationships, decide whether every course can be completed. The November 2021 Software Engineer Data report links Course Schedule in the onsite loop.

Java approach: Build adjacency lists and indegrees. Use Kahn’s topological traversal with ArrayDeque\<Integer\>; process all zero-indegree vertices and compare processed count with course count. O(V+E) time and space.

Clarify and test: Orient prerequisite edges consistently. Test a self-loop, disconnected courses, duplicate edges, and a cycle. Duplicate edges must be counted and decremented consistently. An ordering output is an editorial follow-up, not reported.

Report evidence: [S2](https://leetcode.com/discuss/post/1587019/c3ai-software-engineer-data-redwood-city-nov-2021-reject/) \| [LeetCode practice problem](https://leetcode.com/problems/course-schedule/)

### Q8 Count islands

Variant report from a comment • Difficulty: Medium as described by candidate

Question: A 2026 FDE commenter says the graph question asked for the number of islands. The report does not give the grid format, adjacency rule, or exact LeetCode identifier.

Java approach: For the standard four-neighbor grid version, scan cells and start BFS from each unvisited land cell. Mark it visited when queued. O(rows × columns) time and worst-case queue space. Use a separate visited array when input mutation is prohibited.

Clarify and test: Ask whether diagonal cells connect and whether the input is rectangular. Test all water, all land, isolated land cells, and diagonal-only contact. The linked LC 200 is related practice, not an exact match asserted by the source.

Report evidence: [S11](https://www.reddit.com/r/PlacementsPrep/comments/1vmrewz/recent_c3_ai_forward_deployed_engineer_interview/) \| [LeetCode practice problem](https://leetcode.com/problems/number-of-islands/)

### Q9 Flatten a nested list to a depth

Variant report • Difficulty: Medium estimate

Question: Implement depth-controlled flattening, including parsing and printing. In the July 2021 report, depth 1 preserves child lists; depth 2 expands one child-list level. This differs from a fully flattened iterator.

Java approach: Represent nodes as either integers or lists. Traverse children recursively with a remaining-depth argument; preserve a list when no expansion remains. Write a separate parser with an index cursor and a recursive serializer. O(N) work for parsing/output, with traversal bounded by visited nodes; O(depth) stack beyond the result.

Clarify and test: Confirm depth 0 and negative-depth behavior, empty lists, whitespace, negative numbers, and the grammar. Avoid claiming the original task used Java or that LC 341 has identical semantics.

Report evidence: [S6](https://leetcode.com/discuss/post/1335894/c3ai-phone-interview/) \| [LeetCode practice problem](https://leetcode.com/problems/flatten-nested-list-iterator/)

## Dynamic programming and indexed insertion

### Q10 Count Vowels Permutation

Named report • Difficulty: Hard on LeetCode

Question: Count length-n vowel strings with restricted next-letter choices, modulo 1,000,000,007. Reports S1 and S4 link LC 1220. S5 instead describes returning strings, so its output wording should not be silently treated as a count.

Java approach: Track counts ending in a, e, i, o, u. New counts are e+i+u, a+i, e+o, i, i+o respectively. Compute all five from the previous step. O(n) time, O(1) space. Use long for intermediate addition.

Clarify and test: For the canonical count problem, test n=1 → 5 and n=2 → 10. If enumeration is actually requested, output size dominates and a counting solution is insufficient.

Report evidence: [S1](https://leetcode.com/discuss/post/1988156/c3ai-forward-deployed-software-engineer-early-professional-redwood-city-april-2022/) \| [S4](https://leetcode.com/discuss/post/1033856/c3ai-jan-2021-oa/) \| [S5](https://leetcode.com/discuss/post/955149/c3ai-oa-arrays/) \| [LeetCode practice problem](https://leetcode.com/problems/count-vowels-permutation/)

### Q11 Perfect Squares

Named report • Difficulty: Medium as reported

Question: Find the fewest perfect squares whose sum is n. A Full Stack Developer report explicitly identifies LeetCode 279 in the second round.

Java approach: Let dp\[x\] be the minimum count for x. Initialize dp\[0\]=0 and minimize dp\[x-square\]+1 for each square≤x. O(n√n) time and O(n) space. A BFS over remainders is an alternative; mark states when discovered.

Clarify and test: Test n=1, a perfect square, and n=12 → 3. For generalized inputs clarify n=0 and negative values. Precompute squares or use a wide multiplication if bounds could overflow.

Report evidence: [S7](https://www.glassdoor.com/Interview/1st-round-went-well-30min-behavioral-about-my-goal-strong-and-weak-points-2nd-round-was-given-LeetCode-Medium-279-Pe-QTN_7868030.htm) \| [LeetCode practice problem](https://leetcode.com/problems/perfect-squares/)

### Q12 Photo Album

Named report with incomplete statement access • Difficulty: Medium to Hard estimate

Question: Multiple OA reports name the Photo Album problem. Its linked statement is an image whose full contents were not recovered. Practice reconstruction: insert each photo at its supplied current-album index and return the final order. This is not a verified transcription.

Java approach: For this reconstruction, ArrayList.add(index,value) gives a simple O(n²) baseline. For large n, process insertions backward: put photo i into the (index\[i\]+1)th empty final slot using a Fenwick tree, then mark that slot occupied. O(n log n) time and O(n) space.

Clarify and test: Confirm zero-based indices, insertion semantics, valid index bounds, and output format. The linked discussion mentions n below 200,000, which motivates a faster approach, but is not proof of the OA constraints.

Report evidence: [S1](https://leetcode.com/discuss/post/1988156/c3ai-forward-deployed-software-engineer-early-professional-redwood-city-april-2022/) \| [S4](https://leetcode.com/discuss/post/1033856/c3ai-jan-2021-oa/) \| [S5](https://leetcode.com/discuss/post/955149/c3ai-oa-arrays/) \| [S14](https://leetcode.com/discuss/post/424737/photo-album-problem/)

## Linked lists and partially specified coding

### Q13 Reverse a linked list subrange

Variant report • Difficulty: Medium estimate

Question: A Senior Software Engineer applicant who reports receiving a Lead offer describes reversing a linked-list sublist with follow-ups. Exact endpoints and follow-ups are not given.

Java approach: For the standard positions-left-through-right version, use a dummy head, walk to the node before left, and repeatedly move the next node to the front of the subrange. O(n) time and O(1) space.

Clarify and test: Clarify inclusive positions versus node references, valid bounds, and whether links or values may change. Test a range at the head, a one-node range, and the entire list. LC 92 is a practice mapping.

Report evidence: [S8](https://leetcode.com/discuss/post/7367334/c3ai-usa-lead-software-engineer-offer-by-oulv/) \| [LeetCode practice problem](https://leetcode.com/problems/reverse-linked-list-ii/)

### Q14 Hash map traversal and aggregation

Topic-only report • Difficulty: Easy as described by candidate

Question: A Solutions Engineer report describes a short hash-map aggregation problem. No input schema, aggregation function, or exact prompt is supplied.

Java approach: Practice grouping records by key and accumulating counts, sums, or extrema with HashMap.merge or computeIfAbsent. Typical aggregation is expected O(n) time and O(u) space; sorting results adds O(u log u).

Clarify and test: Confirm duplicate keys, missing fields, numeric range, and output ordering. Do not label Two Sum, Group Anagrams, or another specific problem as the reported question.

Report evidence: [S9](https://leetcode.com/discuss/post/7473489/)

### Q15 Balanced parentheses with unspecified twist

Topic-only report • Difficulty: Medium to Hard as described by candidate

Question: The Lead-offer report mentions a nontrivial balanced-parentheses problem and explicitly says the exact prompt is not remembered.

Java approach: Choose the algorithm only after clarifying the objective: stack for validation, backtracking for generation, or stack/DP for longest-valid-span. These are alternative preparation paths, not reconstructed interview details.

Clarify and test: Ask whether the task validates, generates, repairs, counts, or optimizes a substring. No evidence selects Generate Parentheses, Longest Valid Parentheses, or Remove Invalid Parentheses as an exact match.

Report evidence: [S8](https://leetcode.com/discuss/post/7367334/c3ai-usa-lead-software-engineer-offer-by-oulv/)

## Recent topic reports and weaker evidence

### Q16 Sliding window with a hash map

Topic-only report • Difficulty: Medium as described by candidate

Question: BalanceOdd144 reports a 2026 Chicago FDE coding round involving a sliding window and hash map through CodePair. No problem name or full constraints are given.

Java approach: Practice maintaining counts for a moving interval, expanding the right endpoint and shrinking the left while a validity rule fails. O(n) expected time if every endpoint advances once; O(u) state.

Clarify and test: The validity rule determines the algorithm. Do not assume longest distinct substring. Practice explaining the invariant and why each leftward removal restores it.

Report evidence: [S10](https://www.reddit.com/r/leetcode/comments/1vepsh4/c3_ai_forward_deployed_engineer_interview_process/)

### Q17 Greedy array variation

Topic-only report • Difficulty: Not specified

Question: Important-Pack-2432 describes a greedy/arrays variation in a 2026 FDE discussion, without stating the task.

Java approach: Practice stating a greedy choice and proving it with an exchange argument or a maintained bound. Sorting may cost O(n log n); an already ordered scan can be O(n). No concrete optimal algorithm can be selected from this report alone.

Clarify and test: Ask for the objective, operation rules, and counterexamples to a local choice. Interval scheduling is a recommendation, not the reported question.

Report evidence: [S10](https://www.reddit.com/r/leetcode/comments/1vepsh4/c3_ai_forward_deployed_engineer_interview_process/)

### Q18 REST API assessment task

Topic-only report • Difficulty: Easy as described by candidate

Question: A US OA report mentions an easy REST API question alongside graph questions. It does not identify an endpoint, pagination contract, or desired result.

Java approach: Practice fetching pages, parsing JSON, filtering records, and aggregating results. In Java 11+, HttpClient is available; confirm which JSON library the assessment permits. For P pages and N records, local processing is typically O(N), plus P network requests.

Clarify and test: Clarify pagination, missing fields, HTTP failures, and deterministic sorting. Any particular HackerRank REST exercise is only a practice suggestion.

Report evidence: [S12](https://leetcode.com/discuss/post/4911890/c3-AI-or-OA-or-VO-or-US-or-reject/)

Additional context: S17 reports a 90-minute OA with four medium questions spanning data structures, DP, graphs, and strings. It supplies no exact prompts and therefore does not create additional named questions here.

## Secondhand and partially accessible reports

### Q19 Binary palindromic subsequences of length five

Secondhand report • Difficulty: Hard estimate

Question: A February 2022 poster relays a friend’s OA: count index-distinct length-five palindromic subsequences in a binary string. The post’s short index example does not itself illustrate five selected positions.

Java approach: For each center, combine counts of ordered pairs (a,b) on its left with reversed pairs (b,a) on its right. Maintain two single-count arrays and two 2×2 pair-count arrays. Remove the center from the suffix before combining; then add it to the prefix. O(n) time and O(1) state for a binary alphabet.

Clarify and test: Confirm modulus and length bounds. Without a modulus, counts can exceed long; use BigInteger if needed. Test length\<5, all-identical input where answer is C(n,5), and alternating bits. Do not present this as a first-person verified report. Related LC 2484 uses decimal digits and specifies a modulus; it is not an exact match.

Report evidence: [S13](https://leetcode.com/discuss/post/1790062/c3ai-software-engineernew-grad-oa/) \| [LeetCode practice problem](https://leetcode.com/problems/count-palindromic-subsequences/)

### Q20 Merge overlapping intervals

Search-index-only candidate text • Difficulty: Medium estimate

Question: The indexed text of an August 2021 SDET phone report describes merging overlapping ranges, including \[1,3\] and \[2,4\] into \[1,4\]. The opened page did not expose the report body.

Java approach: Sort intervals by start, then merge into the last output interval whenever the next start overlaps its end. Use Integer.compare for starts. O(n log n) time and O(n) output space.

Clarify and test: Clarify whether touching endpoints merge and whether input may be sorted in place. Test empty input, nested ranges, disjoint ranges, and identical ranges. Treat the attribution as lower confidence until the report body can be rechecked.

Report evidence: [S16](https://leetcode.com/discuss/post/1426157/c3ai-sdet-role-interview/) \| [LeetCode practice problem](https://leetcode.com/problems/merge-intervals/)

### Why these items are separate

A detailed prompt can still have weaker provenance. Q19 is explicitly a story about a friend, while Q20 is supported by indexed text rather than a readable opened report. Neither receives the same evidence status as a directly inspected first-person account.

Conversely, a recent first-person report can have strong provenance but little question detail. Q16–Q18 establish topic families; they do not justify inventing inputs, examples, constraints, or exact LeetCode matches.

## Design prompts that may involve coding

These are adjacent to algorithm rounds. Scope and difficulty depend on requirements, so no universal Easy, Medium, or Hard label is assigned. The Java designs below are suggested starting points.

### Q21 Flight seat booking system

Reported object oriented design prompt • Difficulty: Scope dependent

Question: The November 2021 Software Engineer Data account reports designing a flight-seat booking system.

Java approach: Model FlightInstance, Seat, Reservation and a booking service. Keep seat inventory specific to a departure. Define hold, confirm, cancel and expiration operations; use a uniqueness constraint or transactional compare-and-set to prevent competing reservations.

Clarify and test: Discuss idempotency and races between expiration and payment. Write tests where two requests target the same seat. Class choices and transaction mechanisms are editorial preparation, not details claimed by the report.

Report evidence: [S2](https://leetcode.com/discuss/post/1587019/c3ai-software-engineer-data-redwood-city-nov-2021-reject/)

### Q22 Elevator

Reported design prompt • Difficulty: Scope dependent

Question: The April 2022 FDE account reports an elevator design discussion. It does not specify a complete required feature set or mandatory implementation language.

Java approach: Separate Elevator state, Request, Controller and a SchedulingStrategy. Represent direction, current floor and pending stops. Begin with a deterministic single-car policy before discussing dispatch across multiple cars.

Clarify and test: Clarify hall versus car requests, capacity, maintenance mode, and fairness. If coding is requested, make the policy testable with an injected clock or explicit simulation ticks. These extensions are recommendations.

Report evidence: [S1](https://leetcode.com/discuss/post/1988156/c3ai-forward-deployed-software-engineer-early-professional-redwood-city-april-2022/)

### Q23 Book shop with class design

Reported design and coding prompt • Difficulty: Senior or Lead scope

Question: The Lead-offer report describes book-shop high- and low-level design, coding classes, concurrency, and later support for fines. It also mentions search and database discussion.

Java approach: First clarify whether the domain is retail, lending, or both; fines alone do not settle that. Model copies separately from titles, isolate circulation or sale policies, and make state transitions atomic. Use interfaces for inventory and search dependencies.

Clarify and test: Test simultaneous checkout/purchase, idempotent requests, and adding a new fee policy. Avoid forcing a memorized library design onto ambiguous requirements.

Report evidence: [S8](https://leetcode.com/discuss/post/7367334/c3ai-usa-lead-software-engineer-offer-by-oulv/)

## General preparation recommendations

The following eight exercises are recommendations. Their exact prompts are not established as C3 AI questions by the evidence in this guide. Difficulty is an editorial estimate. Practice links lead to canonical problem pages, not company-attribution evidence.

#### R1 Longest Substring Without Repeating Characters

Medium recommendation. Build the sliding-window invariant behind Q16. Track last-seen positions and never move the left boundary backward. O(n) expected time. [LeetCode problem](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

#### R2 Group Anagrams

Medium recommendation. Practice hash-map grouping for Q14. Use a character-count signature or sorted key and define alphabet assumptions. O(total characters) with a fixed alphabet. [LeetCode problem](https://leetcode.com/problems/group-anagrams/)

#### R3 Generate Parentheses

Medium recommendation. Explore one possible parentheses objective for Q15. Backtrack with open≤n and close≤open; runtime is proportional to output length. [LeetCode problem](https://leetcode.com/problems/generate-parentheses/)

#### R4 Longest Valid Parentheses

Hard recommendation. Explore a different Q15 objective. Use an index stack with a boundary sentinel or DP. O(n) time, O(n) space. [LeetCode problem](https://leetcode.com/problems/longest-valid-parentheses/)

#### R5 Course Schedule II

Medium recommendation. Extend Q7 to emit a valid order. Return failure on a cycle; do not confuse topological order with breadth-first distances. O(V+E). [LeetCode problem](https://leetcode.com/problems/course-schedule-ii/)

#### R6 Non overlapping Intervals

Medium recommendation. Practice a provable greedy choice for Q17. Sort by ending time and keep compatible intervals. O(n log n). [LeetCode problem](https://leetcode.com/problems/non-overlapping-intervals/)

#### R7 LRU Cache

Medium recommendation. Practice class design and invariants. Combine a hash map with a doubly linked list for expected O(1) operations. Discuss thread safety separately. [LeetCode problem](https://leetcode.com/problems/lru-cache/)

#### R8 Binary Tree Level Order Traversal

Medium recommendation. Broaden traversal fluency beyond the directly reported graph tasks. Queue one level at a time; O(n) time and O(width) queue space. [LeetCode problem](https://leetcode.com/problems/binary-tree-level-order-traversal/)

## Java examples for reported problem families

These original Java methods implement canonical practice formulations, not proprietary interview submissions. Use Java 11 or later and import java.util.\*. Input arrays are assumed non-null. The examples below are tested separately from the report evidence.

### Daily Temperatures for Q4

static int\[\] dailyTemperatures(int\[\] values) {  
int\[\] answer = new int\[values.length\];  
Deque\<Integer\> pending = new ArrayDeque\<\>();  
for (int i = 0; i \< values.length; i++) {  
while (!pending.isEmpty()  
&& values\[i\] \> values\[pending.peek()\]) {  
int previous = pending.pop();  
answer\[previous\] = i - previous;  
}  
pending.push(i);  
}  
return answer;  
}

Invariant: pending indices have nonincreasing values from bottom to top. A popped index receives its first strictly warmer successor. Equal values remain unresolved. O(n) time and O(n) space.

### Count Vowels Permutation for Q10

static int countVowels(int n) {  
if (n \< 1) throw new IllegalArgumentException("n \>= 1");  
final long mod = 1_000_000_007L;  
long a = 1, e = 1, i = 1, o = 1, u = 1;  
for (int length = 2; length \<= n; length++) {  
long na = (e + i + u) % mod;  
long ne = (a + i) % mod;  
long ni = (e + o) % mod;  
long no = i;  
long nu = (i + o) % mod;  
a = na; e = ne; i = ni; o = no; u = nu;  
}  
return (int) ((a + e + i + o + u) % mod);  
}

Each variable counts strings ending in that vowel. The recurrence follows incoming transitions, not outgoing ones. New variables prevent updates from contaminating the same iteration. O(n) time and O(1) space.

## Java graph implementation

### Course Schedule for Q7

Contract: each pair is \[course, prerequisite\]; course IDs are in \[0, n). This method rejects cycles and accepts disconnected acyclic components. Duplicate edges remain safe because both indegree and adjacency count them.

static boolean canFinish(int n, int\[\]\[\] prerequisites) {  
List\<List\<Integer\>\> next = new ArrayList\<\>();  
for (int c = 0; c \< n; c++) next.add(new ArrayList\<\>());  
int\[\] indegree = new int\[n\];  
for (int\[\] edge : prerequisites) {  
next.get(edge\[1\]).add(edge\[0\]);  
indegree\[edge\[0\]\]++;  
}  
Deque\<Integer\> ready = new ArrayDeque\<\>();  
for (int c = 0; c \< n; c++) {  
if (indegree\[c\] == 0) ready.addLast(c);  
}  
int completed = 0;  
while (!ready.isEmpty()) {  
int c = ready.removeFirst();  
completed++;  
for (int dependent : next.get(c)) {  
if (--indegree\[dependent\] == 0) {  
ready.addLast(dependent);  
}  
}  
}  
return completed == n;  
}

Invariant: ready contains courses whose prerequisites have all been removed. If processing stops early, the remaining vertices contain a directed cycle. Time and space are O(V+E).

### Tests to explain aloud

- Daily Temperatures: \[70,70,71\] → \[2,1,0\]; a descending array → all zeros; empty array → empty result.

- Vowels: n=1 → 5, n=2 → 10, n=5 → 68. Also compare small lengths with exhaustive enumeration of legal transitions.

- Courses: no prerequisites → true; \[1,0\] → true; \[1,0\] and \[0,1\] → false; \[0,0\] → false; duplicate \[1,0\] edges → true.

### Java habits that transfer across questions

Use ArrayDeque for queue and stack behavior. Compare integers with Integer.compare. Use long for sums, products and intermediate modular arithmetic. State whether you mutate input. Separate parsing from the algorithm when the editor supplies no harness. For graph searches, record discovery when adding a state to the frontier.

## A focused preparation plan

This is a suggested study sequence, not a prediction of the interview loop. Adjust it to the role and recruiter instructions. Spend more time on explaining variants than memorizing question names.

### Session 1 Arrays and maps

Solve Q1–Q3 and Q14. Write the comparator contract first. Re-run frequency sorting under three tie rules: ascending value, descending value, and first occurrence.

### Session 2 Stacks and windows

Solve Q4–Q6, then R1. Explain why every index enters and leaves the stack or window at most once. Compare validation, generation and optimization interpretations of Q15.

### Session 3 Graphs and parsing

Implement Q7 and the standard Q8 grid variant. Finish Q9 with a parser and serializer, not only the flattening function. Use a blank file to simulate an unsupplied harness.

### Session 4 Dynamic programming

Implement Q10 and Q11. Derive base cases before writing loops. Attempt Q19 only after clarifying its weaker provenance and missing numeric contract.

### Session 5 Data structures and practical tasks

Practice Q12’s reconstructed insertion model, Q13, and one paginated-API exercise. Explain baseline complexity before optimizing. Check the permitted Java and JSON libraries.

### Session 6 Object oriented design

Pick one of Q21–Q23. Define entities, operations and invariants, then code a narrow end-to-end workflow. Test simultaneous requests and invalid state transitions.

### Session 7 Mock interview

Run a 45–60 minute coding mock with an unfamiliar medium problem. Reserve time for clarifications, a worked example, complexity, and executable tests. Follow with a design mock if relevant to the role.

### Current process signals

An October 22, 2026 New Grad FDE report describes a late-September HackerRank assessment followed by a 30-minute AI voice interview. An October 20 Data Scientist report describes a September interview with design, ML and coding. These reports support current process context but reveal no named coding questions. \[S15\]

Older OA reports describe three questions in 90 minutes, whereas S17 describes four. Live rounds also vary. Confirm your specific timing, language environment, and design expectations rather than treating any single account as company policy.

## Source register 1

All links were checked during research on October 23, 2026. A source date describes a post or interview only where explicitly available; crawl dates and relative display ages are not substituted for interview dates. The report links in the question entries are clickable.

### S1 FDE early professional experience

April 2022 interview; anonymous; Redwood City. First-person report. Supports frequency-sort variation, Photo Album, vowel counting, Daily Temperatures variation and elevator design. The named OA problems are historical evidence, not proof of current reuse.

[Open source](https://leetcode.com/discuss/post/1988156/c3ai-forward-deployed-software-engineer-early-professional-redwood-city-april-2022/)

### S2 Software Engineer Data experience

November 19, 2021 post; bhargavi1997; Redwood City. First-person report. Supports a Daily Temperatures-like problem, Course Schedule and flight-seat booking design.

[Open source](https://leetcode.com/discuss/post/1587019/c3ai-software-engineer-data-redwood-city-nov-2021-reject/)

### S3 OA and phone interview for FDE

Zoravor; publication date not visible in retrieved page. First-person report. Explicitly names LC 20, 1282 and 692 for OA and LC 42 for a phone round. The retrieved page does not establish a calendar date.

[Open source](https://leetcode.com/discuss/post/836952/c3ai-oa-and-phone-interview-forward-deployed-engineer/)

### S4 Applications and FDE online assessment

January 2021 in title; anonymous; early professional. First-person OA account. Supports frequency sorting with ascending value tie order, vowel counting and Photo Album.

[Open source](https://leetcode.com/discuss/post/1033856/c3ai-jan-2021-oa/)

### S5 C3 AI OA Arrays

November 30, 2020 post, updated December 1; Junnun Safoan. First-person OA account. Its vowel question says to return strings and its sort tie wording is ambiguous. Those differences are retained rather than normalized away.

[Open source](https://leetcode.com/discuss/post/955149/c3ai-oa-arrays/)

### S6 Depth limited flattening phone interview

July 13, 2021 post; anonymous; role unspecified. First-person prompt description with depth examples. Supports parsing, depth-limited flattening and printing in a 45-minute interview.

[Open source](https://leetcode.com/discuss/post/1335894/c3ai-phone-interview/)

## Source register 2

### S7 Full Stack Developer question report

Interview and publication dates not exposed. First-person Glassdoor question entry. Explicitly identifies LC 279 for a Full Stack Developer round; dates are not visible.

[Open source](https://www.glassdoor.com/Interview/1st-round-went-well-30min-behavioral-about-my-goal-strong-and-weak-points-2nd-round-was-given-LeetCode-Medium-279-Pe-QTN_7868030.htm)

### S8 Senior application and Lead offer experience

Anonymous; USA; date not exposed. First-person senior-to-lead offer account. Supports an unspecified parentheses task, linked-list subrange reversal and book-shop design involving coded classes.

[Open source](https://leetcode.com/discuss/post/7367334/c3ai-usa-lead-software-engineer-offer-by-oulv/)

### S9 Solutions Engineer loop

tzz5184; date and location not exposed. First-person loop account. Supports only a hash-map traversal/aggregation topic, plus a low-level design round with no named design prompt.

[Open source](https://leetcode.com/discuss/post/7473489/)

### S10 FDE interview process discussion

2026 discussion; comments display relative dates; Chicago and other locations. Read the comments by BalanceOdd144 for sliding window/hash map and Important-Pack-2432 for greedy/arrays. The original thread includes questions from prospective applicants, which are not reports of completed interviews.

[Open source](https://www.reddit.com/r/leetcode/comments/1vepsh4/c3_ai_forward_deployed_engineer_interview_process/)

### S11 FDE coding and technical design discussion

August 2026 thread; Ok-Quality-2799 comment displays two months ago. The Ok-Quality-2799 comment reports island counting. It does not supply the exact prompt or prove equivalence to LC 200. Other replies containing promotional links are not used to establish a question.

[Open source](https://www.reddit.com/r/PlacementsPrep/comments/1vmrewz/recent_c3_ai_forward_deployed_engineer_interview/)

### S12 C3 AI OA and virtual onsite experience

Anonymous; US; date not exposed. First-person US report. Describes graph and REST API tasks but omits exact questions. Difficulty is the candidate’s characterization.

[Open source](https://leetcode.com/discuss/post/4911890/c3-AI-or-OA-or-VO-or-US-or-reject/)

## Source register 3 and research scope

### S13 New graduate OA secondhand report

February 21, 2022 post, updated February 22; anonymous. Explicitly secondhand: the author attributes the OA to a friend. Supports only a lower-confidence binary length-five palindrome task.

[Open source](https://leetcode.com/discuss/post/1790062/c3ai-software-engineernew-grad-oa/)

### S14 Photo Album linked problem

Anonymous; date not exposed; main statement is an image. Problem discussion linked by several C3 AI accounts. It is not itself proof of a C3 AI interview. Full statement image was not recovered; Q12 labels its practice formulation as a reconstruction.

[Open source](https://leetcode.com/discuss/post/424737/photo-album-problem/)

### S15 Current C3 AI candidate reports

Page updated October 22, 2026; individual reports dated October 20 and 22. Current public page inspected, including reports dated October 20 and 22, 2026. Used for process recency only, not for new named coding questions.

[Open source](https://www.glassdoor.com/Interview/C3-AI-Interview-Questions-E312703.htm)

### S16 SDET phone interview report

August 25, 2021; linkcrux; search-index text available, opened page incomplete. Search-index candidate text describes interval merging. Direct page opening did not reveal the report body. Kept as limited evidence.

[Open source](https://leetcode.com/discuss/post/1426157/c3ai-sdet-role-interview/)

### S17 AI Solution Engineer offer experience

Suman Saurabh; date and location not exposed. First-person AI Solution Engineer account describes four medium OA questions and broad subject areas, without exact coding prompts.

[Open source](https://leetcode.com/discuss/post/6381632/c3ai-ai-solution-engineer-offer-accepted-x7ss/)

### Scope and selection

Research covered public LeetCode candidate discussions, Glassdoor candidate entries, and Reddit accounts across software engineering, FDE, Solutions, Full Stack and SDET roles. Recent 2026 process reports were checked alongside older posts containing concrete problem details. Repeated historical accounts were grouped by problem rather than counted as separate questions.

Third-party preparation lists, scraped company-tag lists, mirrors, unanswered requests for advice, and posts about other companies were not treated as candidate evidence. No numerical frequency ranking is offered: the sources are self-selected and may repeat or omit questions. Geography, seniority and team can change both content and difficulty.

Canonical LeetCode links explain practice tasks; they do not independently prove company attribution. Problem wording is paraphrased. Java approaches and the study plan are original preparation guidance. The three Java methods are intended for the contracts stated in this guide, not every possible interview variant.
