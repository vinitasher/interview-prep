# GEICO Coding Interview Preparation

## Contents

- [The short version](#the-short-version)
- [What the coding rounds look like](#what-the-coding-rounds-look-like)
- [How to read the evidence](#how-to-read-the-evidence)
- [Topic frequency](#topic-frequency)
- [Priority index](#priority-index)
- [Problems by topic](#problems-by-topic)
  - [A. Problems reported from GEICO live rounds](#a-problems-reported-from-geico-live-rounds)
  - [B. GEICO-tagged greedy and string problems](#b-geico-tagged-greedy-and-string-problems)
  - [C. Dynamic programming](#c-dynamic-programming)
  - [D. Grids and simulation](#d-grids-and-simulation)
  - [E. Arrays, intervals, hashing and heaps](#e-arrays-intervals-hashing-and-heaps)
  - [F. Design-style coding for a Staff loop](#f-design-style-coding-for-a-staff-loop)
- [How to run the round](#how-to-run-the-round)
- [Codility and CodeSignal screens](#codility-and-codesignal-screens)
- [Java patterns](#java-patterns)
- [7-day practice plan](#7-day-practice-plan)
- [Sources](#sources)

The coding questions GEICO candidates report, and the problems on GEICO's tagged list, with worked Java solutions, a short line to say for each, and spoken answers to the follow-up questions. Research checked November 11, 2026. Role: Staff Software Engineer, Digital Experience (R0065182), from your recruiter-screen notes.

------------------------------------------------------------------------

## The short version

- **Expect LeetCode mediums, not a practical build.** Staff and Senior candidates in 2025 and 2026 describe a coding screen, then a loop with one or two coding rounds, one or two system design rounds, and a behavioral or hiring-manager round. The coding is consistently called “LC medium” \[S1, S2, S4, S5\].
- **The coding may be on Codility or CodeSignal.** Two Senior candidates said the “LeetCode” rounds actually ran on Codility or CodeSignal \[S2, S3\]. That means hidden tests and performance tests, so edge cases and complexity count as much as the idea. See [the screen section](#codility-and-codesignal-screens).
- **Greedy and DP dominate.** Most of GEICO's tagged list is greedy, and a 2025 Senior candidate said rounds were mostly greedy and DP, with knapsack-style problems common \[S5, S9, S10\]. Sections B and C cover these.
- **Five problems have been named by real candidates.** Largest Palindromic Number (more than once), Valid Sudoku, Top K Frequent Words, “one edit away” including a move, and N unique integers summing to zero \[S7, S8\]. Do those first.
- **The hiring manager also codes.** In one reported loop, the hiring-manager round included a short coding exercise with a “make it random” follow-up \[S7\]. Be ready to code in any round.
- **Solutions are Java 21.** Every solution is commented step by step, so you can read the code aloud as you write it. All 27 compile and passed tests while this guide was written, including brute-force cross-checks on the trickier ones. The GEICO posting lists Java among its languages, so Java should be accepted, but confirm with the recruiter.
- **Ask the recruiter two things:** “Which platform is the coding round on, and is it with an engineer or an automated assessment?” and “How many coding rounds are in the loop?”

## What the coding rounds look like

| Stage                     | Format              | What to expect                                                                                                                                                                                      | Evidence                    |
|---------------------------|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| Recruiter screen          | 30 minutes          | Background, motivation, logistics. Your separate recruiter-screen guide covers this.                                                                                                                | Reported \[S1, S4, S7\]     |
| Hiring manager            | 45–60 minutes       | Job fit and behavioral. In some loops also a short coding exercise and some system design \[S7\]. One Staff candidate was rejected after only this round, with behavioral questions only \[S1\].    | Reported \[S1, S7\]         |
| Coding screen             | 60 minutes          | One or two medium problems, live with an engineer or on Codility, HackerRank or CodeSignal. Some interviewers give hints, others give none \[S8\].                                                  | Reported \[S2, S3, S4, S8\] |
| Coding rounds in the loop | 1–2 × 45–60 minutes | Medium problems, usually greedy, DP, strings and grids. One Senior loop had three LeetCode-style rounds \[S5\]; another had two \[S2, S7\].                                                         | Reported \[S2, S5, S7\]     |
| System design             | 1–2 × 60 minutes    | Reported prompts: autocomplete, a notification system, a video app, and a design “in a field unrelated to insurance” \[S2, S6, S8\]. Staff loops add architecture and mentoring discussions \[S4\]. | Reported                    |
| Behavioral                | 30–60 minutes       | STAR stories with pressure on concrete detail; mentoring and architecture at Staff level \[S4, S8\].                                                                                                | Reported                    |

Several candidates described slow responses and some were never contacted after the final round \[S1, S2, S4\]. Follow up politely after a week; it isn't a signal about how you did.

## How to read the evidence

| Label              | Meaning                                                                                                                                                                                                                                 |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Reported**       | A GEICO candidate named this problem in a review or write-up.                                                                                                                                                                           |
| **GEICO-tagged**   | On the GEICO company list that LeetCode-tag aggregators publish \[S9, S10\]. These come from candidates tagging problems after interviews, but the round and level aren't known. “Recent” means marked as asked in the last six months. |
| **Common pattern** | Not tied to GEICO, but standard at Staff level and close to the reported topics.                                                                                                                                                        |

**Priority:** P1 do these first, they're reported or at the top of the tagged list. P2 do these next. P3 quick warm-ups; read the solution once.

## Topic frequency

How the problems in this guide spread across topics. Greedy is the largest because it is most of GEICO's tagged list.

| Topic                                    | Problems |
|------------------------------------------|----------|
| Problems reported from GEICO live rounds | 5        |
| GEICO-tagged greedy and string problems  | 8        |
| Dynamic programming                      | 3        |
| Grids and simulation                     | 3        |
| Arrays, intervals, hashing and heaps     | 6        |
| Design-style coding for a Staff loop     | 2        |

## Priority index

| Priority | Problem                                                                                            | Topic                                    | Evidence                      |
|----------|----------------------------------------------------------------------------------------------------|------------------------------------------|-------------------------------|
| P1       | [Can one string become another with at most one edit (add, remove, replace or move)?](#can-one-string-become-another-with-at-most-one-edit-add-remove-replace-or-move) | Problems reported from GEICO live rounds | Reported                      |
| P1       | [Grid Game: two robots on a 2-row grid](#grid-game-two-robots-on-a-2-row-grid)                                              | Problems reported from GEICO live rounds | Reported (likely match)       |
| P1       | [Valid Sudoku](#valid-sudoku)                                                                          | Problems reported from GEICO live rounds | Reported                      |
| P1       | [Largest palindromic number](#largest-palindromic-number)                                                        | GEICO-tagged greedy and string problems  | Reported + GEICO-tagged       |
| P1       | [Maximum number of potholes that can be fixed](#maximum-number-of-potholes-that-can-be-fixed)                                        | GEICO-tagged greedy and string problems  | GEICO-tagged                  |
| P1       | [Cinema seat allocation](#cinema-seat-allocation)                                                                | GEICO-tagged greedy and string problems  | GEICO-tagged (recent)         |
| P1       | [Minimum food buckets to feed the hamsters](#minimum-food-buckets-to-feed-the-hamsters)                                           | GEICO-tagged greedy and string problems  | GEICO-tagged (recent)         |
| P1       | [Coin change (fewest coins)](#coin-change-fewest-coins)                                                              | Dynamic programming                      | GEICO-tagged + reported topic |
| P1       | [Best time to buy and sell stock with cooldown](#best-time-to-buy-and-sell-stock-with-cooldown)                                     | Dynamic programming                      | GEICO-tagged                  |
| P1       | [Merge intervals](#merge-intervals)                                                                        | Arrays, intervals, hashing and heaps     | GEICO-tagged                  |
| P2       | [Find N unique integers that sum to zero](#find-n-unique-integers-that-sum-to-zero)                                             | Problems reported from GEICO live rounds | Reported                      |
| P2       | [Top K frequent words](#top-k-frequent-words)                                                              | Problems reported from GEICO live rounds | Reported                      |
| P2       | [Steps to reduce a binary number to one](#steps-to-reduce-a-binary-number-to-one)                                          | GEICO-tagged greedy and string problems  | GEICO-tagged                  |
| P2       | [Longest happy string](#longest-happy-string)                                                                   | GEICO-tagged greedy and string problems  | GEICO-tagged                  |
| P2       | [Remove all occurrences of a substring](#remove-all-occurrences-of-a-substring)                                             | GEICO-tagged greedy and string problems  | GEICO-tagged                  |
| P2       | [Best time to buy and sell stock II](#best-time-to-buy-and-sell-stock-ii)                                                    | Dynamic programming                      | GEICO-tagged                  |
| P2       | [Spaces cleaned by a cleaning robot](#spaces-cleaned-by-a-cleaning-robot)                                                     | Grids and simulation                     | GEICO-tagged                  |
| P2       | [Path with maximum minimum value](#path-with-maximum-minimum-value)                                                       | Grids and simulation                     | GEICO-tagged                  |
| P2       | [Minimum moves to spread stones over a grid](#minimum-moves-to-spread-stones-over-a-grid)                                            | Grids and simulation                     | GEICO-tagged                  |
| P2       | [First missing positive](#first-missing-positive)                                                         | Arrays, intervals, hashing and heaps     | GEICO-tagged (the one Hard)   |
| P2       | [Autocomplete: trie with top-k suggestions and a minimum prefix length](#autocomplete-trie-with-top-k-suggestions-and-a-minimum-prefix-length)           | Design-style coding for a Staff loop     | Reported prompt               |
| P2       | [LRU cache](#lru-cache)                                                                                | Design-style coding for a Staff loop     | Common pattern                |
| P3       | [Integer to Roman](#integer-to-roman)                                                                       | GEICO-tagged greedy and string problems  | GEICO-tagged                  |
| P3       | [Find all duplicates in an array](#find-all-duplicates-in-an-array)                                                         | Arrays, intervals, hashing and heaps     | Reported (warm-up)            |
| P3       | [Rectangle overlap](#rectangle-overlap)                                                                       | Arrays, intervals, hashing and heaps     | Reported (warm-up)            |
| P3       | [Target indices after sorting](#target-indices-after-sorting)                                                          | Arrays, intervals, hashing and heaps     | Reported (warm-up)            |
| P3       | [Remove all adjacent duplicates in a string](#remove-all-adjacent-duplicates-in-a-string)                                            | Arrays, intervals, hashing and heaps     | GEICO-tagged (the one Easy)   |

## Problems by topic

### A. Problems reported from GEICO live rounds

These were named by candidates who went through GEICO loops, so practise them first. The two string and grid problems come from the same Senior Engineer loop in 2025 or 2026 \[S7\].

#### Can one string become another with at most one edit (add, remove, replace or move)?

_P1 · Reported_ No LeetCode equivalent

**Why GEICO might ask it:** This was the whole of Coding Round 2 in a reported 2025–26 GEICO Senior loop. The interviewer pushed on edge cases like `"abc" → "abca"` and `"abc" → "bca"` \[S7\]. It's the classic “one edit away” with a twist: a move counts as one edit.

**Approach:** If the lengths differ by more than one, the answer is no. If they differ by exactly one, walk both strings until the first mismatch and check that the rest of the longer string, skipping one character, equals the rest of the shorter one. If the lengths are equal, trim the common prefix and suffix. One differing position left means a replace. Otherwise the middle segment of `b` must be the middle of `a` rotated by one place, which is exactly what moving one character looks like.

**Complexity:** O(n) time and O(n) for the substrings (O(1) if you compare with index arithmetic).

> **Say it:** “First I'll pin down the edits. Add and remove change the length by one, replace and move keep it. So I branch on the length difference. For equal lengths I trim the matching prefix and suffix. What's left is either one replaced character, or a block where one character has moved from one end to the other, which is a rotation by one. Everything is a single linear pass.”

**Solution (Java 21):**

```java
class OneEditAway {
    // Reported GEICO round: can a become b with at most one add, remove, replace, or move?
    // Time O(n), space O(n) for the substrings.
    static boolean oneEdit(String a, String b) {
        if (a.equals(b)) return true;                      // zero edits
        int la = a.length(), lb = b.length();
        if (Math.abs(la - lb) > 1) return false;           // one edit changes length by at most 1

        // Lengths differ by one: it must be a single add (or a remove, read the other way).
        if (la != lb) {
            String shorter = la < lb ? a : b, longer = la < lb ? b : a;
            int i = 0;
            // Skip the matching prefix; i is where the extra character was inserted.
            while (i < shorter.length() && shorter.charAt(i) == longer.charAt(i)) i++;
            // Skip the inserted character in the longer string; everything after must match exactly.
            return shorter.substring(i).equals(longer.substring(i + 1));
        }

        // Same length: replace or move. Trim the common prefix and suffix.
        // Safe to loop without bounds checks: a != b, so a mismatch exists.
        int i = 0, j = la - 1;
        while (a.charAt(i) == b.charAt(i)) i++;            // first differing index
        while (a.charAt(j) == b.charAt(j)) j--;            // last differing index
        if (i == j) return true;                           // exactly one differing character: a replace

        // A move only changes the block between where the character left and where it landed,
        // and inside that block it looks like a rotation by one place in either direction.
        String x = a.substring(i, j + 1), y = b.substring(i, j + 1);
        String movedFirstToEnd = x.substring(1) + x.charAt(0);                              // moved right
        String movedLastToFront = x.charAt(x.length() - 1) + x.substring(0, x.length() - 1); // moved left
        return y.equals(movedFirstToEnd) || y.equals(movedLastToFront);
    }
}
```

**Follow-up questions and answers:**

Q: Why is trimming the common prefix and suffix safe for the move case?  
A move only changes the stretch between where the character left and where it landed; everything outside is identical, so trimming can't remove anything that matters. If trimming eats into that stretch because the characters happen to match, what remains is still a rotation by one of a shorter block, so the check still works. I also cross-checked it against a brute-force version that tries every possible single edit on a few thousand random strings.

Q: Is a swap of two adjacent characters one edit?  
Yes, under these rules. Swapping neighbours is the same as moving one of them one place, so `"abc" → "acb"` returns true. A swap of two characters that are far apart, like `"abc" → "cba"`, needs two moves, so it returns false. I'd confirm that with the interviewer because it's the kind of rule they're testing whether you ask about.

Q: How would you generalise to k edits?  
Then it becomes edit distance. Without the move operation it's Levenshtein distance: a DP table of prefix lengths, O(n·m), and if k is small I only need the band of width 2k+1 around the diagonal, so O(n·k). Adding moves turns it into a much harder problem, edit distance with block moves, so I'd ask whether a move really costs one or whether a move can be treated as a delete plus an add.

Q: What would you test?  
Equal strings, the empty string against one character, a pure insert at the start, middle and end, one replace, a move forward, a move backward, a move of a character that equals its neighbours like `"aab" → "aba"`, a far swap that should fail, and a length difference of two.

#### Find N unique integers that sum to zero

_P2 · Reported_ [LeetCode 1304](https://leetcode.com/problems/find-n-unique-integers-sum-up-to-zero/)

**Why GEICO might ask it:** This was the coding exercise in the hiring-manager round of the same reported loop. The follow-up was how to make the output look more random \[S7\]. Easy problems in a manager round are about clarity and the follow-up, not the trick.

**Approach:** Write pairs `i, -i` for i from 1 to n/2. If n is odd, the remaining slot is zero. For the random version, pick distinct random magnitudes, add each with its negative, add zero if n is odd, and shuffle.

**Complexity:** O(n) time and space for both versions.

> **Say it:** “Pairs that cancel are the simplest proof the sum is zero. Each pair is i and minus i, so values are distinct, and if n is odd I add a single zero. For the random follow-up I keep the same idea, which keeps the proof, but choose the magnitudes randomly from a set so they stay distinct, then shuffle so the pairs aren't next to each other.”

**Solution (Java 21):**

```java
import java.util.*;

class SumZero {
    // LeetCode 1304 (reported in a GEICO hiring-manager round). Pairs of +i and -i, plus 0 if n is odd.
    // Time O(n), space O(n).
    static int[] sumZero(int n) {
        int[] out = new int[n];                     // Java zero-fills new arrays
        int idx = 0;
        for (int i = 1; i <= n / 2; i++) {
            out[idx++] = i;                         // each pair cancels to 0 ...
            out[idx++] = -i;                        // ... and i grows, so values stay distinct
        }
        // If n is odd, the last slot was never written and is already 0.
        return out;
    }

    // Follow-up: "make it look random". Random distinct non-zero magnitudes, mirrored, then shuffled.
    static int[] randomSumZero(int n, Random rnd) {   // Random is injected so tests can fix the seed
        Set<Integer> used = new HashSet<>();          // magnitudes already chosen (keeps values distinct)
        List<Integer> out = new ArrayList<>(n);
        while (out.size() < n - n % 2) {              // fill the even part with +v / -v pairs
            int v = 1 + rnd.nextInt(1_000_000);       // random magnitude, never 0
            if (used.add(v)) { out.add(v); out.add(-v); }   // add() is false for a repeat: just try again
        }
        if (n % 2 == 1) out.add(0);                   // odd n needs one 0 to keep the sum at zero
        Collections.shuffle(out, rnd);                // hide the pairing
        return out.stream().mapToInt(Integer::intValue).toArray();
    }
}
```

**Follow-up questions and answers:**

Q: Can you make it random without the pairs being obvious?  
Yes. Pick n − 1 distinct random values, then set the last one to minus their sum. If that last value collides with one already chosen, or is out of range, reroll one value and try again. Collisions are rare when the range is large, so the expected number of retries is about one. I'd use a long for the sum so it can't overflow.

Q: What about overflow?  
With the pair approach the values are at most n/2, so there's no risk. In the random version the sum of n − 1 values could exceed an int, so I'd bound the range to about Integer.MAX_VALUE divided by n, or compute the sum in a long and reject when it doesn't fit.

Q: How would you test a function whose output is random?  
I test properties rather than exact values: length is n, all values distinct, sum is zero. I inject the Random with a fixed seed so a failure can be reproduced, and run a few thousand seeds in a property test.

#### Grid Game: two robots on a 2-row grid

_P1 · Reported_  (likely match)[LeetCode 2017](https://leetcode.com/problems/grid-game/)

**Why GEICO might ask it:** Coding Round 1 in the reported Senior loop was described as reducing “a 2-row movement grid problem to a single decision point” \[S7\]. That's the signature of Grid Game, where the first robot's whole path is decided by the one column where it drops down. The write-up didn't name the problem, so treat this as the most likely match.

**Approach:** Robot 1 goes right along the top, drops down at some column, then goes right along the bottom, collecting everything on its path. Robot 2 then gets either the top row to the right of that column or the bottom row to the left of it, and takes the larger. So for each drop column, compute `max(topSuffix, bottomPrefix)` with running sums and take the minimum over all columns.

**Complexity:** O(n) time, O(1) space.

> **Say it:** “Robot 1's path is fully determined by the column where it moves down, so instead of searching paths I loop over that one decision. After robot 1 passes, robot 2 can only collect the top row to the right or the bottom row to the left; it can't get both. So the answer for a given column is the larger of those two sums, and robot 1 picks the column that makes that smallest. Prefix sums make each column O(1).”

**Solution (Java 21):**

```java
class GridGame {
    // LeetCode 2017. Robot 1 picks one column to go down; robot 2 then takes the better leftover row.
    // Time O(n), space O(1).
    static long gridGame(int[][] grid) {
        int n = grid[0].length;
        long top = 0, bottom = 0;                        // long: row sums can exceed int range
        for (int v : grid[0]) top += v;                  // start: the whole top row is "remaining"
        long best = Long.MAX_VALUE;
        // Try every column where robot 1 could drop from the top row to the bottom row.
        for (int col = 0; col < n; col++) {
            top -= grid[0][col];                         // top-row suffix to the RIGHT of col (robot 1 took up to col)
            // Robot 2 takes either the top suffix or the bottom prefix, whichever is bigger.
            // Robot 1 wants the column that makes robot 2's best option smallest.
            best = Math.min(best, Math.max(top, bottom));
            bottom += grid[1][col];                      // bottom-row prefix to the LEFT of the next column
        }
        return best;
    }
}
```

**Follow-up questions and answers:**

Q: Why isn't it just “robot 1 maximises its own score”?  
Because the goal is to minimise what robot 2 gets, and those aren't the same. Take `[[1,1,10],[10,1,1]]`. Robot 1 collects the most, 13, by dropping at the first or last column, but either way it leaves 11 for robot 2. Dropping in the middle gives robot 1 only 4, yet leaves robot 2 just 10, which is the correct answer.

Q: Why use long?  
The grid can have 50,000 columns with values up to 100,000, so a row sum reaches 5 × 10⁹, which overflows an int. I'd say that out loud while declaring the variables; it's an easy point to earn.

Q: What if the grid had more than two rows?  
Then a single decision point no longer exists. Robot 1's path is a monotone path through the grid, and robot 2's best response is itself a DP. Brute force over robot 1's paths is exponential, so I'd ask whether we're minimising robot 2's score or maximising the total, because maximising the sum of two non-overlapping paths is a known 3D DP (the cherry-pickup pattern), while the min-max version is much harder.

#### Valid Sudoku

_P1 · Reported_ [LeetCode 36](https://leetcode.com/problems/valid-sudoku/)

**Why GEICO might ask it:** A candidate reported Valid Sudoku and said it was harder than they expected \[S8\]. It's also on the GEICO-tagged list \[S9, S10\]. It looks easy; the box index is where people slip.

**Approach:** One pass over the 81 cells. Keep three 9×9 boolean tables for rows, columns and boxes. The box index is `(r / 3) * 3 + c / 3`. A digit already marked in any of its three tables means the board is invalid.

**Complexity:** O(81) time and space, which is O(1) for a fixed board; O(n²) for an n×n board.

> **Say it:** “Each filled cell belongs to one row, one column and one 3×3 box, and the rule is that a digit appears at most once in each. So I keep three tables of seen digits and check all three before marking. The only formula to get right is the box number, row divided by three times three, plus column divided by three.”

**Solution (Java 21):**

```java
class ValidSudoku {
    // LeetCode 36. One pass, three sets of seen flags: rows, columns, boxes.
    // Time O(81), space O(243): constant for a 9x9 board.
    static boolean isValid(char[][] board) {
        // row[r][d] = digit d+1 already seen in row r; same idea for columns and 3x3 boxes.
        boolean[][] row = new boolean[9][9], col = new boolean[9][9], box = new boolean[9][9];
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                char ch = board[r][c];
                if (ch == '.') continue;                      // empty cell: nothing to check
                int d = ch - '1';                             // '1'..'9' -> index 0..8
                int b = (r / 3) * 3 + c / 3;                  // box number 0..8, left to right, top to bottom
                if (row[r][d] || col[c][d] || box[b][d]) return false;   // duplicate in row, column or box
                row[r][d] = col[c][d] = box[b][d] = true;     // mark as seen in all three
            }
        }
        return true;
    }
}
```

**Follow-up questions and answers:**

Q: Can you do it with less memory?  
Use one int bitmask per row, column and box instead of boolean arrays: 27 ints, and the check is `(mask & bit) != 0`. It's the same complexity but it's compact and fast. The other trick is one HashSet of strings like “5 in row 3”, which is easy to read but slower.

Q: Does valid mean solvable?  
No. This only checks that the filled cells don't break a rule. A board can pass and still have no solution. Solving would be backtracking: pick the empty cell with the fewest legal digits, try each, undo on failure. I'd mention that difference before coding so the interviewer knows I read the question.

Q: How would you test it?  
An empty board is valid. Then one duplicate per rule type: same row, same column, and same box but different row and column, which is the case that catches a wrong box formula. And a digit outside 1–9 if the input isn't trusted.

#### Top K frequent words

_P2 · Reported_ [LeetCode 692](https://leetcode.com/problems/top-k-frequent-words/)

**Why GEICO might ask it:** Listed among questions from GEICO candidate reports \[S8\]. It's a good test of writing a comparator correctly under pressure, and it has an obvious production follow-up.

**Approach:** Count with a HashMap. Keep a min-heap of size k ordered so the worst word is on top: lowest count, and on a tie the alphabetically later word. Push every word, pop when the heap grows past k, then sort the k survivors best first.

**Complexity:** O(n log k) time, O(n) space for the counts.

> **Say it:** “Counting is a hash map. For the top k I don't sort everything; I keep a heap of size k whose top is the word I'd evict first. The tie-break matters: equal counts are ordered alphabetically, so in the eviction heap the alphabetically later word is the worse one. I define one comparator for ‘better’ and reverse it for the heap so the two can't disagree.”

**Solution (Java 21):**

```java
import java.util.*;

class TopKWords {
    // LeetCode 692. Count, keep a min-heap of size k whose "smallest" is the word to evict.
    // Time O(n log k), space O(n) for the counts.
    static List<String> topKFrequent(String[] words, int k) {
        // 1. Count each word.
        Map<String, Integer> count = new HashMap<>();
        for (String w : words) count.merge(w, 1, Integer::sum);

        // 2. One comparator for "better": higher count first, then alphabetical on ties.
        Comparator<String> better = Comparator.<String>comparingInt(count::get).reversed()
                .thenComparing(Comparator.naturalOrder());
        // The heap uses the reverse, so the WORST of the current top k sits on top and is evicted first.
        PriorityQueue<String> heap = new PriorityQueue<>(better.reversed());
        for (String w : count.keySet()) {
            heap.add(w);
            if (heap.size() > k) heap.poll();          // keep only the best k
        }

        // 3. The heap isn't in output order; sort the k survivors best first.
        List<String> out = new ArrayList<>(heap);
        out.sort(better);
        return out;
    }
}
```

**Follow-up questions and answers:**

Q: What if the words come from a stream that never ends?  
I can't keep exact counts for every word forever. For an approximate top k I'd use a Count-Min Sketch for the counts plus a small heap of candidates, or the Space-Saving algorithm, which keeps k counters and has known error bounds. If the question is “top k in the last hour”, I'd bucket counts by minute and subtract buckets as they fall out of the window.

Q: Is there an O(n) approach?  
Bucket sort by count: counts range from 1 to n, so I put words in a list per count and walk from the highest count down, sorting each bucket alphabetically. That's O(n) plus the cost of sorting ties. Quickselect also gives average O(n) for the unsorted top k.

Q: How would this run across many machines?  
Map-reduce: each machine counts its shard, then I merge the counts by word, hash-partitioned so each word lands on one reducer, and each reducer returns its local top k. A final step merges those small lists. Taking a local top k before merging the counts is wrong, because a word can be moderately common everywhere and still be the global winner.

### B. GEICO-tagged greedy and string problems

Most of GEICO's company-tagged list is greedy, and a 2025 Senior candidate said the coding rounds were mostly greedy and DP \[S5, S9, S10\]. The trick in each is to say why the greedy choice is safe before you code it.

#### Largest palindromic number

_P1 · Reported_  + GEICO-tagged[LeetCode 2384](https://leetcode.com/problems/largest-palindromic-number/)

**Why GEICO might ask it:** Named in more than one GEICO candidate account and at the top of the GEICO-tagged list \[S8, S10\]. It's the single most frequently cited GEICO problem.

**Approach:** Count the digits. Build the left half greedily from 9 down to 0, using `count / 2` of each digit, but don't add zeros while the left half is still empty, or the number would start with zero. The middle is the largest digit that has one left over. Answer is left + middle + reversed left. If everything was zeros, the answer is “0”.

**Complexity:** O(n) time; the output is at most n characters.

> **Say it:** “A palindrome is a left half, an optional middle digit, and the mirror of the left half. To make the number as large as possible I want it as long as possible and with big digits first, so I fill the left half from 9 down. The one trap is leading zeros: zeros only go in the left half if some bigger digit is already there. Then the middle is the largest digit with an odd one left.”

**Solution (Java 21):**

```java
class LargestPalindromic {
    // LeetCode 2384. Build the left half greedily from 9 down to 0, then mirror it.
    // Time O(n), space O(n) for the output string.
    static String largestPalindromic(String num) {
        // Count how many times each digit 0-9 appears.
        int[] count = new int[10];
        for (char ch : num.toCharArray()) count[ch - '0']++;

        // Left half: use pairs of each digit, biggest digits first so the number is as large as possible.
        StringBuilder left = new StringBuilder();
        for (int d = 9; d >= 0; d--) {
            // Zeros may only be used once a non-zero digit is already at the front (no leading zeros).
            if (d == 0 && left.isEmpty()) break;
            left.append(String.valueOf(d).repeat(count[d] / 2));   // one of each pair goes on the left
            count[d] %= 2;                                         // 0 or 1 left over: a middle candidate
        }

        // Middle: the largest digit that still has one copy left (optional).
        String middle = "";
        for (int d = 9; d >= 0; d--) {
            if (count[d] > 0) { middle = String.valueOf(d); break; }
        }

        // Answer = left + middle + mirror of left. All zeros gives left = "" and middle = "0" -> "0".
        String half = left.toString();
        return half + middle + left.reverse();
    }
}
```

**Follow-up questions and answers:**

Q: What are the edge cases?  
All zeros like `"0000"` must return `"0"`, not an empty string or `"00"`. Zeros plus one other digit, like `"00009"`, returns `"9"`. Zeros with a pair of a bigger digit, like `"0011"`, returns `"1001"`, so zeros are allowed once the left half isn't empty.

Q: Why is the greedy choice right?  
For two numbers with no leading zeros, the longer one is larger, so I first maximise length by using every pair. Among numbers of the same length, the one with the larger first digit wins, and filling from 9 down gives the largest possible digit at each position from left to right. The middle digit only affects one position, so taking the largest leftover is also optimal.

Q: Why return a String?  
The input can be 10⁵ digits long, so the answer doesn't fit in any numeric type. I'd mention that before writing the signature.

#### Maximum number of potholes that can be fixed

_P1 · GEICO tagged_ [LeetCode 3119](https://leetcode.com/problems/maximum-number-of-potholes-that-can-be-fixed/)

**Why GEICO might ask it:** Ranked at the top of the GEICO-tagged list alongside the palindrome problem \[S10\]. It's a premium LeetCode problem, so many candidates haven't seen it. It also has a natural insurance and claims flavour.

**Approach:** Split the road into runs of consecutive potholes. Fixing `k` potholes from one run costs `k + 1`, so each run has a fixed overhead of 1. Fix the longest runs first, because that spends the fewest overhead units per pothole. When the budget can't cover a whole run, fix `budget − 1` potholes from it and stop.

**Complexity:** O(n log n) with a sort; O(n) with a counting sort on run length, since lengths are at most n.

> **Say it:** “Each repair costs one unit of overhead plus one per pothole. So to fix the most potholes I want to pay the overhead as few times as possible, which means doing the longest runs first. A partial repair of a run is allowed, it just costs its length plus one, so when I can't afford a full run I spend what's left minus one on it.”

**Solution (Java 21):**

```java
import java.util.*;

class Potholes {
    // LeetCode 3119. Fixing a run of n potholes costs n + 1, so fix the longest runs first.
    // Time O(n log n) for the sort (O(n) with a counting sort), space O(n).
    static int maxPotholes(String road, int budget) {
        // 1. Split the road into runs of consecutive potholes ('x').
        List<Integer> runs = new ArrayList<>();
        int run = 0;
        for (char ch : road.toCharArray()) {
            if (ch == 'x') run++;                               // still inside a run
            else if (run > 0) { runs.add(run); run = 0; }       // a run just ended
        }
        if (run > 0) runs.add(run);                             // a run that reaches the end of the road

        // 2. Longest runs first: each run carries a fixed overhead of 1, so pay it as few times as possible.
        runs.sort(Comparator.reverseOrder());

        int fixed = 0;
        for (int len : runs) {
            if (budget <= 1) break;                       // 1 unit only pays the overhead: fixes nothing
            int take = Math.min(len, budget - 1);         // whole run, or as much as the budget allows
            fixed += take;
            budget -= take + 1;                           // cost = potholes fixed + 1 overhead
        }
        return fixed;
    }
}
```

**Follow-up questions and answers:**

Q: Can partial repairs ever beat doing longest runs first?  
No. Any plan that fixes t potholes across r runs costs t + r. Going longest first, every time I start a new run I either take the whole run or use up the budget, so I fix the most potholes for each overhead unit I pay. Swapping any repair to a shorter run can only add overhead.

Q: How do you get to O(n)?  
Run lengths are between 1 and n, so I count how many runs have each length in an array and walk it from n down. That replaces the sort with a linear pass.

Q: What if repair costs varied by location?  
Then it isn't greedy anymore. If each run had its own overhead, choosing runs becomes a knapsack: budget is the capacity, a run is an item you can take partially but only after paying its overhead. With a small budget I'd do a DP over budget; otherwise I'd ask what approximation is acceptable.

#### Cinema seat allocation

_P1 · GEICO tagged_  (recent)[LeetCode 1386](https://leetcode.com/problems/cinema-seat-allocation/)

**Why GEICO might ask it:** One of two GEICO-tagged problems marked as asked in the last six months \[S9\]. It tests whether you notice that n can be a billion and you can't loop over rows.

**Approach:** Only rows with a reservation need work; every other row seats two groups. For each reserved row, build a 10-bit mask of taken seats. Two groups fit if seats 2–5 and 6–9 are both free. Otherwise one fits if 2–5, 6–9 or 4–7 is free. Seats 1 and 10 never block a group.

**Complexity:** O(r) time and space, where r is the number of reservations, independent of n.

> **Say it:** “n can be 10⁹, so I can't touch every row. Rows without reservations always give two groups, so I count those arithmetically and only look at rows that appear in the reservation list. For each one a bitmask of taken seats lets me test the three possible four-seat blocks with a single AND each.”

**Solution (Java 21):**

```java
import java.util.*;

class CinemaSeats {
    // LeetCode 1386. Only rows with a reservation need checking; every other row seats two groups.
    // Time O(r), space O(r), where r = number of reservations (independent of n).

    // Bit i of a row's mask is set when seat i is taken. These masks cover the three possible
    // four-seat blocks that don't cross an aisle (aisles are after seats 3 and 7).
    private static final int LEFT = 0b0000111100;     // seats 2-5
    private static final int MIDDLE = 0b0011110000;   // seats 4-7
    private static final int RIGHT = 0b1111000000;    // seats 6-9

    static long maxGroups(int n, int[][] reserved) {
        // Build one bitmask per reserved row: row number -> taken seats.
        Map<Integer, Integer> rows = new HashMap<>();
        for (int[] r : reserved) {
            if (r[1] >= 2 && r[1] <= 9) rows.merge(r[0], 1 << r[1], (a, b) -> a | b);   // OR the seat in
            else rows.putIfAbsent(r[0], 0);               // seats 1 and 10 block nothing, but the row is "seen"
        }

        // Rows with no reservations always fit two groups. Use long: n can be 10^9.
        long groups = 2L * (n - rows.size());

        // Check each reserved row with one AND per block.
        for (int mask : rows.values()) {
            boolean left = (mask & LEFT) == 0, right = (mask & RIGHT) == 0;
            if (left && right) groups += 2;                                          // both outer blocks free
            else if (left || right || (mask & MIDDLE) == 0) groups += 1;             // any single block free
        }
        return groups;
    }
}
```

**Follow-up questions and answers:**

Q: Why is it at most two groups per row?  
Ten seats with an aisle after seats 3 and 7 leaves only three valid four-seat blocks: 2–5, 4–7 and 6–9. The middle block overlaps both of the others, so the best possible is the two outer blocks together.

Q: Why use long for the answer?  
Two groups times 10⁹ rows is 2 × 10⁹, which is just under the int limit, but one more seat per row and it wouldn't be. I use long so the code is safe if the constraints change, and I say so.

Q: How would this change if seats were booked live?  
I'd keep the bitmask per row in a map and update the count incrementally: when a seat is booked, recompute that row's groups before and after and adjust the total by the difference. That makes each booking O(1). With concurrent bookings I'd make the row the unit of locking, or use compare-and-set on the row's mask.

#### Steps to reduce a binary number to one

_P2 · GEICO tagged_ [LeetCode 1404](https://leetcode.com/problems/number-of-steps-to-reduce-a-number-in-binary-representation-to-one/)

**Why GEICO might ask it:** High on the GEICO-tagged list \[S10\]. The input is up to 500 bits, so the point is to simulate the arithmetic without converting to a number.

**Approach:** Walk from the last bit towards the first with a carry. If the current bit plus carry is 1, the number is odd: add one (which creates a carry) and halve, two steps. If it's 0 or 2, it's even: one halving step, and the carry stays as it was. At the end, a leftover carry turns the leading 1 into 10, which needs one more halving.

**Complexity:** O(n) time, O(1) space.

> **Say it:** “Halving is dropping the last bit, and adding one to an odd number turns trailing ones into zeros with a carry. So I walk from the right and only track the carry. An odd position costs two steps and sets the carry; an even one costs one. The carry never goes back to zero once it's set, which is why one variable is enough.”

**Solution (Java 21):**

```java
class BinaryStepsToOne {
    // LeetCode 1404. Walk from the least significant bit, carrying the +1 from odd numbers.
    // Time O(n), space O(1). No number conversion: the input can be 500 bits long.
    static int numSteps(String s) {
        int steps = 0, carry = 0;
        // Process every bit except the leading 1, from right to left.
        for (int i = s.length() - 1; i > 0; i--) {
            int bit = (s.charAt(i) - '0') + carry;   // current last bit after earlier carries
            if (bit == 1) {          // odd: add 1 (this creates a carry), then divide by 2 -> 2 steps
                steps += 2;
                carry = 1;
            } else {                 // even (0, or 1 + carry = 2): just divide by 2 -> 1 step
                steps += 1;          // carry stays as it was (once 1, it stays 1)
            }
        }
        // A leftover carry turns the leading 1 into "10", which needs one more halving.
        return steps + carry;
    }
}
```

**Follow-up questions and answers:**

Q: Why can't you just parse the number?  
The string can be 500 bits long, far past a long. BigInteger would work, but each add and shift is O(n), so the whole thing becomes O(n²). The carry walk is O(n) and uses no extra space.

Q: How did you check it?  
I compared it with a BigInteger simulation on 500 random numbers up to 2²⁰, plus the edge cases `"1"` (zero steps), `"10"` (one step) and all ones.

#### Minimum food buckets to feed the hamsters

_P1 · GEICO tagged_  (recent)[LeetCode 2086](https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/)

**Why GEICO might ask it:** The other GEICO-tagged problem marked as asked in the last six months \[S9\]. Same shape as placing coverage to serve customers with the fewest resources.

**Approach:** Go left to right. A hamster already fed by a bucket on its left is skipped. Otherwise put a bucket on its right if that cell is empty, because a bucket there can also feed the next hamster. If the right is blocked, use the left. If both are blocked, return −1.

**Complexity:** O(n) time, O(n) for the char array (O(1) extra if you may mutate the input).

> **Say it:** “When I reach an unfed hamster, its left neighbour has already been decided. A bucket on the right covers this hamster and possibly the next one, while a bucket on the left can only ever help this one, so the right is never worse. I only fall back to the left when the right is a hamster or the edge.”

**Solution (Java 21):**

```java
class FoodBuckets {
    // LeetCode 2086. Greedy: prefer the spot to the right, because it can also feed the next hamster.
    // Time O(n), space O(n) for the char array copy.
    static int minBuckets(String hamsters) {
        char[] s = hamsters.toCharArray();       // mutable copy so we can mark buckets with 'B'
        int n = s.length, buckets = 0;
        for (int i = 0; i < n; i++) {
            if (s[i] != 'H') continue;                         // only hamsters need feeding
            if (i > 0 && s[i - 1] == 'B') continue;            // already fed by a bucket on its left
            if (i + 1 < n && s[i + 1] == '.') {                // best choice: right side (may feed i + 2 too)
                s[i + 1] = 'B'; buckets++;
            } else if (i > 0 && s[i - 1] == '.') {             // fallback: left side
                s[i - 1] = 'B'; buckets++;
            } else {
                return -1;                                      // boxed in by hamsters or edges: impossible
            }
        }
        return buckets;
    }
}
```

**Follow-up questions and answers:**

Q: Prove the right-first choice.  
Exchange argument: take any optimal answer that feeds hamster i from the left when the right cell was free. A bucket at i − 1 can only feed i − 2 and i, and i − 2 is already fed by the time we reach i. So moving that bucket to i + 1 still feeds i, loses nothing, and might also feed i + 2. The count never goes up, so the greedy is as good as an optimal answer.

Q: What if a bucket could feed hamsters two cells away?  
Then it's interval covering: each hamster needs a bucket in the window \[i − 2, i + 2\]. The same greedy works: for the leftmost unfed hamster, put the bucket as far right in its window as possible on an empty cell, then skip everything it covers.

#### Longest happy string

_P2 · GEICO tagged_ [LeetCode 1405](https://leetcode.com/problems/longest-happy-string/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S9, S10\]. It's the same idea as spreading out tasks so no type runs three times in a row, which comes up in scheduling questions.

**Approach:** Max-heap of (count, letter). Take the most plentiful letter unless the last two characters are already that letter; in that case take the second most plentiful once and put the first back. Stop when the only remaining letter would make three in a row.

**Complexity:** O(a + b + c) heap operations on a heap of size at most 3, so linear.

> **Say it:** “I always want to spend the letter I have the most of, because it's the one that's hardest to place later. The only rule is no three in a row, so when the top letter would break it I use the next one once as a separator and try again. If there's no separator left, the string can't get longer.”

**Solution (Java 21):**

```java
import java.util.*;

class HappyString {
    // LeetCode 1405. Always use the most plentiful letter unless it would make three in a row.
    // Time O(a + b + c) (heap never holds more than 3 entries), space O(a + b + c) for the output.
    static String longestDiverseString(int a, int b, int c) {
        // Max-heap of {remaining count, letter}, largest count on top.
        PriorityQueue<int[]> heap = new PriorityQueue<>((x, y) -> y[0] - x[0]);
        if (a > 0) heap.add(new int[]{a, 'a'});
        if (b > 0) heap.add(new int[]{b, 'b'});
        if (c > 0) heap.add(new int[]{c, 'c'});

        StringBuilder out = new StringBuilder();
        while (!heap.isEmpty()) {
            int[] first = heap.poll();                       // the most plentiful letter
            int len = out.length();
            // Would adding it make three of the same letter in a row?
            boolean wouldTriple = len >= 2 && out.charAt(len - 1) == first[1] && out.charAt(len - 2) == first[1];
            if (!wouldTriple) {
                out.append((char) first[1]);                 // safe: use it
                if (--first[0] > 0) heap.add(first);         // put it back if any are left
                continue;
            }
            // Not safe: use the second most plentiful letter once as a separator.
            if (heap.isEmpty()) break;                       // no separator left: string can't grow
            int[] second = heap.poll();
            out.append((char) second[1]);
            if (--second[0] > 0) heap.add(second);
            heap.add(first);                                 // the first letter is still waiting
        }
        return out.toString();
    }
}
```

**Follow-up questions and answers:**

Q: How do you know the result is the longest possible?  
Spending the largest count first keeps the counts as balanced as possible, so separators are available for as long as possible. The string only stops when one letter is left and it already appears twice at the end, and no arrangement could place that letter again without a separator.

Q: How would you generalise to “no letter more than k times in a row”?  
Same greedy, but check the last k characters instead of two. For the related “same letters at least k apart” problem (Rearrange String k Distance Apart), I'd pop the top letter, place it, and park it in a queue for k steps before it can return to the heap.

#### Remove all occurrences of a substring

_P2 · GEICO tagged_ [LeetCode 1910](https://leetcode.com/problems/remove-all-occurrences-of-a-substring/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S9, S10\]. The follow-up to a faster version is what separates levels.

**Approach:** Use a StringBuilder as a stack. Append each character and, if the tail now equals `part`, cut it off. This handles removals that create new matches, like `"daabcbaabcbc"`. For the follow-up, run KMP over the stack and remember the matched length at each stack position, so popping a match restores the state in O(1).

**Complexity:** O(n·m) for the simple version; O(n + m) with KMP.

> **Say it:** “Removing a match can glue two pieces together into a new match, so a one-pass replace isn't enough. A stack fixes that: after each character I check whether the top of the stack ends with the part. For a faster version, I store the KMP match length with each stacked character, so after I pop a match I already know how much of the pattern is matched underneath.”

**Solution (Java 21):**

```java
class RemoveOccurrences {
    // LeetCode 1910. Use the builder as a stack; check the tail after every character.
    // Time O(n * m), space O(n).
    static String removeOccurrences(String s, String part) {
        StringBuilder sb = new StringBuilder();      // acts as a stack of kept characters
        int m = part.length();
        for (char ch : s.toCharArray()) {
            sb.append(ch);                           // push
            int n = sb.length();
            // If the top of the stack now ends with part, pop the whole match.
            // This also catches matches created by an earlier removal gluing pieces together.
            if (n >= m && sb.substring(n - m).equals(part)) sb.setLength(n - m);
        }
        return sb.toString();
    }

    // Follow-up: O(n + m) with KMP. Remember the matched length at every position of the stack.
    static String removeOccurrencesKmp(String s, String part) {
        int m = part.length();

        // KMP failure table: fail[i] = length of the longest proper prefix of part[0..i]
        // that is also a suffix of it. Lets us fall back without re-scanning.
        int[] fail = new int[m];
        for (int i = 1, k = 0; i < m; i++) {
            while (k > 0 && part.charAt(i) != part.charAt(k)) k = fail[k - 1];
            if (part.charAt(i) == part.charAt(k)) k++;
            fail[i] = k;
        }

        char[] stack = new char[s.length()];
        int[] matched = new int[s.length() + 1];   // matched[top] = how much of part is matched at that stack height
        int top = 0;
        for (char ch : s.toCharArray()) {
            int k = matched[top];                  // match length before pushing this character
            while (k > 0 && ch != part.charAt(k)) k = fail[k - 1];   // standard KMP fallback
            if (ch == part.charAt(k)) k++;
            stack[top++] = ch;                     // push the character
            matched[top] = k;                      // and remember the match length at the new height
            if (k == m) top -= m;                  // full match: pop it; matched[top] is still valid below
        }
        return new String(stack, 0, top);
    }
}
```

**Follow-up questions and answers:**

Q: Why not `s.replace` in a loop?  
It works, but each pass is O(n) and you can need O(n / m) passes, so it's O(n² / m) and it builds a new string every time. The stack is a single pass.

Q: How does the KMP version restore state after a pop?  
I keep an array where entry i is how many characters of the pattern were matched after the first i stacked characters. When a full match is popped, the stack shrinks by m and that array already holds the match length for the new top. I checked it against the simple version on 2,000 random strings.

Q: Related: Remove All Adjacent Duplicates (LeetCode 1047)  
The same stack idea with a part of length two made of equal characters. It's the one easy problem on the GEICO-tagged list, so it's worth a two-minute drill; it's in section E.

#### Integer to Roman

_P3 · GEICO tagged_ [LeetCode 12](https://leetcode.com/problems/integer-to-roman/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S9, S10\]. Low difficulty, but a good warm-up on a Codility screen where hidden tests check every edge.

**Approach:** A table of the 13 values from 1000 down to 1, including the six subtractive pairs (900, 400, 90, 40, 9, 4). Greedily take the largest value that fits.

**Complexity:** O(1): the output is at most 15 characters for 1–3999.

> **Say it:** “Putting CM, CD, XC, XL, IX and IV straight into the table means I never need special cases for subtraction; the greedy just works. I'll validate the range, because Roman numerals stop at 3999.”

**Solution (Java 21):**

```java
class IntegerToRoman {
    // LeetCode 12. Greedy over a table that already includes the subtractive pairs.
    // Time O(1): output is at most 15 characters for 1..3999.

    // Values from largest to smallest, including 900 (CM), 400 (CD), 90 (XC), 40 (XL), 9 (IX), 4 (IV),
    // so subtraction never needs special-case code.
    private static final int[] VALUES = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    private static final String[] SYMBOLS = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};

    static String intToRoman(int num) {
        // Roman numerals only cover 1..3999; reject anything else up front.
        if (num < 1 || num > 3999) throw new IllegalArgumentException("1..3999 only: " + num);
        StringBuilder out = new StringBuilder();
        for (int i = 0; i < VALUES.length; i++) {
            // Take the largest value that still fits, as many times as it fits.
            while (num >= VALUES[i]) { out.append(SYMBOLS[i]); num -= VALUES[i]; }
        }
        return out.toString();
    }
}
```

**Follow-up questions and answers:**

Q: Roman to integer?  
Scan left to right and add each symbol's value, but subtract it instead if the next symbol is larger. Or scan right to left and subtract when a symbol is smaller than the one after it.

### C. Dynamic programming

A 2025 Senior candidate called out knapsack-style DP as common \[S5\]. Coin Change is the knapsack you're most likely to see; the stock problems test whether you can name your states.

#### Coin change (fewest coins)

_P1 · GEICO tagged_  + reported topic[LeetCode 322](https://leetcode.com/problems/coin-change/)

**Why GEICO might ask it:** On the GEICO-tagged list, and the clearest example of the “knapsack” questions a 2025 Senior candidate said were common \[S5, S10\].

**Approach:** `dp[x]` is the fewest coins that make x. Start with `dp[0] = 0` and everything else as “infinity” (amount + 1, which can't overflow). For each x, try every coin c ≤ x: `dp[x] = min(dp[x], dp[x − c] + 1)`. Unreachable amounts stay at infinity and return −1.

**Complexity:** O(amount × coins) time, O(amount) space.

> **Say it:** “Greedy fails here, for example with coins 1, 3 and 4 and amount 6, greedy takes 4+1+1 but 3+3 is better. So I build up from smaller amounts: the best way to make x is one coin plus the best way to make what's left. I use amount plus one as infinity so adding one never overflows.”

**Solution (Java 21):**

```java
import java.util.*;

class CoinChange {
    // LeetCode 322. dp[x] = fewest coins that make amount x.
    // Time O(amount * coins), space O(amount).
    static int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);                      // "infinity": more coins than could ever be needed,
                                                          // and adding 1 to it can't overflow
        dp[0] = 0;                                        // zero coins make amount 0
        for (int x = 1; x <= amount; x++) {
            for (int c : coins) {
                // Use coin c last: the best for x is 1 coin plus the best for x - c.
                if (c <= x) dp[x] = Math.min(dp[x], dp[x - c] + 1);
            }
        }
        return dp[amount] > amount ? -1 : dp[amount];     // still "infinity" means unreachable
    }

    // Follow-up (LeetCode 518): number of ways. Coins in the outer loop so each combination counts once.
    static long ways(int[] coins, int amount) {
        long[] dp = new long[amount + 1];                 // dp[x] = number of ways to make x
        dp[0] = 1;                                        // one way to make 0: use nothing
        for (int c : coins)                               // outer loop over coins -> combinations, not orderings
            for (int x = c; x <= amount; x++)
                dp[x] += dp[x - c];                       // ways that use at least one more coin c
        return dp[amount];
    }
}
```

**Follow-up questions and answers:**

Q: How many ways are there to make the amount (LeetCode 518)?  
Change the DP to count instead of minimise, and put coins in the outer loop: for each coin, for x from coin to amount, `dp[x] += dp[x − coin]`. Coins outside means each combination is counted once, in one order. If amounts are in the inner loop instead, you count permutations, which is a different question.

Q: What if each coin can be used at most once?  
That's 0/1 knapsack. Same table, but loop x from amount down to the coin value so a coin isn't reused within the same pass.

Q: When would you use BFS instead?  
Fewest coins is a shortest path where each amount is a node and each coin is an edge of weight one, so BFS from 0 stops as soon as it reaches the amount. It can be faster when the answer is small relative to the amount.

#### Best time to buy and sell stock with cooldown

_P1 · GEICO tagged_ [LeetCode 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S10\]. It tests whether you can define states clearly, which is what a Staff interviewer listens for.

**Approach:** Three states at the end of each day. `hold`: you own a share. `sold`: you sold today and must cool down tomorrow. `rest`: no share and free to buy. Transitions: sold = hold + price; hold = max(hold, rest − price); rest = max(rest, previous sold). Answer is max(sold, rest).

**Complexity:** O(n) time, O(1) space.

> **Say it:** “I'll name the states first: holding, just sold, and resting. You can only buy from resting, and you get to resting from a sale one day later. Writing each transition as one line keeps it easy to check, and I save yesterday's sold value before I overwrite it.”

**Solution (Java 21):**

```java
class StockCooldown {
    // LeetCode 309. Three states per day: holding, just sold (cooling down), free to buy.
    // Time O(n), space O(1).
    static int maxProfit(int[] prices) {
        int hold = Integer.MIN_VALUE / 2;  // best profit while holding a share (impossible before day 1;
                                           // halved so hold + price can't overflow)
        int sold = 0;                      // best profit if we sold today (must rest tomorrow)
        int rest = 0;                      // best profit with no share and free to buy
        for (int p : prices) {
            int prevSold = sold;                    // save before overwriting
            sold = hold + p;                        // sell the share we were holding
            hold = Math.max(hold, rest - p);        // keep holding, or buy today from a rested state
            rest = Math.max(rest, prevSold);        // stay resting, or yesterday's sale finished its cooldown
        }
        return Math.max(sold, rest);                // ending while holding is never best
    }
}
```

**Follow-up questions and answers:**

Q: What about a transaction fee instead of a cooldown (LeetCode 714)?  
Two states, hold and cash. Subtract the fee when selling: cash = max(cash, hold + price − fee), hold = max(hold, cash − price). No cooldown state needed.

Q: At most k transactions (LeetCode 188)?  
Keep a hold and cash value for each transaction count from 1 to k. That's O(n·k). If k is at least n/2, the limit doesn't bind and it reduces to the unlimited version.

#### Best time to buy and sell stock II

_P2 · GEICO tagged_ [LeetCode 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S9, S10\]. Usually a warm-up before the cooldown version.

**Approach:** With unlimited transactions, add every positive day-over-day difference.

**Complexity:** O(n) time, O(1) space.

> **Say it:** “Any profitable stretch from a low to a high is the sum of its upward daily steps, so taking every upward step gives the same profit as the best set of trades, and never takes a loss.”

**Solution (Java 21):**

```java
class StockII {
    // LeetCode 122. Unlimited transactions: take every upward step.
    // Time O(n), space O(1).
    static int maxProfit(int[] prices) {
        int profit = 0;
        for (int i = 1; i < prices.length; i++) {
            // Any rise from a low to a high equals the sum of its daily rises,
            // so collecting every positive day-over-day change gives the maximum.
            profit += Math.max(0, prices[i] - prices[i - 1]);
        }
        return profit;
    }
}
```

**Follow-up questions and answers:**

Q: How would you return the actual trades?  
Find each local minimum (buy) and the next local maximum (sell). It's the same profit, but the result is a list of buy and sell days instead of a number.

### D. Grids and simulation

Three of these are on GEICO's tagged list, and Valid Sudoku was named in a candidate report \[S8, S10\]. Simulation problems reward careful state handling more than clever algorithms.

#### Spaces cleaned by a cleaning robot

_P2 · GEICO tagged_ [LeetCode 2061](https://leetcode.com/problems/number-of-spaces-cleaning-robot-cleaned/)

**Why GEICO might ask it:** On the GEICO-tagged list (premium) \[S10\]. It's a simulation with a termination question, which is the kind of thing interviewers use to see how you reason about loops.

**Approach:** Simulate. The robot starts at the top left facing right. It moves forward if the next cell is in bounds and empty, otherwise it turns 90° clockwise. Track cleaned cells, and stop the first time a (row, column, direction) state repeats, because from then on the robot is in a cycle.

**Complexity:** O(rows × cols × 4) time and space: each state is visited at most once.

> **Say it:** “The robot is deterministic, so if it's ever in the same cell facing the same way twice, it will repeat forever. There are only four times as many states as cells, so tracking visited states both stops the loop and bounds the running time.”

**Solution (Java 21):**

```java
class CleaningRobot {
    // LeetCode 2061. Simulate until a (cell, direction) state repeats.
    // Time and space O(rows * cols * 4): each state is visited at most once.

    // Direction vectors in clockwise order, so "turn right" is d = (d + 1) % 4.
    private static final int[] DR = {0, 1, 0, -1};       // right, down, left, up
    private static final int[] DC = {1, 0, -1, 0};

    static int cleaned(int[][] room) {
        int rows = room.length, cols = room[0].length;
        boolean[][][] seen = new boolean[rows][cols][4];   // has the robot been here facing this way?
        boolean[][] clean = new boolean[rows][cols];       // has this cell been cleaned?
        int r = 0, c = 0, d = 0, count = 0;                // start top-left, facing right
        // The robot is deterministic: a repeated state means it will loop forever, so stop.
        while (!seen[r][c][d]) {
            seen[r][c][d] = true;
            if (!clean[r][c]) { clean[r][c] = true; count++; }   // count each cell once
            int nr = r + DR[d], nc = c + DC[d];                  // the cell in front
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && room[nr][nc] == 0) {
                r = nr; c = nc;                                  // free: move forward
            } else {
                d = (d + 1) % 4;                                 // wall or obstacle: turn 90 degrees clockwise
            }
        }
        return count;
    }
}
```

**Follow-up questions and answers:**

Q: Why track direction and not just the cell?  
The robot can pass through the same cell going in different directions, for example in a corridor that loops back. Stopping on the first repeated cell would stop too early and miss cells it still cleans.

Q: How would you test it?  
A single cell, a grid with no obstacles (it walks the outer ring), a start boxed in by obstacles (it turns four times and stops with one cell cleaned), and a spiral where it revisits cells facing different ways.

#### Path with maximum minimum value

_P2 · GEICO tagged_ [LeetCode 1102](https://leetcode.com/problems/path-with-maximum-minimum-value/)

**Why GEICO might ask it:** On the GEICO-tagged list (premium) \[S10\]. Classic “bottleneck path”, and you can solve it three ways, which gives you something to discuss.

**Approach:** Modified Dijkstra: a max-heap keyed by the path's score, where a path's score is the smallest value on it. Pop the best path, extend to neighbours with `min(score, neighbour)`, and stop when you pop the bottom-right cell.

**Complexity:** O(R·C log(R·C)) time, O(R·C) space.

> **Say it:** “The score of a path is its weakest cell, and I want the strongest weakest cell. Dijkstra works because extending a path can only keep or lower its score, the same way extending a path only adds distance. So the first time I pop the target, nothing left in the heap can beat it.”

**Solution (Java 21):**

```java
import java.util.*;

class MaxMinPath {
    // LeetCode 1102. Dijkstra with a max-heap: always extend the path whose weakest cell is strongest.
    // Time O(R*C log(R*C)), space O(R*C).
    static int maximumMinimumPath(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        boolean[][] done = new boolean[rows][cols];        // cells whose best score is final
        // Max-heap of {score, r, c}; a path's score is the smallest value on it.
        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> b[0] - a[0]);
        heap.add(new int[]{grid[0][0], 0, 0});
        while (!heap.isEmpty()) {
            int[] cur = heap.poll();                       // the path with the strongest weakest cell
            int score = cur[0], r = cur[1], c = cur[2];
            if (done[r][c]) continue;                      // stale entry: already reached with a better score
            // Extending a path can only keep or lower its score, so the first pop of the target is optimal.
            if (r == rows - 1 && c == cols - 1) return score;
            done[r][c] = true;
            for (int[] d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || done[nr][nc]) continue;   // off-grid or final
                heap.add(new int[]{Math.min(score, grid[nr][nc]), nr, nc});   // new weakest cell, maybe
            }
        }
        return -1;                                         // unreachable (can't happen on a full grid)
    }
}
```

**Follow-up questions and answers:**

Q: What are the other two approaches?  
Binary search on the answer: for a threshold t, BFS only through cells ≥ t and check whether the target is reachable. That's O(R·C log V). Or union-find: add cells from highest value to lowest, union with already-added neighbours, and stop when the start and target are connected; the last value added is the answer.

Q: Where does this show up in real systems?  
Bandwidth routing, where a path is only as fast as its slowest link, and reliability, where a chain of services is only as available as its weakest dependency.

#### Minimum moves to spread stones over a grid

_P2 · GEICO tagged_ [LeetCode 2850](https://leetcode.com/problems/minimum-moves-to-spread-stones-over-grid/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S10\]. The grid is fixed at 3×3 with nine stones, so the test is whether you notice that brute force is fine.

**Approach:** List the empty cells and one entry per spare stone (a cell with s stones contributes s − 1). Their counts match. Try every assignment of spare stones to empty cells with backtracking and take the minimum total Manhattan distance.

**Complexity:** At most 8 empty cells, so at most 8! = 40,320 assignments. Effectively constant.

> **Say it:** “Moving a stone one step costs one, so moving it from a to b costs the Manhattan distance, and stones never block each other. That makes it an assignment problem. With at most eight empty cells I can try every assignment; I'd only reach for the Hungarian algorithm if the grid were large.”

**Solution (Java 21):**

```java
import java.util.*;

class SpreadStones {
    // LeetCode 2850. At most 8 empty cells: try every assignment of extra stones to empty cells.
    // Time O(8!) at worst = 40,320 assignments, effectively constant.
    static int minimumMoves(int[][] grid) {
        List<int[]> empty = new ArrayList<>(), extra = new ArrayList<>();
        for (int r = 0; r < 3; r++)
            for (int c = 0; c < 3; c++) {
                if (grid[r][c] == 0) empty.add(new int[]{r, c});                   // needs one stone
                for (int k = 1; k < grid[r][c]; k++) extra.add(new int[]{r, c});   // one entry per spare stone
            }
        // There are exactly as many spare stones as empty cells (9 stones, 9 cells).
        return assign(0, empty, extra, new boolean[extra.size()]);
    }

    // Backtracking: give empty cell i a spare stone not used yet, recurse, then undo.
    private static int assign(int i, List<int[]> empty, List<int[]> extra, boolean[] used) {
        if (i == empty.size()) return 0;                    // every empty cell is filled
        int best = Integer.MAX_VALUE;
        int[] target = empty.get(i);
        for (int j = 0; j < extra.size(); j++) {
            if (used[j]) continue;
            used[j] = true;                                  // choose spare stone j for this cell
            int[] src = extra.get(j);
            // Stones never block each other, so a move costs the Manhattan distance.
            int cost = Math.abs(src[0] - target[0]) + Math.abs(src[1] - target[1]);
            best = Math.min(best, cost + assign(i + 1, empty, extra, used));
            used[j] = false;                                 // undo the choice
        }
        return best;
    }
}
```

**Follow-up questions and answers:**

Q: What if the grid were large?  
It's a minimum-cost bipartite matching, so the Hungarian algorithm in O(k³), or min-cost max-flow. In one dimension it's even simpler: match spare stones and empty cells in sorted order.

Q: Why can each stone move independently?  
Cells can hold any number of stones and moves are to adjacent cells, so a stone's shortest route never depends on where the others are. The total cost is the sum of each stone's distance.

### E. Arrays, intervals, hashing and heaps

The short warm-up problems candidates report (duplicates, overlap, target indices) and two classics from the tagged list. Codility-style screens often open with one of these \[S8\].

#### Merge intervals

_P1 · GEICO tagged_ [LeetCode 56](https://leetcode.com/problems/merge-intervals/)

**Why GEICO might ask it:** On the GEICO-tagged list \[S9, S10\]. Intervals map directly to insurance work, such as policy coverage periods and claims date ranges, so it's a likely base for a domain-flavoured variant.

**Approach:** Sort by start. Walk the intervals: if the next one starts at or before the current end, extend the end; otherwise close the current interval and start a new one.

**Complexity:** O(n log n) time for the sort, O(n) for the output.

> **Say it:** “After sorting by start, any interval that overlaps the current one must start before its end, so a single pass merges everything. I'll ask whether touching intervals, like 1–4 and 4–5, count as overlapping; here they do.”

**Solution (Java 21):**

```java
import java.util.*;

class MergeIntervals {
    // LeetCode 56. Sort by start, then extend or close the current interval.
    // Time O(n log n) for the sort, space O(n) for the output.
    static int[][] merge(int[][] intervals) {
        int[][] sorted = intervals.clone();                         // don't reorder the caller's array
        Arrays.sort(sorted, Comparator.comparingInt(a -> a[0]));    // by start time
        List<int[]> out = new ArrayList<>();
        for (int[] iv : sorted) {
            // Overlaps (or touches) the last merged interval: extend its end.
            if (!out.isEmpty() && iv[0] <= out.get(out.size() - 1)[1]) {
                int[] last = out.get(out.size() - 1);
                last[1] = Math.max(last[1], iv[1]);                 // max: iv may sit fully inside last
            } else {
                out.add(new int[]{iv[0], iv[1]});                   // gap: start a new interval (a copy,
                                                                    // so we don't alias the caller's arrays)
            }
        }
        return out.toArray(new int[0][]);
    }
}
```

**Follow-up questions and answers:**

Q: Domain version: find gaps in a customer's coverage.  
Merge the policy periods, then the gaps are the spaces between consecutive merged intervals, clipped to the window we care about. With dates, I'd use half-open intervals, start inclusive and end exclusive, so a policy ending on the 1st and one starting on the 1st don't create a fake one-day gap or overlap.

Q: Insert one interval into a sorted, merged list (LeetCode 57)?  
No sort needed: copy the intervals that end before the new one starts, merge the ones that overlap it, then copy the rest. O(n).

Q: What if intervals arrive as a stream?  
Keep them in a TreeMap keyed by start. For each new interval, look at the floor entry and the entries after it that overlap, merge, and remove the absorbed ones. Each insert is O(log n) plus the number of intervals it absorbs.

#### First missing positive

_P2 · GEICO tagged_  (the one Hard)[LeetCode 41](https://leetcode.com/problems/first-missing-positive/)

**Why GEICO might ask it:** The only Hard problem on GEICO's tagged list \[S10\]. The O(1)-space requirement is the whole problem.

**Approach:** The answer is in 1..n+1. Swap each value v in 1..n into index v − 1 until every slot holds its own value or something out of range. Then the first index i where `nums[i] != i + 1` gives the answer i + 1; if all match, it's n + 1.

**Complexity:** O(n) time (each swap puts one value in its final place), O(1) extra space.

> **Say it:** “With n numbers, the smallest missing positive is at most n + 1, so only values from 1 to n matter. I use the array itself as the hash set by moving each value to its own index. The inner while looks quadratic, but every swap places a value permanently, so there are at most n swaps in total.”

**Solution (Java 21):**

```java
class FirstMissingPositive {
    // LeetCode 41. Put each value v in 1..n at index v - 1, then find the first slot that's wrong.
    // Time O(n) (each swap places one value for good), space O(1) extra.
    static int firstMissingPositive(int[] nums) {
        int n = nums.length;
        // The answer is in 1..n+1, so only values 1..n matter. Use the array as its own hash set.
        for (int i = 0; i < n; i++) {
            // Keep swapping nums[i] into its home slot until slot i holds something we can't place.
            // The third check stops an infinite loop on duplicates (home already has the right value).
            while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                int j = nums[i] - 1;                               // home index of nums[i]
                int tmp = nums[j]; nums[j] = nums[i]; nums[i] = tmp;
            }
        }
        // The first slot not holding its own value tells us the missing number.
        for (int i = 0; i < n; i++) if (nums[i] != i + 1) return i + 1;
        return n + 1;                                              // 1..n are all present
    }
}
```

**Follow-up questions and answers:**

Q: Why does the while loop need the `nums[nums[i] − 1] != nums[i]` check?  
Without it, a duplicate makes it loop forever: if the target slot already has the right value, swapping changes nothing. That check is also why `[1, 1]` returns 2.

Q: Is mutating the input acceptable?  
I'd ask. If not, copy it, which costs O(n) space, or use a HashSet, which is simpler and also O(n). The in-place version is for when memory really is tight.

#### Find all duplicates in an array

_P3 · Reported_  (warm-up)[LeetCode 442](https://leetcode.com/problems/find-all-duplicates-in-an-array/)

**Why GEICO might ask it:** “Find duplicate numbers in a list” appears among reported GEICO questions \[S8\]. As asked it's probably the easy HashSet version; know the O(1)-space version in case they push.

**Approach:** Values are in 1..n. For each value v, look at index v − 1: if it's already negative you've seen v before, so record it; otherwise flip it negative. Restore the signs at the end.

**Complexity:** O(n) time, O(1) extra space.

> **Say it:** “The simple answer is a HashSet. If they want constant space and the values are 1 to n, I can use the sign of each slot as a seen flag. I'll restore the array afterwards, because a function that quietly changes its input is a bug waiting to happen.”

**Solution (Java 21):**

```java
import java.util.*;

class FindDuplicates {
    // LeetCode 442. Values are in 1..n: flip the sign at index v - 1 to mark "seen".
    // Time O(n), space O(1) extra (besides the output).
    static List<Integer> findDuplicates(int[] nums) {
        List<Integer> out = new ArrayList<>();
        for (int x : nums) {
            int i = Math.abs(x) - 1;            // abs: this slot may already have been flipped negative
            if (nums[i] < 0) out.add(i + 1);    // already negative -> we've seen value i + 1 before
            else nums[i] = -nums[i];            // first time: mark as seen
        }
        for (int i = 0; i < nums.length; i++) nums[i] = Math.abs(nums[i]);   // restore the caller's input
        return out;
    }
}
```

**Follow-up questions and answers:**

Q: Find the duplicate without modifying the array (LeetCode 287)?  
Treat the array as a linked list where i points to nums\[i\]. A duplicate value means two nodes point to the same next node, so there's a cycle, and Floyd's tortoise and hare finds its entry, which is the duplicate. O(n) time, O(1) space, read-only.

#### Rectangle overlap

_P3 · Reported_  (warm-up)[LeetCode 836](https://leetcode.com/problems/rectangle-overlap/)

**Why GEICO might ask it:** Listed among reported GEICO questions \[S8\].

**Approach:** Two rectangles overlap if their projections overlap on both axes with positive length: `min(right edges) > max(left edges)` and the same for top and bottom.

**Complexity:** O(1).

> **Say it:** “Overlap in 2D is overlap in x and overlap in y. On one axis, two segments overlap when the smaller right end is past the larger left end. Touching edges don't count, so it's strictly greater.”

**Solution (Java 21):**

```java
class RectangleOverlap {
    // LeetCode 836. Rectangles are {x1, y1, x2, y2} (bottom-left, top-right). Time O(1).
    static boolean isRectangleOverlap(int[] a, int[] b) {
        // They overlap only if their shadows overlap on BOTH axes with positive length.
        // On one axis: the smaller right edge must be strictly past the larger left edge
        // (strict, because rectangles that only touch along an edge don't count).
        return Math.min(a[2], b[2]) > Math.max(a[0], b[0])     // x-axis overlap
            && Math.min(a[3], b[3]) > Math.max(a[1], b[1]);    // y-axis overlap
    }
}
```

**Follow-up questions and answers:**

Q: Overlap area?  
`max(0, min(r1, r2) − max(l1, l2)) × max(0, min(t1, t2) − max(b1, b2))`. For the area of the union of two rectangles, add both areas and subtract the overlap.

#### Target indices after sorting

_P3 · Reported_  (warm-up)[LeetCode 2089](https://leetcode.com/problems/find-target-indices-after-sorting-array/)

**Why GEICO might ask it:** Listed among reported GEICO questions \[S8\].

**Approach:** Don't sort. Count values less than the target and values equal to it. After sorting, the target occupies indices `less` to `less + equal − 1`.

**Complexity:** O(n) time, O(1) extra space besides the output.

> **Say it:** “The obvious answer is sort and scan, O(n log n). But I only need positions, and a value's position after sorting is just how many values are smaller, so two counters give it in one pass.”

**Solution (Java 21):**

```java
import java.util.*;

class TargetIndices {
    // LeetCode 2089. No sort needed: after sorting, target starts right after the smaller values.
    // Time O(n), space O(1) besides the output.
    static List<Integer> targetIndices(int[] nums, int target) {
        int less = 0, equal = 0;
        for (int x : nums) {
            if (x < target) less++;            // these would all come before target once sorted
            else if (x == target) equal++;     // these would be the target's positions
        }
        // Sorted, the targets occupy indices less, less + 1, ..., less + equal - 1.
        List<Integer> out = new ArrayList<>(equal);
        for (int i = 0; i < equal; i++) out.add(less + i);
        return out;
    }
}
```

**Follow-up questions and answers:**

Q: Where else does that counting trick help?  
Counting sort and rank queries. It's also how you'd find a value's percentile in a stream without storing it sorted: keep counts by bucket.

#### Remove all adjacent duplicates in a string

_P3 · GEICO tagged_  (the one Easy)[LeetCode 1047](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/)

**Why GEICO might ask it:** The only Easy problem on the GEICO-tagged list \[S10\]. Two-minute drill.

**Approach:** StringBuilder as a stack: if the next character equals the top, pop it; otherwise push it.

**Complexity:** O(n) time and space.

> **Say it:** “Removing a pair can make a new pair meet, like in abba, so I use a stack. Each character is pushed and popped at most once.”

**Solution (Java 21):**

```java
class AdjacentDuplicates {
    // LeetCode 1047. A stack: a character equal to the top cancels it.
    // Time O(n), space O(n). Each character is pushed and popped at most once.
    static String removeDuplicates(String s) {
        StringBuilder stack = new StringBuilder();   // StringBuilder used as a char stack
        for (char ch : s.toCharArray()) {
            int n = stack.length();
            if (n > 0 && stack.charAt(n - 1) == ch) stack.deleteCharAt(n - 1);   // pair found: remove both
            else stack.append(ch);                                                // otherwise push
        }
        return stack.toString();
    }
}
```

**Follow-up questions and answers:**

Q: What if you remove k equal adjacent characters at a time (LeetCode 1209)?  
Store a count with each stack entry. Increment it when the same character arrives, and pop the entry when the count reaches k.

### F. Design-style coding for a Staff loop

A San Jose Senior candidate with an accepted offer was asked to “design an autocomplete, track the length” \[S2, S6\]. At Staff level, expect at least one round where you build a small component and talk about how it would run in production.

#### Autocomplete: trie with top-k suggestions and a minimum prefix length

_P2 · Reported_  prompt[LeetCode 642](https://leetcode.com/problems/design-search-autocomplete-system/)

**Why GEICO might ask it:** A San Jose Senior candidate who accepted an offer was asked to “design an autocomplete, track the length” \[S2, S6\]. It may be a design round rather than coding, so be ready for both: code the core, then talk about production. Think quote search or a help-centre search box at GEICO.

**Approach:** A trie of past queries, with a count at the node where each query ends. `record` walks or creates the path and increments the count. `suggest` returns nothing until the prefix reaches the minimum length (my reading of “track the length”), walks to the prefix node, then collects completions into a size-k min-heap ordered by count and alphabetically on ties.

**Complexity:** record is O(L). suggest is O(P + S log k), where S is the size of the prefix's subtree. The follow-up below makes it O(P).

> **Say it:** “I'll ask what “track the length” means. I'll assume it means we don't suggest until the user has typed a minimum number of characters, which also protects the service from very broad prefixes. The core is a trie with counts. For a first version I collect the whole subtree under the prefix and keep the best k in a heap. Then I'll talk about caching the top k at each node so a lookup is just a walk.”

**Solution (Java 21):**

```java
import java.util.*;

class Autocomplete {
    // Reported GEICO prompt: "design an autocomplete, track the length". Trie with counts,
    // top-k suggestions per prefix, and a minimum prefix length before suggesting anything.
    // record: O(L). suggest: O(P + S log k), S = number of nodes under the prefix.

    private static final class Node {
        final Map<Character, Node> next = new TreeMap<>();   // children, sorted for stable output
        int count;                                          // how often this exact query was searched; > 0 = a word ends here
    }

    private final Node root = new Node();
    private final int minPrefix;                            // "track the length": no suggestions below this

    Autocomplete(int minPrefix) { this.minPrefix = minPrefix; }

    // Call on every search the user submits: walk/create the path and bump the end count.
    void record(String query) {
        Node node = root;
        for (char ch : query.toLowerCase().toCharArray()) node = node.next.computeIfAbsent(ch, k -> new Node());
        node.count++;
    }

    // Return up to k completions of prefix, most searched first, alphabetical on ties.
    List<String> suggest(String prefix, int k) {
        prefix = prefix.toLowerCase();                       // case-insensitive matching
        if (prefix.length() < minPrefix) return List.of();   // too short: don't suggest yet
        // Walk down to the node for the prefix.
        Node node = root;
        for (char ch : prefix.toCharArray()) {
            node = node.next.get(ch);
            if (node == null) return List.of();              // nobody has searched this prefix
        }
        // Min-heap of the best k so far: lower count is worse; on ties the later word is worse.
        Comparator<Map.Entry<String, Integer>> worstFirst =
                Map.Entry.<String, Integer>comparingByValue()
                        .thenComparing(Map.Entry.<String, Integer>comparingByKey().reversed());
        PriorityQueue<Map.Entry<String, Integer>> heap = new PriorityQueue<>(worstFirst);
        collect(node, new StringBuilder(prefix), heap, k);
        // Sort the survivors best first for display.
        List<Map.Entry<String, Integer>> best = new ArrayList<>(heap);
        best.sort(worstFirst.reversed());
        return best.stream().map(Map.Entry::getKey).toList();
    }

    // DFS over the subtree under the prefix, keeping only the best k completions in the heap.
    private void collect(Node node, StringBuilder path, PriorityQueue<Map.Entry<String, Integer>> heap, int k) {
        if (node.count > 0) {                                // a complete query ends here
            heap.add(Map.entry(path.toString(), node.count));
            if (heap.size() > k) heap.poll();                // evict the worst
        }
        for (var e : node.next.entrySet()) {
            path.append(e.getKey());                         // go down one letter
            collect(e.getValue(), path, heap, k);
            path.deleteCharAt(path.length() - 1);            // backtrack
        }
    }
}
```

**Follow-up questions and answers:**

Q: How do you make suggest O(prefix length)?  
Store the top k completions at every trie node and update them on record: walk the path, and at each node bump the query's count in that node's small list and re-sort. Lookups become a walk plus a copy. Records cost O(L·k), which is fine because reads far outnumber writes in autocomplete.

Q: What if “track the length” means the length of the suggestions?  
Then I'd add a maximum suggestion length or prefer shorter completions on ties. That's a change to the comparator, so I'd keep the ranking in one comparator object that's easy to change. Asking what they meant is part of the answer.

Q: How does this run at scale?  
Rebuild the trie offline from search logs, say hourly, with counts decayed by age so trends show up. Shard by the first one or two characters, and serve from memory behind a cache keyed by prefix, because a small set of prefixes gets most traffic. The client debounces keystrokes, around 100–150 ms, and drops stale responses by request id. Filter out offensive or personal data before anything enters the trie, which matters a lot for an insurer.

Q: How would you test it?  
Below the minimum length returns nothing. Unknown prefix returns nothing. Ties are alphabetical. Case doesn't matter. A prefix that is itself a complete query includes itself. And k larger than the number of completions returns all of them.

#### LRU cache

_P2 · Common_  pattern[LeetCode 146](https://leetcode.com/problems/lru-cache/)

**Why GEICO might ask it:** Not reported at GEICO specifically, but it's the most common build-a-component coding question at senior and Staff level, and it leads straight into the caching discussion a Digital Experience team would care about.

**Approach:** A HashMap from key to node, plus a doubly linked list ordered by recency with sentinel head and tail nodes. `get` moves the node to the front. `put` updates or inserts at the front, evicting the tail's previous node when full.

**Complexity:** O(1) for get and put, O(capacity) space.

> **Say it:** “I need O(1) lookup and O(1) reordering. A hash map gives the lookup, and a doubly linked list lets me unlink a node and move it to the front in constant time. Sentinels at both ends remove the null checks, which is where most bugs in this problem come from.”

**Solution (Java 21):**

```java
import java.util.*;

class LruCache<K, V> {
    // LeetCode 146. HashMap for lookup plus a doubly linked list for recency, both O(1).
    // Most recently used is right after head; least recently used is right before tail.

    private final class Node {
        K key; V value; Node prev, next;      // key is stored so eviction can remove it from the map
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node> map = new HashMap<>();                              // key -> list node
    private final Node head = new Node(null, null), tail = new Node(null, null);   // sentinels: no null checks

    LruCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity must be positive");
        this.capacity = capacity;
        head.next = tail; tail.prev = head;   // empty list
    }

    // Return the value (or null) and mark the key as most recently used.
    V get(K key) {
        Node node = map.get(key);
        if (node == null) return null;
        unlink(node); addFront(node);         // move to the front
        return node.value;
    }

    // Insert or update; evict the least recently used entry when full.
    void put(K key, V value) {
        Node node = map.get(key);
        if (node != null) {                   // existing key: update value and recency
            node.value = value; unlink(node); addFront(node);
            return;
        }
        if (map.size() == capacity) {         // full: drop the node just before the tail sentinel
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        node = new Node(key, value);
        map.put(key, node);
        addFront(node);
    }

    // Remove a node from the list in O(1) by joining its neighbours.
    private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }

    // Insert a node right after head (the most recently used position).
    private void addFront(Node n) { n.next = head.next; n.prev = head; head.next.prev = n; head.next = n; }
}
```

**Follow-up questions and answers:**

Q: Couldn't you use LinkedHashMap?  
Yes: `new LinkedHashMap<>(16, 0.75f, true)` with access order, and override `removeEldestEntry` to return true when size exceeds capacity. In production I'd use that, or Caffeine. I'd write it by hand in the interview only because that's what's being tested, and say so.

Q: How do you make it thread-safe?  
The simple answer is one lock around get and put, since both change the list. Under heavy load that lock is the bottleneck, so I'd shard into several LRU caches by key hash, each with its own lock. Caffeine goes further: it records reads in buffers and applies the reorder later, so reads rarely take a lock.

Q: What about expiry and a distributed cache?  
Add an expiry time per entry and check it on get, plus a background sweep. Across many servers I'd use Redis with TTLs, and for data like quotes or policy summaries decide explicitly between invalidate-on-write and short TTLs, based on how stale the data can safely be.

## How to run the round

Read this aloud at the start of a live round, then adapt it. It gives you two minutes of structure and shows the Staff habits the interviewer is listening for.

> “Let me restate the problem to make sure I have it right, and check a few things before I code. What's the size of the input, so I know which complexity I need? Can the input be empty, or contain duplicates, negatives or zeros? And what should happen on invalid input: throw, or return a sentinel? The brute force is … and it costs …. I think we can do better because …, which gets us to …. I'll code that, then walk one example through by hand and run the edge cases.”

When you finish coding:

> “Let me trace the example: … That matches. Now the edge cases: the empty input returns …, a single element returns …, and the largest input is fine because it's O(…) and I used long where the sum could overflow. If this were production code, I'd add input validation at the boundary and a few property tests.”

If you get stuck:

> “Let me step back and try a small example by hand, to see what the answer looks like… The pattern I see is …, which suggests a greedy choice, or a DP on prefixes. Let me check whether the greedy choice is safe with an exchange argument before I commit to it.”

**Staff-level signals to show without being asked:** name the trade-off you're making (time versus memory, readability versus speed); write small helper methods with clear names; say what you'd test; and mention one production concern per problem, such as overflow, input size, or concurrency. Keep it to one sentence each, then move on.

**Questions worth asking at the end:** What does the Digital Experience team own end to end? Which languages does the team actually ship in day to day? How is AI-assisted engineering showing up in the team's workflow, since the posting mentions it? What does success look like for this Staff role in the first six months?

## Codility and CodeSignal screens

Two Senior candidates said GEICO's coding rounds ran on Codility or CodeSignal \[S2, S3\], and Interview Query reports Codility or HackerRank screens with one or two medium problems where passing most test cases decided the outcome \[S8\]. If your round is automated, the rules change a little:

- **Hidden tests decide the score.** The sample tests are easy. Before submitting, test empty input, one element, all equal values, the maximum size, negative numbers and overflow yourself.
- **Performance tests are separate.** Codility scores correctness and performance separately. An O(n²) solution can pass every correctness test and still lose half the marks. Read the constraints and pick the complexity first.
- **Write your own small test runner.** A `main` with a few asserts takes two minutes and catches most mistakes. Remove debug output before you submit; extra output can fail the checker.
- **Know the platform's Java version and class name.** Codility usually wants `class Solution` with a `solution` method. Check that records, `var` and switch expressions are supported, and fall back to plain classes if not.
- **Manage time.** With two problems in 60–90 minutes, read both first, solve the easier one completely, then spend the rest on the harder one. A correct simple solution beats an unfinished clever one.
- **CodeSignal's General Coding Assessment** gives four questions in 70 minutes with increasing difficulty, and scores partial credit. Get the first two fully correct quickly, then take what you can from the last two.

## Java patterns

| Need              | Use                                                                                                                             | Watch out for                                                                                                                                |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Stack, queue, BFS | `ArrayDeque`: `push/pop` as a stack, `add/poll` as a queue. For a stack of characters, a `StringBuilder` is simpler and faster. | Avoid `Stack` and `LinkedList`; `ArrayDeque` rejects nulls.                                                                                  |
| Heap              | `PriorityQueue` with `Comparator.comparingInt(...).thenComparing(...)`                                                          | It's a min-heap. For a max-heap use `.reversed()`. Use `(a, b) -> b[0] - a[0]` only when values can't overflow; otherwise `Integer.compare`. |
| Counting          | `map.merge(k, 1, Integer::sum)`, or `int[26]` / `int[10]` for letters and digits                                                | Don't compare boxed `Integer`s with `==`; only −128 to 127 are cached.                                                                       |
| DP tables         | `int[] dp` with `Arrays.fill(dp, amount + 1)` as infinity                                                                       | `Integer.MAX_VALUE + 1` overflows to negative; pick an infinity you can add to.                                                              |
| Bitmasks          | `mask |= 1 << i`, test with `(mask & bit) != 0`, `Integer.bitCount`                                                             | `&` binds more loosely than `==`: always bracket `(mask & bit) == 0`.                                                                        |
| Grids             | `int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}}`; a bounds check helper                                                             | Deep recursive DFS throws `StackOverflowError` on large grids; use an explicit stack.                                                        |
| Strings           | `StringBuilder`, `toCharArray()`, `String.valueOf(d).repeat(n)`                                                                 | String concatenation in a loop is O(n²). `substring` copies in modern Java, so it's O(length).                                               |
| Sorting           | `Arrays.sort(arr, Comparator.comparingInt(a -> a[0]))`                                                                          | A comparator only works on object arrays, so `int[]` can't be sorted descending directly; sort and reverse, or use `int[][]` or `Integer[]`. |
| Overflow          | `long` for sums and counts over 10⁹; `Math.addExact` to fail loudly                                                             | Write `(long) x * y`, not `(long) (x * y)`.                                                                                                  |
| Ordered map       | `TreeMap`: `floorKey`, `ceilingKey`, `headMap`                                                                                  | Operations are O(log n). For LRU, `LinkedHashMap` with access order.                                                                         |

## 7-day practice plan

Timed practice works best: 25 minutes per medium, talking out loud, then compare with the solution here. If your interview is sooner, do days 1, 2 and 7.

| Day | Focus               | Do                                                                                                                                                                                        |
|-----|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | Reported problems   | One edit away (with move), Largest Palindromic Number, Valid Sudoku, Grid Game. Say the edge cases aloud before coding.                                                                   |
| 2   | Greedy              | Potholes, Cinema Seats, Food Buckets, Binary Steps. For each, say the exchange argument in one sentence.                                                                                  |
| 3   | DP                  | Coin Change and its ways and 0/1 variants, Stock with Cooldown, Stock II. Then one unseen knapsack problem: Partition Equal Subset Sum (LeetCode 416).                                    |
| 4   | Strings and heaps   | Longest Happy String, Remove All Occurrences (both versions), Top K Frequent Words, Sum Zero with the random follow-up.                                                                   |
| 5   | Grids and arrays    | Cleaning Robot, Path With Maximum Minimum Value (all three ways), Spread Stones, Merge Intervals with the coverage-gap variant, First Missing Positive.                                   |
| 6   | Design-style coding | Autocomplete, then LRU cache, each from a blank file in 30 minutes. Practise the production follow-ups aloud; they're likely in a Staff loop.                                             |
| 7   | Mock                | One timed 60-minute mock with two unseen mediums from the GEICO-tagged list or similar, on a plain editor with no autocomplete. Then reread the warm-ups (P3) and the Codility checklist. |

## Sources

- **S1** Glassdoor: GEICO Staff Software Engineer interviews (June 2026 Bethesda, July 2025, April 2025: “LC medium coding questions”). <https://www.glassdoor.sg/Interview/GEICO-Staff-Software-Engineer-Interview-Questions-EI_IE270.0,5_KO6,29.htm>
- **S2** Glassdoor: GEICO Senior Software Engineer interviews (February 2026: LeetCode-style rounds run as CodeSignal-style assessments; November 2025 San Jose: “design an autocomplete, track the length”). <https://www.glassdoor.com/Interview/GEICO-Senior-Software-Engineer-Interview-Questions-EI_IE270.0,5_KO6,30.htm>
- **S3** Glassdoor (UK): GEICO Senior Software Engineer, Austin, August 2025: two coding rounds on Codility. <https://www.glassdoor.co.uk/Interview/GEICO-Senior-Software-Engineer-Interview-Questions-EI_IE270.0,5_KO6,30.htm>
- **S4** Taro: GEICO Staff Software Engineer, July 2025 (HR call, coding session, three rounds with the hiring manager and senior engineers). <https://www.jointaro.com/interviews/companies/geico/experiences/staff-software-engineer-united-states-july-1-2025-no-offer-negative-244234cb>
- **S5** Taro: GEICO Senior Software Engineer, September 2025 (three LeetCode-style rounds, mostly greedy and DP, knapsack common). <https://www.jointaro.com/interviews/companies/geico/experiences/senior-software-engineer-united-states-september-3-2025-no-offer-neutral-085c5936/>
- **S6** Taro: GEICO Senior Software Engineer, San Jose, August 2025, accepted offer. <https://www.jointaro.com/interviews/companies/geico/experiences/senior-software-engineer-san-jose-california-august-1-2025-accepted-offer-positive-dc2010b3/>
- **S7** LeetCode Discuss: “GEICO Interview Experience – Recruiter + Hiring Manager + 2 Coding Rounds” (Senior, FinTech org: sum-zero, 2-row grid, one-edit-with-move). <https://leetcode.com/discuss/post/7949601/geico-interview-experience-recruiter-hir-c92w/>
- **S8** Interview Query: GEICO Software Engineer interview guide (Codility or HackerRank screens; Largest Palindromic Number, Valid Sudoku, Top N Frequent Words, Find Duplicates, Rectangle Overlap, Target Indices). <https://www.interviewquery.com/interview-guides/geico-software-engineer>
- **S9** Talentd FleetCode: GEICO-tagged LeetCode problems, with recency. <https://www.talentd.in/fleetcode/companies/geico?difficulty=medium>
- **S10** LeetCompass: GEICO-tagged LeetCode problems, ranked by frequency (18 problems). <https://leetcompass.lovable.app/company/geico>
- **S11** Dataford: GEICO Backend Engineer interview guide (topic tags: hash tables, arrays, sorting, trees, greedy). <https://dataford.io/interview-guides/geico/backend-engineer>

The Glassdoor, Taro and Interview Query pages were read through a summariser, so the exact quotes come from those summaries. LeetCode problem links are built from the problem slugs; leetcode.com problem pages could not be opened from the research environment.
