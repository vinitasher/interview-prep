# Rivian Coding Interview Prep

Vinit Asher • Prepared November 23, 2026 • For the back-to-back coding and hiring manager rounds. Assumed role: Staff / Principal AI engineer or AI engineering leader in Palo Alto (Rivian Assistant, agentic framework, or Enterprise AI). Companion: [Rivian Hiring Manager Interview Preparation](Rivian%20Hiring%20Manager%20Interview%20Preparation.md). **Contents**

1.  [The short version](#short)
2.  [What Rivian's coding round looks like](#format)
3.  [How to run the 45 minutes](#run)
4.  [Problems with Java solutions](#problems)
5.  [Java patterns to have at your fingertips](#patterns)
6.  [AI and vehicle questions that may come up](#domain)
7.  [Back-to-back day plan](#day)
8.  [Sources](#sources)

## The short version

- Rivian's coding round is reported as **live, about 45 minutes, LeetCode easy to medium**, sometimes on HackerRank, with friendly interviewers who give hints.
- They grade **communication and working code** together. One candidate was turned down for getting stuck and going quiet; another because some test cases failed. So: talk the whole time, and test your code out loud before you say "done".
- Reported topics: **binary search, dynamic programming, basic API parsing, a "memory" question (think LRU cache), an object-oriented problem tied to the team's code, reading existing code and optimizing it, and sorting from scratch.**
- If you only have an hour: do [LRU cache](#p1), [telemetry parsing](#p3), [merge intervals](#p4), [charging stops](#p7), and [the tool router](#p12). Read the "say this" lines aloud.

## What Rivian's coding round looks like

| Aspect               | What candidates report                                                                                  | What to do                                                                                                               |
|----------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Format               | Live coding over video, sometimes HackerRank; around 45 minutes                                         | Ask at the start which language and whether code must run. Java is fine.                                                 |
| Difficulty           | Easy to medium; one Senior SWE report said the bar was high and failing test cases counted against them | Get a correct simple solution first, then optimize.                                                                      |
| Style                | Practical: API parsing, OOP tied to the team's codebase, reading code and optimizing it                 | Treat it like a code review with a colleague. Name edge cases and bad input.                                             |
| Domain surprises     | A CAN-protocol question with no warning; ML roles got CNN or CUDA coding                                | For an AI-assistant role, the domain question is more likely tool calling, evaluation, or latency. See [below](#domain). |
| Hiring manager round | Mostly behavioral plus light technical; one report had a coding problem inside the HM round             | Keep this page open between rounds; skim the top five again.                                                             |

## How to run the 45 minutes

| Minutes | Step              | What to say                                                                                                                                                           |
|---------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0–5     | Clarify           | "Let me restate it to make sure I've got it. What's the input size? Can there be duplicates, empty input, or malformed values? Should I optimize for time or memory?" |
| 5–10    | Examples and plan | "Let me walk a small example by hand. The brute force is O(n²) because…; I think we can do O(n log n) with… Does that approach sound good before I code it?"          |
| 10–30   | Code              | Narrate intent, not keystrokes: "This map holds the last index of each character, so I can jump the left edge." Use clear names and small helpers.                    |
| 30–38   | Test              | "Let me trace my example through the code… Now edge cases: empty input, one element, all duplicates, very large values." Fix bugs calmly and say what you changed.    |
| 38–45   | Discuss           | Complexity, then one production angle: "In a real service I'd add input validation, metrics on malformed rates, and a test for this edge case."                       |

> **If you get stuck:** "Let me step back. The brute force would be… What makes it slow is… If I had a structure that could give me X in O(1), this would be fast, so maybe a hash map or a heap." Asking for a hint is fine: "I'm deciding between a heap and sorting here. Is there a constraint I should weigh?"

## Problems with Java solutions

Every solution below was compiled and run with its test in `main`. Click a problem to expand it. Priority: Must know top priority, Likely next, Warm-up five-minute problems.

1.  [LRU cache](#p1) Must know
2.  [First bad OTA build, and search a rotated array](#p2) Must know
3.  [Parse telemetry and report per-vehicle stats](#p3) Must know
4.  [Merge intervals and find free calendar slots](#p4) Must know
5.  [Rate limiter for assistant tool calls (token bucket)](#p5) Must know
6.  [Top K most frequent diagnostic codes](#p6) Likely
7.  [Minimum charging stops on a road trip](#p7) Likely (DP)
8.  [Order OTA module updates by dependency](#p8) Likely
9.  [Shortest drive time between two places](#p9) Likely
10. [Sliding window: longest unique substring, and window max](#p10) Likely
11. [Time-based key-value store for vehicle signals](#p11) Likely
12. [Design-style: in-car assistant tool router](#p12) Must know for an AI role
13. [Valid brackets](#p13) Warm-up
14. [Implement a sort from scratch (merge sort)](#p14) Warm-up

### LRU cache Must know Hash map + doubly linked list

Why Rivian might ask it

A Senior SWE at Palo Alto reported "a LeetCode question about memory". LRU cache is the classic one, and it also maps to caching model responses or vehicle state in the assistant.

Say this while you plan

> "I need O(1) get and put. A hash map gives O(1) lookup but no order; a doubly linked list gives O(1) reordering but no lookup. So I'll combine them: the map points to list nodes, the most recent entry sits right after a head sentinel, and I evict from just before the tail. Sentinels mean I never null-check."

Complexity

O(1) per get and put; O(capacity) space.

Follow-ups to expect

- Quick version: `new LinkedHashMap<>(cap, 0.75f, true)` and override `removeEldestEntry`. Mention it, then offer to write the manual version.
- Thread safety: wrap methods in `synchronized`, or shard into N caches by key hash to cut contention.
- TTL: store an expiry timestamp per node and treat expired entries as a miss on read.

Java solution (compiled and tested)

    import java.util.HashMap;
    import java.util.Map;

    // LRU cache with O(1) get and put: a HashMap for lookup plus a doubly linked list for recency order.
    class LRUCache {
        // One node per cached entry; prev/next keep the recency order.
        private static class Node {
            int key, value;
            Node prev, next;
            Node(int key, int value) { this.key = key; this.value = value; }
        }

        private final int capacity;
        private final Map<Integer, Node> map = new HashMap<>();
        // Sentinel head and tail remove all null checks: head.next is most recent, tail.prev is least recent.
        private final Node head = new Node(0, 0), tail = new Node(0, 0);

        LRUCache(int capacity) {
            this.capacity = capacity;
            head.next = tail;
            tail.prev = head;
        }

        int get(int key) {
            Node node = map.get(key);
            if (node == null) return -1;   // miss
            moveToFront(node);             // a read counts as a use
            return node.value;
        }

        void put(int key, int value) {
            Node node = map.get(key);
            if (node != null) {            // update in place and mark as recent
                node.value = value;
                moveToFront(node);
                return;
            }
            if (map.size() == capacity) {  // evict the least recently used entry first
                Node lru = tail.prev;
                unlink(lru);
                map.remove(lru.key);       // this is why the node stores its key
            }
            node = new Node(key, value);
            map.put(key, node);
            addFront(node);
        }

        private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }

        private void addFront(Node n) {
            n.next = head.next; n.prev = head;
            head.next.prev = n; head.next = n;
        }

        private void moveToFront(Node n) { unlink(n); addFront(n); }

        public static void main(String[] args) {
            LRUCache c = new LRUCache(2);
            c.put(1, 1); c.put(2, 2);
            System.out.println(c.get(1));  // 1
            c.put(3, 3);                   // evicts key 2
            System.out.println(c.get(2));  // -1
            c.put(4, 4);                   // evicts key 1
            System.out.println(c.get(1) + " " + c.get(3) + " " + c.get(4)); // -1 3 4
        }
    }

### First bad OTA build, and search a rotated array Must know Binary search

Why Rivian might ask it

Binary search was explicitly reported in Rivian coding rounds. "Find the first build where the regression appears" is the real-world framing an interviewer at a software-defined-vehicle company likes.

Say this while you plan

> "The predicate is monotonic: good builds, then bad builds. I'll keep the invariant that the answer is in \[lo, hi\]. If mid is bad, it could be the first bad one, so hi = mid; otherwise lo = mid + 1. When lo meets hi, that's the answer. I compute mid as lo + (hi - lo) / 2 to avoid overflow."

Complexity

O(log n) checks, O(1) space. Rotated search is O(log n) too.

Follow-ups to expect

- If each check is expensive (a full evaluation run), say so: binary search is exactly why you minimize checks.
- Rotated array with duplicates: when a\[lo\] == a\[mid\] == a\[hi\] you can only shrink both ends by one, so the worst case becomes O(n).

Java solution (compiled and tested)

    // Binary search: find the first OTA build where a regression appears.
    // Builds 1..n; isBad(b) is monotonic: false, false, ..., true, true.
    class FirstBadBuild {
        static int firstBad = 0; // test hook standing in for the real check

        static boolean isBad(int build) { return build >= firstBad; }

        static int findFirstBad(int n) {
            int lo = 1, hi = n;                  // the answer is always inside [lo, hi]
            while (lo < hi) {
                int mid = lo + (hi - lo) / 2;    // avoids int overflow of (lo + hi)
                if (isBad(mid)) hi = mid;        // mid could be the first bad build, keep it
                else lo = mid + 1;               // mid is good, the first bad build is to the right
            }
            return lo;                           // lo == hi: the first bad build
        }

        // Variant often asked next: search a sorted array that was rotated, e.g. [4,5,6,7,0,1,2].
        static int searchRotated(int[] a, int target) {
            int lo = 0, hi = a.length - 1;
            while (lo <= hi) {
                int mid = lo + (hi - lo) / 2;
                if (a[mid] == target) return mid;
                if (a[lo] <= a[mid]) {                                  // left half is sorted
                    if (a[lo] <= target && target < a[mid]) hi = mid - 1;
                    else lo = mid + 1;
                } else {                                                // right half is sorted
                    if (a[mid] < target && target <= a[hi]) lo = mid + 1;
                    else hi = mid - 1;
                }
            }
            return -1;
        }

        public static void main(String[] args) {
            firstBad = 37;
            System.out.println(findFirstBad(100));                                   // 37
            System.out.println(searchRotated(new int[]{4, 5, 6, 7, 0, 1, 2}, 0));    // 4
            System.out.println(searchRotated(new int[]{4, 5, 6, 7, 0, 1, 2}, 3));    // -1
        }
    }

### Parse telemetry and report per-vehicle stats Must know Parsing, hash map, defensive input

Why Rivian might ask it

"Basic API parsing" was reported. Expect messy input: wrong field counts, non-numeric values, out-of-order timestamps. They are watching how you handle bad data, not the happy path.

Say this while you plan

> "Before coding, let me confirm the format and what to do with bad lines. I'll assume we skip and count them. I'll keep running aggregates per vehicle rather than storing every reading, so memory is proportional to the number of vehicles. Since lines can arrive out of order, I'll only update 'latest' when the timestamp is newer."

Complexity

O(n) time over the lines; O(v) space for v vehicles.

Follow-ups to expect

- If they give JSON instead, say you'd use Jackson's `ObjectMapper.readTree` and the same validation rules.
- Streaming at scale: the same logic becomes a keyed aggregation in Kafka Streams or Flink, keyed by vehicle ID.
- Ask whether to fail loudly or skip: in production you count and alert on malformed rates.

Java solution (compiled and tested)

    import java.util.*;

    // "Basic API parsing": parse telemetry lines and report per-vehicle stats.
    // Input line format: "vehicleId,timestampSec,socPercent,speedKph". Malformed lines are skipped and counted.
    class TelemetryParser {
        // Running stats per vehicle; we never store every reading, so memory is O(vehicles).
        static class Stats {
            int count; double maxSpeed; int minSoc = Integer.MAX_VALUE; long lastTs = Long.MIN_VALUE; int lastSoc;
        }

        static int malformed = 0;

        static Map<String, Stats> parse(List<String> lines) {
            Map<String, Stats> byVehicle = new TreeMap<>(); // TreeMap gives sorted, stable output
            for (String line : lines) {
                String[] p = line.trim().split(",");
                if (p.length != 4 || p[0].isEmpty()) { malformed++; continue; } // wrong shape
                try {
                    long ts = Long.parseLong(p[1].trim());
                    int soc = Integer.parseInt(p[2].trim());
                    double speed = Double.parseDouble(p[3].trim());
                    if (soc < 0 || soc > 100 || speed < 0) { malformed++; continue; } // out of range
                    Stats s = byVehicle.computeIfAbsent(p[0].trim(), k -> new Stats());
                    s.count++;
                    s.maxSpeed = Math.max(s.maxSpeed, speed);
                    s.minSoc = Math.min(s.minSoc, soc);
                    if (ts >= s.lastTs) { s.lastTs = ts; s.lastSoc = soc; } // lines can arrive out of order
                } catch (NumberFormatException e) {
                    malformed++;                                            // non-numeric field
                }
            }
            return byVehicle;
        }

        public static void main(String[] args) {
            List<String> lines = List.of(
                "R2-001,100,80,65.5", "R2-001,160,78,110.0", "R1T-7,120,55,40",
                "R2-001,130,79,90", "bad line", "R1T-7,abc,50,10", "R1T-7,200,54,0");
            parse(lines).forEach((id, s) -> System.out.printf(
                "%s readings=%d maxSpeed=%.1f minSoc=%d latestSoc=%d%n", id, s.count, s.maxSpeed, s.minSoc, s.lastSoc));
            System.out.println("malformed=" + malformed); // 2
        }
    }

### Merge intervals and find free calendar slots Must know Sorting + sweep

Why Rivian might ask it

Rivian Assistant's first third-party integration is Google Calendar ("move my meeting"). Merging busy blocks and finding free slots is a natural interview question for that team.

Say this while you plan

> "Sort by start. Walk through: if the current interval starts after the last merged one ends, start a new block; otherwise extend the end with max. For free slots, I merge first, then walk a cursor across the day and emit gaps at least minLen long."

Complexity

O(n log n) for the sort, O(n) for the sweep.

Follow-ups to expect

- Meeting rooms II (minimum rooms): sort starts and ends separately, or use a min-heap of end times.
- Clarify whether touching intervals like \[9,10\] and \[10,11\] merge. Here they do (we use \<).

Java solution (compiled and tested)

    import java.util.*;

    // Merge overlapping intervals (e.g. charging sessions or calendar blocks), then find free slots.
    class MergeIntervals {
        static List<int[]> merge(int[][] intervals) {
            int[][] a = intervals.clone();
            Arrays.sort(a, Comparator.comparingInt(x -> x[0]));   // sort by start time
            List<int[]> out = new ArrayList<>();
            for (int[] cur : a) {
                if (out.isEmpty() || out.get(out.size() - 1)[1] < cur[0]) {
                    out.add(new int[]{cur[0], cur[1]});            // no overlap: start a new block
                } else {
                    int[] last = out.get(out.size() - 1);
                    last[1] = Math.max(last[1], cur[1]);           // overlap: extend the current block
                }
            }
            return out;
        }

        // Follow-up the assistant needs for "move my meeting": free gaps between busy blocks in [dayStart, dayEnd].
        static List<int[]> freeSlots(int[][] busy, int dayStart, int dayEnd, int minLen) {
            List<int[]> free = new ArrayList<>();
            int cursor = dayStart;
            for (int[] b : merge(busy)) {
                if (b[0] - cursor >= minLen) free.add(new int[]{cursor, b[0]}); // gap before this block
                cursor = Math.max(cursor, b[1]);
            }
            if (dayEnd - cursor >= minLen) free.add(new int[]{cursor, dayEnd});  // gap at the end of the day
            return free;
        }

        static String show(List<int[]> l) {
            StringBuilder sb = new StringBuilder();
            for (int[] x : l) sb.append(Arrays.toString(x));
            return sb.toString();
        }

        public static void main(String[] args) {
            int[][] busy = {{900, 1000}, {930, 1030}, {1300, 1400}, {1100, 1130}};
            System.out.println(show(merge(busy)));                    // [900, 1030][1100, 1130][1300, 1400]
            System.out.println(show(freeSlots(busy, 800, 1800, 30))); // [800, 900][1030, 1100][1130, 1300][1400, 1800]
        }
    }

### Rate limiter for assistant tool calls (token bucket) Must know Concurrency, design-style

Why Rivian might ask it

Practical and AI-relevant: protecting downstream vehicle or cloud APIs from a looping agent. Shows thread safety and clean design. The clock is injected so tests are deterministic.

Say this while you plan

> "I'll use a token bucket: capacity sets the burst, refill rate sets the steady rate. I'll refill lazily on each call instead of running a timer thread. Each bucket is synchronized so refill and consume are atomic, and a ConcurrentHashMap with computeIfAbsent gives one bucket per user without races. I'll inject the clock so it's testable."

Complexity

O(1) per call; O(users) space.

Follow-ups to expect

- Distributed version: keep the bucket in Redis with a Lua script so refill-and-take is atomic across servers.
- Sliding-window log is more exact but stores every timestamp; fixed window is simpler but allows bursts at the boundary.
- Agent angle: also cap retries per request (a retry budget) so a failing tool can't cause a retry storm.

Java solution (compiled and tested)

    import java.util.concurrent.ConcurrentHashMap;

    // Rate limiter for assistant tool calls: one token bucket per user (or per tool), thread safe.
    class TokenBucket {
        private final long capacity;          // maximum burst size
        private final double refillPerNano;   // tokens added per nanosecond
        private double tokens;
        private long lastRefill;

        TokenBucket(long capacity, double refillPerSecond, long nowNanos) {
            this.capacity = capacity;
            this.refillPerNano = refillPerSecond / 1_000_000_000.0;
            this.tokens = capacity;           // start full so the first burst is allowed
            this.lastRefill = nowNanos;      // inject the clock so tests are deterministic
        }

        // synchronized: refill and consume must be atomic for one bucket.
        synchronized boolean tryAcquire(long nowNanos) {
            if (nowNanos > lastRefill) {                             // ignore clock values from the past
                double added = (nowNanos - lastRefill) * refillPerNano; // lazy refill: no background thread
                tokens = Math.min(capacity, tokens + added);
                lastRefill = nowNanos;
            }
            if (tokens >= 1) { tokens -= 1; return true; }
            return false;                                            // caller should back off or queue
        }

        // Registry: one bucket per key; computeIfAbsent creates it once even under concurrency.
        static class Limiter {
            private final ConcurrentHashMap<String, TokenBucket> buckets = new ConcurrentHashMap<>();
            private final long capacity; private final double rate;
            Limiter(long capacity, double rate) { this.capacity = capacity; this.rate = rate; }
            boolean allow(String key, long nowNanos) {
                return buckets.computeIfAbsent(key, k -> new TokenBucket(capacity, rate, nowNanos)).tryAcquire(nowNanos);
            }
        }

        public static void main(String[] args) {
            Limiter lim = new Limiter(3, 1.0);       // burst of 3, then 1 call per second
            long t = System.nanoTime();
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i < 5; i++) sb.append(lim.allow("user-1", t) ? "Y" : "N");
            sb.append(" ").append(lim.allow("user-1", t + 1_000_000_000L) ? "Y" : "N"); // one second later
            sb.append(" ").append(lim.allow("user-2", t) ? "Y" : "N");                  // separate bucket
            System.out.println(sb);                  // YYYNN Y Y
        }
    }

### Top K most frequent diagnostic codes Likely Hash map + heap

Why Rivian might ask it

Fleet diagnostics and predictive maintenance are part of Rivian Unified Intelligence. Top-K is a standard medium.

Say this while you plan

> "Count with a hash map, then keep a min-heap of size k so the smallest of the top k is on top and gets evicted. That's O(n log k), better than sorting all counts when k is small."

Complexity

O(n log k) time, O(n) space for the counts.

Follow-ups to expect

- Bucket sort by frequency gives O(n).
- At fleet scale, Count-Min Sketch plus a heap gives approximate top-K in bounded memory.

Java solution (compiled and tested)

    import java.util.*;

    // Top K most frequent diagnostic trouble codes (DTCs) across the fleet. O(n log k) with a min-heap of size k.
    class TopKCodes {
        static List<String> topK(List<String> codes, int k) {
            Map<String, Integer> freq = new HashMap<>();
            for (String c : codes) freq.merge(c, 1, Integer::sum);       // count each code

            // Min-heap ordered by count; ties broken so the alphabetically larger code is evicted first.
            PriorityQueue<Map.Entry<String, Integer>> heap = new PriorityQueue<>(
                (a, b) -> !a.getValue().equals(b.getValue())
                    ? a.getValue() - b.getValue()
                    : b.getKey().compareTo(a.getKey()));
            for (Map.Entry<String, Integer> e : freq.entrySet()) {
                heap.offer(e);
                if (heap.size() > k) heap.poll();                          // drop the least frequent
            }
            LinkedList<String> out = new LinkedList<>();
            while (!heap.isEmpty()) out.addFirst(heap.poll().getKey());   // most frequent first
            return out;
        }

        public static void main(String[] args) {
            List<String> codes = List.of("P0A80", "U0100", "P0A80", "B1000", "U0100", "P0A80", "C0035");
            System.out.println(topK(codes, 2)); // [P0A80, U0100]
        }
    }

### Minimum charging stops on a road trip Likely (DP) Greedy + heap, or DP

Why Rivian might ask it

Dynamic programming was reported, and this is the EV version of LeetCode 871 (minimum refueling stops). It's a great problem to show you can give two solutions and compare them.

Say this while you plan

> "Greedy idea: drive as far as the current range allows, adding every station I pass to a max-heap. When I can't reach the next point, I 'retroactively' charge at the best station I passed. Each charge is the one that extends range most, so the count is minimal. I'll also mention the DP: dp\[s\] is the furthest reach with s stops."

Complexity

Greedy: O(n log n). DP: O(n²) time, O(n) space.

Follow-ups to expect

- Explain why the DP loops s backwards: so each station is counted at most once (same trick as 0/1 knapsack).
- Real-world twist: battery capacity is capped and charge rate tapers. Then it's a shortest-path problem on (station, charge level) states.

Java solution (compiled and tested)

    import java.util.*;

    // EV road trip: minimum charging stops to reach the destination (LeetCode 871 style).
    // target = miles to destination, startRange = miles of range at start,
    // stations[i] = {mileMarker, milesOfRangeAddedByCharging}. Assume unlimited battery capacity, as in the classic problem.
    class ChargingStops {
        // Greedy + max-heap: drive as far as possible; when stuck, retroactively charge at the best station passed.
        static int minStops(int target, int startRange, int[][] stations) {
            PriorityQueue<Integer> passed = new PriorityQueue<>(Collections.reverseOrder()); // max-heap of range gains
            long reach = startRange;     // furthest mile we can reach so far
            int stops = 0, i = 0;
            while (reach < target) {
                while (i < stations.length && stations[i][0] <= reach) passed.offer(stations[i++][1]); // reachable stations
                if (passed.isEmpty()) return -1;    // nothing left to charge at: cannot arrive
                reach += passed.poll();             // charge at the most useful station we passed
                stops++;
            }
            return stops;
        }

        // DP version to mention as the alternative: dp[s] = furthest reach with s stops. O(n^2) time, O(n) space.
        static int minStopsDp(int target, int startRange, int[][] stations) {
            int n = stations.length;
            long[] dp = new long[n + 1];
            dp[0] = startRange;
            for (int i = 0; i < n; i++)
                for (int s = i; s >= 0; s--)                 // go backwards so each station is used at most once
                    if (dp[s] >= stations[i][0]) dp[s + 1] = Math.max(dp[s + 1], dp[s] + stations[i][1]);
            for (int s = 0; s <= n; s++) if (dp[s] >= target) return s;
            return -1;
        }

        public static void main(String[] args) {
            int[][] st = {{10, 60}, {20, 30}, {30, 30}, {60, 40}};
            System.out.println(minStops(100, 10, st) + " " + minStopsDp(100, 10, st)); // 2 2
            System.out.println(minStops(100, 1, new int[][]{{10, 100}}));                // -1
        }
    }

### Order OTA module updates by dependency Likely Graph, topological sort

Why Rivian might ask it

Course Schedule in a Rivian costume. Rivian ships over-the-air updates across many modules, so dependency ordering and cycle detection are very natural.

Say this while you plan

> "This is a topological sort. I'll build in-degrees and a dependents list, start with modules that have no prerequisites, and peel them off. If I finish with fewer modules than I started with, there's a cycle and no valid order exists."

Complexity

O(V + E) time and space (plus log V for the deterministic priority queue).

Follow-ups to expect

- DFS with three colors (unvisited, visiting, done) also detects cycles.
- Ask: can independent modules update in parallel? Then process the ready set level by level.

Java solution (compiled and tested)

    import java.util.*;

    // Topological sort (Kahn's algorithm): order ECU / module updates so dependencies install first.
    // Returns an empty list if there is a cycle, which means no valid order exists.
    class OtaUpdateOrder {
        static List<String> order(Map<String, List<String>> dependsOn) {
            Map<String, Integer> indegree = new HashMap<>();
            Map<String, List<String>> dependents = new HashMap<>();   // edge: dependency -> module that needs it
            for (var e : dependsOn.entrySet()) {
                indegree.putIfAbsent(e.getKey(), 0);
                for (String dep : e.getValue()) {
                    indegree.putIfAbsent(dep, 0);
                    indegree.merge(e.getKey(), 1, Integer::sum);       // one more prerequisite for this module
                    dependents.computeIfAbsent(dep, k -> new ArrayList<>()).add(e.getKey());
                }
            }
            // PriorityQueue instead of a plain queue makes the output deterministic (alphabetical among ready modules).
            PriorityQueue<String> ready = new PriorityQueue<>();
            indegree.forEach((m, d) -> { if (d == 0) ready.add(m); });
            List<String> out = new ArrayList<>();
            while (!ready.isEmpty()) {
                String m = ready.poll();
                out.add(m);
                for (String next : dependents.getOrDefault(m, List.of()))
                    if (indegree.merge(next, -1, Integer::sum) == 0) ready.add(next); // all prerequisites done
            }
            return out.size() == indegree.size() ? out : List.of();   // leftover nodes mean a cycle
        }

        public static void main(String[] args) {
            Map<String, List<String>> deps = new HashMap<>();
            deps.put("infotainment", List.of("gateway", "assistant-model"));
            deps.put("assistant-model", List.of("gateway"));
            deps.put("adas", List.of("gateway"));
            System.out.println(order(deps)); // [gateway, adas, assistant-model, infotainment]
            deps.put("gateway", List.of("infotainment"));
            System.out.println(order(deps)); // [] (cycle)
        }
    }

### Shortest drive time between two places Likely Graph, Dijkstra

Why Rivian might ask it

Navigation and point-to-point autonomy make routing a natural ask.

Say this while you plan

> "Edge weights are non-negative minutes, so Dijkstra works. I'll keep a min-heap of (node, distance), skip stale entries, and return as soon as I pop the destination, because its distance is final at that point."

Complexity

O((V + E) log V) time, O(V + E) space.

Follow-ups to expect

- Unweighted graph: plain BFS is enough.
- A\* with straight-line distance as the heuristic is what real routing engines build on.
- Negative weights (for example regenerative braking downhill as 'negative energy'): use Bellman-Ford.

Java solution (compiled and tested)

    import java.util.*;

    // Shortest drive time between two points on a road graph (Dijkstra, non-negative weights).
    class RouteDijkstra {
        record Edge(int to, int minutes) {}

        static int shortest(List<List<Edge>> graph, int src, int dst) {
            int[] dist = new int[graph.size()];
            Arrays.fill(dist, Integer.MAX_VALUE);
            dist[src] = 0;
            PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[1])); // {node, distance}
            pq.offer(new int[]{src, 0});
            while (!pq.isEmpty()) {
                int[] cur = pq.poll();
                int u = cur[0];
                if (cur[1] > dist[u]) continue;          // stale entry: a shorter path was already found
                if (u == dst) return cur[1];             // first time we pop dst, it is final
                for (Edge e : graph.get(u)) {
                    int nd = cur[1] + e.minutes();
                    if (nd < dist[e.to()]) { dist[e.to()] = nd; pq.offer(new int[]{e.to(), nd}); }
                }
            }
            return -1;                                   // unreachable
        }

        public static void main(String[] args) {
            int n = 4;
            List<List<Edge>> g = new ArrayList<>();
            for (int i = 0; i < n; i++) g.add(new ArrayList<>());
            int[][] roads = {{0, 1, 10}, {0, 2, 3}, {2, 1, 4}, {1, 3, 2}, {2, 3, 15}};
            for (int[] r : roads) { g.get(r[0]).add(new Edge(r[1], r[2])); g.get(r[1]).add(new Edge(r[0], r[2])); }
            System.out.println(shortest(g, 0, 3)); // 9  (0 -> 2 -> 1 -> 3)
        }
    }

### Sliding window: longest unique substring, and window max Likely Two pointers, monotonic deque

Why Rivian might ask it

Sliding windows show up in nearly every medium set, and windowed max over sensor readings is a natural vehicle framing.

Say this while you plan

> "For the substring, I keep the last index of each character and move the left edge past any repeat inside the window. For the window max, I keep a deque of indexes whose values decrease, so the front is always the current max, and I drop indexes that left the window."

Complexity

Both O(n) time.

Follow-ups to expect

- Explain why the deque is amortized O(1): each index is added once and removed once.

Java solution (compiled and tested)

    import java.util.*;

    // Two sliding-window classics.
    class SlidingWindow {
        // 1) Longest substring without repeating characters. O(n).
        static int longestUnique(String s) {
            Map<Character, Integer> lastSeen = new HashMap<>();
            int best = 0, left = 0;
            for (int right = 0; right < s.length(); right++) {
                char c = s.charAt(right);
                Integer prev = lastSeen.get(c);
                if (prev != null && prev >= left) left = prev + 1; // jump past the earlier copy
                lastSeen.put(c, right);
                best = Math.max(best, right - left + 1);
            }
            return best;
        }

        // 2) Max of every window of size k (e.g. peak battery temperature per 5-sample window). Monotonic deque, O(n).
        static int[] windowMax(int[] a, int k) {
            int[] out = new int[a.length - k + 1];
            Deque<Integer> dq = new ArrayDeque<>();                        // indexes; values decreasing front to back
            for (int i = 0; i < a.length; i++) {
                if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst(); // front index left the window
                while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast(); // smaller values can never be max
                dq.offerLast(i);
                if (i >= k - 1) out[i - k + 1] = a[dq.peekFirst()];
            }
            return out;
        }

        public static void main(String[] args) {
            System.out.println(longestUnique("abcabcbb"));                                    // 3
            System.out.println(Arrays.toString(windowMax(new int[]{31, 33, 30, 35, 34, 29, 28}, 3))); // [33, 35, 35, 35, 34]
        }
    }

### Time-based key-value store for vehicle signals Likely TreeMap floor lookup

Why Rivian might ask it

"What was the drive mode at the moment of the event?" is how debugging telemetry works. Good test of knowing Java's TreeMap API.

Say this while you plan

> "Per key I keep a TreeMap from timestamp to value. A read is floorEntry(ts): the latest value at or before that time. Writes and reads are both O(log n)."

Complexity

O(log n) per set and get.

Follow-ups to expect

- If timestamps always arrive increasing, an ArrayList plus binary search is lighter than a TreeMap.
- Concurrency: ConcurrentSkipListMap is the thread-safe sorted map.

Java solution (compiled and tested)

    import java.util.*;

    // Time-based key-value store (LeetCode 981 style): latest vehicle signal value at or before a timestamp.
    class TimeMap {
        // TreeMap per key gives floorEntry in O(log n): "the value as of time t".
        private final Map<String, TreeMap<Long, String>> store = new HashMap<>();

        void set(String key, String value, long ts) {
            store.computeIfAbsent(key, k -> new TreeMap<>()).put(ts, value);
        }

        String get(String key, long ts) {
            TreeMap<Long, String> versions = store.get(key);
            if (versions == null) return "";
            Map.Entry<Long, String> e = versions.floorEntry(ts); // greatest timestamp <= ts
            return e == null ? "" : e.getValue();
        }

        public static void main(String[] args) {
            TimeMap m = new TimeMap();
            m.set("drive_mode", "all-purpose", 10);
            m.set("drive_mode", "sport", 25);
            System.out.println(m.get("drive_mode", 5) + "|" + m.get("drive_mode", 20) + "|" + m.get("drive_mode", 30)); // |all-purpose|sport
        }
    }

### Design-style: in-car assistant tool router Must know for an AI role OOP, validation, safety policy, timeouts

Why Rivian might ask it

One report mentions an object-oriented problem tied to the team's codebase. For an AI/assistant role, this is the problem closest to the actual job: the model proposes, the system decides.

Say this while you plan

> "I'll model each tool as a typed contract: name, required arguments, and whether it's allowed while driving. The router validates the call before anything runs: unknown tool, missing argument, or a safety-policy block all fail fast with a clear reason that goes back to the model. Execution runs on a pool with a timeout so a slow vehicle API can't hang the conversation, and every decision is written to an audit log keyed by request ID."

Complexity

O(1) dispatch plus the tool's own cost.

Follow-ups to expect

- Add idempotency keys for actions that change state, so a retry doesn't run them twice.
- Add a confirmation step for high-impact actions (unlocking, opening the frunk) before running them.
- Explain that tool results go back to the model as data, never as instructions (prompt-injection defense).

Java solution (compiled and tested)

    import java.util.*;
    import java.util.concurrent.*;
    import java.util.function.Function;

    // Design-style coding: a tiny in-car assistant tool registry and dispatcher.
    // Shows typed tool contracts, argument validation, a driving-state safety policy, timeouts, and an audit trail.
    class ToolRouter {
        enum VehicleState { PARKED, DRIVING }

        // A tool declares its required arguments and whether it is allowed while driving.
        record Tool(String name, Set<String> requiredArgs, boolean allowedWhileDriving,
                    Function<Map<String, String>, String> handler) {}

        record Result(boolean ok, String message) {}

        private final Map<String, Tool> tools = new ConcurrentHashMap<>();
        private final ExecutorService pool = Executors.newFixedThreadPool(4);
        private final List<String> audit = Collections.synchronizedList(new ArrayList<>()); // every decision is traceable
        private final long timeoutMs;

        ToolRouter(long timeoutMs) { this.timeoutMs = timeoutMs; }

        void register(Tool t) {
            if (tools.putIfAbsent(t.name(), t) != null) throw new IllegalArgumentException("duplicate tool " + t.name());
        }

        // The model proposes a call; the router decides whether it may run. The model never calls vehicle APIs directly.
        Result dispatch(String requestId, String toolName, Map<String, String> args, VehicleState state) {
            Tool t = tools.get(toolName);
            if (t == null) return log(requestId, new Result(false, "unknown tool " + toolName));       // hallucinated tool
            for (String a : t.requiredArgs())
                if (!args.containsKey(a)) return log(requestId, new Result(false, "missing arg " + a)); // bad arguments
            if (state == VehicleState.DRIVING && !t.allowedWhileDriving())
                return log(requestId, new Result(false, toolName + " is blocked while driving"));        // safety policy
            Future<String> f = pool.submit(() -> t.handler().apply(args));
            try {
                return log(requestId, new Result(true, f.get(timeoutMs, TimeUnit.MILLISECONDS)));
            } catch (TimeoutException e) {
                f.cancel(true);                                                  // do not leave work running
                return log(requestId, new Result(false, toolName + " timed out"));
            } catch (InterruptedException | ExecutionException e) {
                return log(requestId, new Result(false, toolName + " failed: " + e.getCause()));
            }
        }

        private Result log(String requestId, Result r) {
            audit.add(requestId + " ok=" + r.ok() + " " + r.message());
            return r;
        }

        void shutdown() { pool.shutdownNow(); }

        public static void main(String[] args) {
            ToolRouter r = new ToolRouter(200);
            r.register(new Tool("set_cabin_temp", Set.of("celsius"), true, a -> "cabin set to " + a.get("celsius")));
            r.register(new Tool("show_gear_guard_video", Set.of(), false, a -> "playing video"));
            r.register(new Tool("slow_lookup", Set.of(), true, a -> {
                try { Thread.sleep(1000); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                return "late";
            }));
            System.out.println(r.dispatch("r1", "set_cabin_temp", Map.of("celsius", "21"), VehicleState.DRIVING).message());
            System.out.println(r.dispatch("r2", "show_gear_guard_video", Map.of(), VehicleState.DRIVING).message());
            System.out.println(r.dispatch("r3", "set_cabin_temp", Map.of(), VehicleState.PARKED).message());
            System.out.println(r.dispatch("r4", "open_frunk_now", Map.of(), VehicleState.PARKED).message());
            System.out.println(r.dispatch("r5", "slow_lookup", Map.of(), VehicleState.PARKED).message());
            r.shutdown();
        }
    }

### Valid brackets Warm-up Stack

Why Rivian might ask it

"The Brackets Problem" appears in question banks for Rivian. Five-minute warm-up, often used to start a round.

Say this while you plan

> "Push the closer I expect for each opener; on a closer, it must match the top of the stack. At the end the stack must be empty."

Complexity

O(n) time, O(n) space.

Java solution (compiled and tested)

    import java.util.*;

    // Valid brackets with a stack: useful for checking that a model's JSON-ish tool arguments are balanced.
    class Brackets {
        static boolean isValid(String s) {
            Deque<Character> stack = new ArrayDeque<>();
            for (char c : s.toCharArray()) {
                switch (c) {
                    case '(' -> stack.push(')');   // push the closer we expect to see
                    case '[' -> stack.push(']');
                    case '{' -> stack.push('}');
                    case ')', ']', '}' -> { if (stack.isEmpty() || stack.pop() != c) return false; }
                    default -> { }                 // ignore every other character
                }
            }
            return stack.isEmpty();                // leftover openers mean unbalanced
        }

        public static void main(String[] args) {
            System.out.println(isValid("{\"tool\":\"set_temp\",\"args\":[{\"zone\":1}]}")); // true
            System.out.println(isValid("{[}]"));                                            // false
        }
    }

### Implement a sort from scratch (merge sort) Warm-up Divide and conquer

Why Rivian might ask it

A Rivian candidate reported "implement a sorting algorithm from scratch". Merge sort is the safest to write correctly under pressure.

Say this while you plan

> "Merge sort: split in half, sort each half, merge. I allocate the temp buffer once, and I skip the merge when the halves are already in order. Using \<= in the merge keeps it stable."

Complexity

O(n log n) always; O(n) extra space.

Follow-ups to expect

- Quick sort is in-place and usually faster, but O(n²) worst case without a random pivot.
- Java's own Arrays.sort uses dual-pivot quick sort for primitives and TimSort for objects.

Java solution (compiled and tested)

    import java.util.Arrays;

    // "Implement a sort from scratch" (reported at Rivian). Merge sort: O(n log n) always, stable, O(n) extra space.
    class MergeSort {
        static void sort(int[] a) {
            if (a.length < 2) return;
            int[] tmp = new int[a.length];   // allocate the buffer once, not per call
            sort(a, tmp, 0, a.length - 1);
        }

        private static void sort(int[] a, int[] tmp, int lo, int hi) {
            if (lo >= hi) return;
            int mid = lo + (hi - lo) / 2;
            sort(a, tmp, lo, mid);
            sort(a, tmp, mid + 1, hi);
            if (a[mid] <= a[mid + 1]) return;            // already in order: skip the merge
            System.arraycopy(a, lo, tmp, lo, hi - lo + 1);
            int i = lo, j = mid + 1;
            for (int k = lo; k <= hi; k++) {
                if (i > mid) a[k] = tmp[j++];             // left half used up
                else if (j > hi) a[k] = tmp[i++];         // right half used up
                else if (tmp[j] < tmp[i]) a[k] = tmp[j++];
                else a[k] = tmp[i++];                     // <= keeps equal elements in order (stable)
            }
        }

        public static void main(String[] args) {
            int[] a = {5, 2, 9, 1, 5, 6, -3};
            sort(a);
            System.out.println(Arrays.toString(a)); // [-3, 1, 2, 5, 5, 6, 9]
        }
    }

## Java patterns to have at your fingertips

    // Counting
    Map<String, Integer> freq = new HashMap<>();
    freq.merge(key, 1, Integer::sum);                  // increment
    map.computeIfAbsent(k, x -> new ArrayList<>()).add(v); // group by

    // Heaps
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
    PriorityQueue<int[]> byDist = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));

    // Stack and queue: use ArrayDeque, not Stack
    Deque<Integer> stack = new ArrayDeque<>(); stack.push(x); stack.pop(); stack.peek();
    Deque<Integer> queue = new ArrayDeque<>(); queue.offer(x); queue.poll();

    // Sorted map: floor/ceiling lookups in O(log n)
    TreeMap<Long, String> tm = new TreeMap<>();
    tm.floorEntry(t); tm.ceilingKey(t); tm.headMap(t, true);

    // Sorting
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[0]));
    list.sort(Comparator.comparing(Person::age).thenComparing(Person::name));

    // Binary search template (first true)
    int lo = 0, hi = n;            // answer in [lo, hi]
    while (lo < hi) { int mid = lo + (hi - lo) / 2; if (ok(mid)) hi = mid; else lo = mid + 1; }

    // Concurrency basics
    ConcurrentHashMap<String, Long> counts = new ConcurrentHashMap<>();
    counts.merge(key, 1L, Long::sum);              // atomic per key
    ExecutorService pool = Executors.newFixedThreadPool(4);
    Future<String> f = pool.submit(task); f.get(200, TimeUnit.MILLISECONDS);

    // Records for small immutable data (Java 16+)
    record Edge(int to, int weight) {}

## AI and vehicle questions that may come up

Short read-aloud answers in case the coding interviewer goes one level into the domain.

### How would you make the assistant's tool calls reliable?

> The model proposes and the system decides. Every vehicle function is a typed tool with a schema, and a router validates arguments, checks the vehicle state, for example blocking video while driving, and asks for confirmation on high-impact actions. Calls have timeouts and idempotency keys, results go back to the model as data, and every step is traced with one request ID. Then I gate releases on an evaluation set that checks the right tool was called with the right arguments across multi-turn conversations.

### On-device versus cloud models?

> On R2 the assistant can run fully offline, so I'd route by need: on-device models for vehicle control, wake word and anything that must work without signal or within tight latency; frontier cloud models for open-ended questions and multi-step planning when connected. The important part is one tool contract and one evaluation set across both paths, so behavior doesn't silently differ when the car loses coverage.

### What is CAN, in one breath?

> CAN, the Controller Area Network, is the bus that vehicle electronic control units use to talk to each other. It's a broadcast, priority-based bus: each message has an ID, lower IDs win arbitration, and payloads are small, eight bytes in classic CAN and up to sixty-four in CAN FD. Rivian's newer zonal architecture reduces the number of ECUs and uses Ethernet for higher-bandwidth links, but CAN is still common for control messages. I haven't worked on CAN directly; my side would be the software and AI layers above it.

### How would you test an assistant before an over-the-air release?

> Three layers. Deterministic checks on tool selection and arguments over a golden set of multi-turn conversations, including mid-conversation changes of mind. Model-based judges for answer quality, calibrated against human labels. And a staged rollout: internal fleet, then a small percentage, with online scoring on sampled traces and a fast rollback. That's the platform I built at Expedia, applied to a car.

## Back-to-back day plan

- **Night before:** write LRU cache, merge intervals and charging stops from scratch in a plain editor without autocomplete. Time each to under 15 minutes.
- **Morning:** read the "say this" lines for the top five out loud. Skim the Java patterns block.
- **Ten minutes before:** water, quiet room, IDE or HackerRank tab open, this page in another window.
- **Between rounds:** one deep breath, then switch modes. Open the hiring manager guide and read "Tell me about yourself" and "Why Rivian" once. Don't replay the coding round in your head; if it went badly, the HM round is a fresh start.
- **If the HM asks how coding went:** "I enjoyed it. We did \[problem\]; I got to a working solution and talked through \[optimization\]." Keep it short and positive.

## Sources

- [Interview Query: Rivian software engineer interview guide](https://www.interviewquery.com/guides/rivian-software-engineer) (aggregated candidate reports, updated November 2026)
- [Glassdoor: Rivian interview report](https://www.glassdoor.com/Interview/Rivian-Interview-E630579-RVW96900533.htm), [another report](https://www.glassdoor.com/Interview/Rivian-Interview-E630579-RVW91327155.htm), [and another](https://www.glassdoor.com/Interview/Rivian-Interview-E630579-RVW43203359.htm)
- [Rivian: Autonomy & AI Day](https://rivian.com/stories/rivian-autonomy-ai-day) and [InsideEVs: Rivian Assistant](https://insideevs.com/news/795539/rivian-assistant-launch-r1-r2-2026/) for the domain framing
- Reports are a mix of roles and years; treat them as signals, not a guaranteed format. The domain framings of standard problems are my own.
