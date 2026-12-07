# Karat Interview Prep

Made 30 Nov 2026 for a Karat round the same morning. Company unknown. All code is Java 21, compiled and run with the sample inputs shown in each `main`.

1.  [The last five minutes](#last5)
2.  [Format and how to behave](#format)
3.  [Scripts for each stage](#scripts)
4.  [Rapid-fire design answers](#rapid)
5.  [Pattern cheat sheet](#patterns)
6.  [10 known Karat problems in Java](#problems)
7.  [Java gotchas](#java)

## The last five minutes

- **Talk the whole time.** Karat scores what the interviewer hears. Silence scores nothing.
- **Get Part 1 working fast.** Karat questions have 2 to 4 parts, and how many parts you finish is a big part of the score. A simple, correct solution beats a clever, unfinished one. Optimize only when asked or when it's free.
- **Run the code.** The editor runs code. Print the sample output early, and test with the provided inputs before you say "done".
- **State complexity** for every part without being asked, in one sentence.
- **Rapid-fire questions are short:** about 2 minutes each. Answer in 3 to 5 sentences, lead with the answer, name one trade-off, then stop and let them move on.
- Setup: Java selected in the editor, quiet room, headphones, water, a blank sheet of paper. Camera on. The interviewer may not be from the hiring company: be just as warm.

## Format and how to behave

| Stage                                       | Time                                                       | What they score                                                                                              |
|---------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Intro                                       | 2 to 5 min                                                 | Not scored much. Keep it to 30 seconds.                                                                      |
| Rapid-fire domain / system design questions | about 15 to 20 min, 4 to 6 questions                       | Breadth and accuracy. They have a rubric of key points per question; hit the main ones and name a trade-off. |
| Coding                                      | about 35 to 40 min, 1 or 2 problems with progressive parts | Parts completed, correctness, code quality, testing, communication, complexity.                              |
| Your questions                              | 2 to 5 min                                                 | Not scored. Ask about the role's next steps.                                                                 |

Karat interviewers follow a script and usually **cannot give big hints**. If they ask a question, it is often a nudge: take it. If you get stuck, say your best idea aloud and start coding the brute force. A full redo or second attempt is sometimes offered; it's fine to accept if this goes badly.

The coding loop for each part: **restate, clarify 1 or 2 edge cases, state the approach and complexity, code, run the sample, fix, state complexity again, move on.** Aim for under 15 minutes on Part 1.

## Scripts for each stage

### Intro (30 seconds)

Hi, I'm Vinit. I'm a staff-level engineer, most recently at Expedia, where I led the backend for our AI trip-planning agents and the evaluation platform we used to ship them safely. Before that I spent several years at Oracle building the Oracle Digital Assistant and mobile backend platform. So my background is distributed backend systems, and over the last few years, agentic AI in production. Happy to jump in.

### Starting a coding part

Let me restate it to make sure I've got it: ... A couple of quick questions. Can the input be empty? Are names case-sensitive? Is the input already sorted by time? ... OK. My plan is to build a hash map from name to state in one pass, which is O(n) time and O(n) space. I'll code that, then run it on the sample.

### When you're stuck

I'm going to get a straightforward version working first, which is O(n squared), and then see if I can do better. ... I think the repeated work here is that I'm rescanning the list, so a hash map or sorting should remove it.

### When a test fails

The output has Paul twice, so I'm not de-duplicating. I'll switch this list to a set. Let me rerun.

### Finishing a part

That matches the expected output. Edge cases: an empty list returns two empty lists, and a person seen only once is handled by the default. Time is O(n log n) because of the sort, space O(n). Ready for the next part.

### Questions to ask at the end

- What are the next steps after this round, and how soon do you share results with the team?
- Is there anything in my answers today you'd like me to expand on?

## Rapid-fire design answers (read aloud)

Karat's first segment usually asks short scenario questions about the role's domain. These cover the most common backend ones. Lead with the first sentence; the rest is depth if they let you continue.

### A page in your web app has become slow for users. How do you investigate?

First I'd scope it: is it every user or one region, one endpoint or all of them, and did it start with a deploy or a traffic change. Then I'd follow the request path with data, not guesses. I'd look at p50 and p99 latency per hop in our traces, so I can see whether the time is in the browser, the CDN, the API, or the database. On the backend the usual suspects are a slow query or missing index, an N+1 call pattern, a cache whose hit rate dropped, connection-pool exhaustion, or a downstream dependency that got slower. On the front end it's bundle size and render-blocking calls. Once I find the hop, I fix the cause, add an alert on that latency, and if a deploy caused it I roll back first and debug second.

### A read-heavy service is falling over as traffic grows. How do you scale it?

Read-heavy is the easy case. First, cache: a CDN for anything static or public, and Redis in front of the database for hot keys, with a TTL plus invalidation on write. Second, add read replicas and route reads there, accepting a little replication lag, and keep read-your-own-writes on the primary where users would notice. Third, make the service tier stateless so I can scale it horizontally behind a load balancer. Only if the data itself outgrows one primary would I shard, by a key that spreads load evenly, like user ID. I'd watch cache hit rate and replica lag as the two key metrics.

### SQL or NoSQL for a new service?

I start from the access patterns and consistency needs, not the technology. If the data is relational, I need multi-row transactions, or I don't yet know all the queries, I pick Postgres, because it's flexible and scales a long way. I pick a key-value or wide-column store like DynamoDB or Cassandra when the access pattern is simple and known, like get-by-key at very high write volume, and I need horizontal scale more than joins. For payments or anything with money, I want strong consistency and transactions, so SQL. Often the real answer is both: Postgres as the source of truth and a cache or search index beside it.

### How would you design a URL shortener, at a high level?

Two APIs: create a short code for a long URL, and redirect a code to its URL. Reads outnumber writes about a hundred to one, so I design for reads. To create codes, I take a unique ID from a counter or a Snowflake-style generator and base62-encode it, so seven characters give me over three trillion codes with no collisions. I store code to URL in a key-value store, put Redis in front of it for hot codes, and return a 302 redirect if we want click analytics or a 301 if we want browsers to cache. Analytics go onto a queue asynchronously, so the redirect path stays fast. I'd add rate limiting on create to stop abuse.

### What is a cache stampede, and how do you prevent it?

It happens when a hot key expires and thousands of requests miss at once and all hit the database together. I prevent it three ways: request coalescing, so only one request rebuilds the key while the others wait for it; jittered TTLs, so keys don't all expire at the same moment; and for very hot keys, refreshing in the background before expiry, so users never see the miss.

### How do you make a message consumer safe when the queue delivers at least once?

I assume every message can arrive twice, so I make the handler idempotent. Each message carries an idempotency key, and I record processed keys in the same transaction as the side effect, or use a unique constraint so a duplicate insert fails harmlessly. For ordering I partition by entity ID so one entity's events go to one consumer in order. Messages that keep failing go to a dead-letter queue with an alert, instead of blocking the partition.

### How would you rate-limit an API?

I'd use a token bucket per client: a bucket holds up to N tokens, refills at a fixed rate, and each request takes one. It allows short bursts but caps the average rate. With many API servers, I keep the counters in Redis and update them with an atomic Lua script, so the limit is global. I return 429 with a Retry-After header. For fairness between tenants I'd limit per tenant and per endpoint, and give expensive endpoints a lower limit.

### How do you deploy without downtime?

Stateless services behind a load balancer, rolled out gradually: a canary takes a few percent of traffic first, and I compare its error rate and latency with the baseline before I go wider. Health checks keep the load balancer from sending traffic to instances that aren't ready, and connections drain before old instances stop. Database changes follow expand and contract: add the new column first, deploy code that writes both, backfill, switch reads, and only then drop the old column. Feature flags let me turn a feature off without a redeploy.

### Explain the CAP theorem in practical terms.

When the network partitions, a distributed system has to choose between consistency, meaning every read sees the latest write, and availability, meaning every request gets an answer. Partitions will happen, so the real choice is what you do during one. A payment ledger chooses consistency: it's better to reject a request than to double-spend. A shopping cart or a feed chooses availability and reconciles later. Day to day, the more useful trade-off is latency versus consistency, which is what PACELC adds.

### What happens when you type a URL into a browser and press enter?

The browser resolves the domain through DNS, checking its caches first. It opens a TCP connection to that IP, or QUIC for HTTP/3, and does a TLS handshake to agree keys and verify the certificate. It sends the HTTP request, which usually lands on a CDN or a load balancer that routes it to an application server. The server may hit a cache or a database and returns HTML. The browser parses it, fetches CSS, JavaScript and images, often in parallel and from the CDN, builds the DOM and render tree, and paints the page.

### How do you know a service is healthy in production?

I measure the four golden signals: latency, traffic, errors and saturation, ideally per endpoint and at p99, not just the average. I set SLOs from what users need, like 99.9 percent of requests under 300 milliseconds, and alert on error-budget burn rate rather than on raw CPU, so alerts mean user pain. Distributed tracing with a correlation ID across services tells me where the time goes, and structured logs let me drill into one request. Every alert has a runbook.

### How would you add an LLM feature to a product safely? (likely given your background)

I treat the model as an unreliable dependency. Inputs and tool calls go through a gateway that enforces auth, rate limits and per-tenant budgets. Outputs are validated against a schema, and anything with side effects, like a booking or payment, needs a deterministic check or human confirmation. Before launch I build an evaluation set from real conversations and gate releases on it, the way we did at Expedia, and in production I log traces, sample them for quality review, and keep a fallback path when the model is slow or down.

### Consistent hashing: what is it and why use it?

Keys and servers are placed on the same hash ring, and each key belongs to the next server clockwise. When I add or remove a server, only the keys next to it move, about one over N of the data, instead of nearly everything moving as with hash mod N. Virtual nodes, many points per server, smooth out uneven load. It's used in distributed caches and in databases like Cassandra and DynamoDB.

### A database index: when does it help and when does it hurt?

An index, usually a B-tree, turns a full table scan into a log-n lookup for the columns in a WHERE, JOIN or ORDER BY. It costs extra writes and storage, because every insert and update must also update the index, so on a write-heavy table I index only what queries need. Column order matters in a composite index: it serves queries on its leftmost prefix. I check with EXPLAIN that the planner actually uses it.

## Pattern cheat sheet

| If you see                        | Reach for                                   | Java                                                                                     |
|-----------------------------------|---------------------------------------------|------------------------------------------------------------------------------------------|
| Count, group, "who did X", pairs  | HashMap of name to list/set/count           | `map.computeIfAbsent(k, x -> new ArrayList<>()).add(v)`, `map.merge(k, 1, Integer::sum)` |
| Times like 0930 or "9:30"         | Convert to minutes, sort, sliding window    | `h*60+m`; two pointers                                                                   |
| Intervals, meetings               | Sort by start, merge, sweep                 | `Arrays.sort(a, Comparator.comparingInt(x -> x[0]))`                                     |
| Grid, regions, reachability       | BFS / DFS with a visited array              | `ArrayDeque<int[]>`, direction array                                                     |
| Shortest path, unweighted         | BFS; weighted: Dijkstra                     | `PriorityQueue<int[]>`                                                                   |
| Parent/child, prerequisites       | Adjacency map, BFS, topological sort (Kahn) | indegree map + queue                                                                     |
| Parsing strings, logs, CSV        | split, trim, parse; a stack for nesting     | `s.split(",")`, `Integer.parseInt`                                                       |
| Longest common run, edit distance | 2D DP table                                 | `int[][] dp`                                                                             |
| Top K, scheduling                 | Heap                                        | `PriorityQueue` with comparator                                                          |

## 10 known Karat problems in Java

These are the multi-part problems most often reported from Karat rounds. Even if you get a different one, the shape is the same: Part 1 is a hash map or a simple scan, and later parts add a sort, a graph search, or DP.

### 1. Badge access records (very common)

Part 1: who exited without entering and who entered without exiting. Part 2: who badged in 3 or more times within one hour. Watch out for HHMM times: convert to minutes before subtracting.

### Java solution

    import java.util.*;

    // Karat classic: badge records. Part 1 = mismatched enter/exit. Part 2 = 3+ badge-ins within one hour.
    public class BadgeAccess {

        // Part 1: records are [name, "enter"|"exit"] in time order. Everyone starts (and should end) outside.
        // Return two lists: people who exited without entering, and people who entered without exiting.
        static List<List<String>> mismatches(String[][] records) {
            Map<String, Boolean> inside = new HashMap<>();      // name -> currently inside?
            Set<String> exitNoEnter = new TreeSet<>();           // TreeSet keeps output sorted and de-duplicated
            Set<String> enterNoExit = new TreeSet<>();
            for (String[] r : records) {
                String name = r[0];
                boolean in = inside.getOrDefault(name, false);
                if (r[1].equals("enter")) {
                    if (in) enterNoExit.add(name);               // entered twice in a row: missed an exit
                    inside.put(name, true);
                } else {
                    if (!in) exitNoEnter.add(name);              // exited while outside: missed an entry
                    inside.put(name, false);
                }
            }
            // Anyone still inside at the end never exited
            for (Map.Entry<String, Boolean> e : inside.entrySet())
                if (e.getValue()) enterNoExit.add(e.getKey());
            return List.of(new ArrayList<>(exitNoEnter), new ArrayList<>(enterNoExit));
        }

        // Part 2: records are [name, "HHMM"] (unsorted, same day). Find who badged 3+ times in any
        // window of 60 minutes inclusive (e.g. 0900 and 1000 count), and return those times.
        static Map<String, List<String>> frequentBadgers(String[][] records) {
            Map<String, List<Integer>> times = new HashMap<>();  // name -> minutes since midnight
            for (String[] r : records) {
                int t = Integer.parseInt(r[1]);
                int minutes = (t / 100) * 60 + t % 100;          // "0930" -> 570; never subtract HHMM directly
                times.computeIfAbsent(r[0], k -> new ArrayList<>()).add(minutes);
            }
            Map<String, List<String>> result = new TreeMap<>();
            for (Map.Entry<String, List<Integer>> e : times.entrySet()) {
                List<Integer> ts = e.getValue();
                Collections.sort(ts);                            // sort so we can slide a window
                int left = 0;
                for (int right = 0; right < ts.size(); right++) {
                    while (ts.get(right) - ts.get(left) > 60) left++;   // shrink window to <= 60 minutes
                    if (right - left + 1 >= 3) {
                        // Extend right as far as the window allows, to report the whole burst
                        int end = right;
                        while (end + 1 < ts.size() && ts.get(end + 1) - ts.get(left) <= 60) end++;
                        List<String> out = new ArrayList<>();
                        for (int i = left; i <= end; i++) out.add(String.format("%02d%02d", ts.get(i) / 60, ts.get(i) % 60));
                        result.put(e.getKey(), out);
                        break;                                   // first qualifying window is enough
                    }
                }
            }
            return result;
        }
        // Time O(n log n) for the sort; space O(n).

        public static void main(String[] a) {
            String[][] r1 = {{"Martha","exit"},{"Paul","enter"},{"Martha","enter"},{"Martha","exit"},
                             {"Jennifer","enter"},{"Paul","enter"},{"Curtis","enter"},{"Paul","exit"},
                             {"Martha","enter"},{"Martha","exit"},{"Jennifer","exit"}};
            System.out.println(mismatches(r1));   // [[Martha], [Curtis, Paul]]
            String[][] r2 = {{"Paul","1355"},{"Jennifer","1910"},{"John","830"},{"Paul","1315"},{"John","835"},
                             {"Paul","1405"},{"Paul","1630"},{"John","855"},{"John","915"},{"John","930"},
                             {"Jennifer","1335"},{"Jennifer","730"},{"John","1630"}};
            System.out.println(frequentBadgers(r2)); // {John=[0830, 0835, 0855, 0915, 0930], Paul=[1315, 1355, 1405]}
        }
    }

### 2. Parent and child relationships (very common)

Part 1: people with zero parents and with exactly one parent. Part 2: do two people share an ancestor. Part 3: the earliest (farthest) ancestor.

### Java solution

    import java.util.*;

    // Karat classic: parent-child pairs [parent, child]. Three progressive parts.
    public class FamilyTree {

        // Build child -> set of parents. One pass over the edges.
        static Map<Integer, Set<Integer>> parentsOf(int[][] pairs) {
            Map<Integer, Set<Integer>> parents = new HashMap<>();
            for (int[] p : pairs) {
                parents.computeIfAbsent(p[0], k -> new HashSet<>());      // make sure roots appear too
                parents.computeIfAbsent(p[1], k -> new HashSet<>()).add(p[0]);
            }
            return parents;
        }

        // Part 1: individuals with zero known parents, and with exactly one known parent.
        static List<List<Integer>> zeroAndOneParent(int[][] pairs) {
            List<Integer> zero = new ArrayList<>(), one = new ArrayList<>();
            for (Map.Entry<Integer, Set<Integer>> e : parentsOf(pairs).entrySet()) {
                if (e.getValue().isEmpty()) zero.add(e.getKey());
                else if (e.getValue().size() == 1) one.add(e.getKey());
            }
            Collections.sort(zero); Collections.sort(one);
            return List.of(zero, one);
        }

        // All ancestors of x via BFS upward. Visited set guards against diamonds (shared grandparents).
        static Set<Integer> ancestors(Map<Integer, Set<Integer>> parents, int x) {
            Set<Integer> seen = new HashSet<>();
            Deque<Integer> q = new ArrayDeque<>(parents.getOrDefault(x, Set.of()));
            while (!q.isEmpty()) {
                int cur = q.poll();
                if (seen.add(cur)) q.addAll(parents.getOrDefault(cur, Set.of()));
            }
            return seen;
        }

        // Part 2: do two individuals share at least one ancestor? (A parent counts as an ancestor.)
        static boolean hasCommonAncestor(int[][] pairs, int a, int b) {
            Map<Integer, Set<Integer>> parents = parentsOf(pairs);
            Set<Integer> ancA = ancestors(parents, a);
            for (int x : ancestors(parents, b)) if (ancA.contains(x)) return true;
            return false;
        }

        // Part 3: earliest ancestor = the one farthest away. BFS level by level; the last level wins.
        // Return -1 if the person has no parents. Ties: any (state the assumption aloud).
        static int earliestAncestor(int[][] pairs, int x) {
            Map<Integer, Set<Integer>> parents = parentsOf(pairs);
            List<Integer> level = new ArrayList<>(List.of(x));
            Set<Integer> seen = new HashSet<>(level);
            int answer = -1;
            while (true) {
                List<Integer> next = new ArrayList<>();
                for (int cur : level)
                    for (int p : parents.getOrDefault(cur, Set.of()))
                        if (seen.add(p)) next.add(p);
                if (next.isEmpty()) return answer;              // no further generation
                answer = Collections.min(next);                 // deterministic tie-break: smallest id
                level = next;
            }
        }
        // Each part: O(V + E) time and space.

        public static void main(String[] a) {
            int[][] p = {{1,3},{2,3},{3,6},{5,6},{5,7},{4,5},{4,8},{4,9},{9,11},{14,4},{13,12},{12,9},{15,13}};
            System.out.println(zeroAndOneParent(p));            // [[1, 2, 14, 15], [4, 5, 7, 8, 11, 12, 13]]
            System.out.println(hasCommonAncestor(p, 3, 8));     // false
            System.out.println(hasCommonAncestor(p, 6, 8));     // true (4 is shared)
            System.out.println(earliestAncestor(p, 8));         // 14
            System.out.println(earliestAncestor(p, 11));        // 15
        }
    }

### 3. Students and shared courses

Part 1: for every pair of students, the courses they share. Part 2: prerequisites form one chain; return the middle course.

### Java solution

    import java.util.*;

    // Karat classic: [studentId, course] pairs. Part 1 = shared courses for every pair of students.
    // Part 2 = course prerequisites [prereq, course] form one chain; return the middle course.
    public class CourseOverlap {

        static Map<String, List<String>> sharedCourses(String[][] enrollments) {
            Map<String, Set<String>> byStudent = new TreeMap<>();      // sorted for stable output
            for (String[] e : enrollments) byStudent.computeIfAbsent(e[0], k -> new HashSet<>()).add(e[1]);
            List<String> ids = new ArrayList<>(byStudent.keySet());
            Map<String, List<String>> out = new LinkedHashMap<>();
            for (int i = 0; i < ids.size(); i++)
                for (int j = i + 1; j < ids.size(); j++) {              // every unordered pair once
                    Set<String> common = new TreeSet<>(byStudent.get(ids.get(i)));
                    common.retainAll(byStudent.get(ids.get(j)));         // set intersection
                    out.put(ids.get(i) + "," + ids.get(j), new ArrayList<>(common));  // include empty lists
                }
            return out;
        }
        // O(S^2 * C) where S = students, C = courses per student. Say that the pairs output is itself O(S^2).

        static String middleCourse(String[][] prereqs) {
            Map<String, String> next = new HashMap<>();
            Set<String> hasPrereq = new HashSet<>();
            for (String[] p : prereqs) { next.put(p[0], p[1]); hasPrereq.add(p[1]); }
            String start = null;
            for (String c : next.keySet()) if (!hasPrereq.contains(c)) start = c;   // the head of the chain
            List<String> order = new ArrayList<>();
            for (String c = start; c != null; c = next.get(c)) order.add(c);      // walk the chain
            return order.get((order.size() - 1) / 2);   // even length -> the earlier of the two middles
        }

        public static void main(String[] a) {
            String[][] e = {{"58","Linear Algebra"},{"94","Art History"},{"94","Operating Systems"},
                            {"17","Software Design"},{"58","Mechanics"},{"58","Economics"},{"17","Linear Algebra"},
                            {"17","Political Science"},{"94","Economics"},{"25","Economics"},{"58","Software Design"}};
            System.out.println(sharedCourses(e));
            String[][] p = {{"Foundations of CS","Operating Systems"},{"Data Structures","Algorithms"},
                            {"Computer Networks","Computer Architecture"},{"Algorithms","Foundations of CS"},
                            {"Computer Architecture","Data Structures"},{"Software Design","Computer Networks"}};
            System.out.println(middleCourse(p));        // Data Structures
        }
    }

### 4. Domain click counts and shared browsing history

Part 1: add each click count to the domain and all its parent domains. Part 2: longest contiguous run of URLs two users both visited (longest common subarray, DP).

### Java solution

    import java.util.*;

    // Karat classic. Part 1: "count,domain" lines -> clicks per domain AND every parent domain.
    // Part 2: longest contiguous run of URLs that two users' histories share.
    public class DomainClicks {

        static Map<String, Integer> subdomainCounts(String[] lines) {
            Map<String, Integer> counts = new TreeMap<>();
            for (String line : lines) {
                String[] parts = line.split(",");
                int n = Integer.parseInt(parts[0].trim());
                String domain = parts[1].trim();
                // Credit the full domain, then strip one label at a time: mobile.sports.yahoo.com -> sports.yahoo.com -> ...
                while (true) {
                    counts.merge(domain, n, Integer::sum);
                    int dot = domain.indexOf('.');
                    if (dot < 0) break;
                    domain = domain.substring(dot + 1);
                }
            }
            return counts;
        }
        // O(total characters) time.

        // Longest common contiguous subarray. dp[i][j] = length of common run ending at a[i-1] and b[j-1].
        static List<String> longestCommonHistory(String[] a, String[] b) {
            int[][] dp = new int[a.length + 1][b.length + 1];
            int best = 0, endA = 0;
            for (int i = 1; i <= a.length; i++)
                for (int j = 1; j <= b.length; j++)
                    if (a[i - 1].equals(b[j - 1])) {
                        dp[i][j] = dp[i - 1][j - 1] + 1;    // extend the diagonal run
                        if (dp[i][j] > best) { best = dp[i][j]; endA = i; }
                    }                                       // mismatch leaves 0: the run is broken
            return Arrays.asList(a).subList(endA - best, endA);
        }
        // O(n*m) time and space (can drop to O(m) space with one rolling row).

        public static void main(String[] x) {
            String[] lines = {"900,google.com","60,mail.yahoo.com","10,mobile.sports.yahoo.com","40,sports.yahoo.com",
                              "300,yahoo.com","10,stackoverflow.com","2,en.wikipedia.org","1,es.wikipedia.org","1,mobile.sports"};
            System.out.println(subdomainCounts(lines));
            String[] u1 = {"3234.html","xys.html","7hsaa.html"};
            String[] u2 = {"3234.html","sdhsfjdsh.html","xys.html","7hsaa.html"};
            System.out.println(longestCommonHistory(u1, u2));   // [xys.html, 7hsaa.html]
        }
    }

### 5. Rectangles and shapes of 0s in a grid

Part 1: find the one rectangle of 0s. Part 2: find all rectangles. Part 3: arbitrary shapes, so switch to BFS flood fill.

### Java solution

    import java.util.*;

    // Karat classic: grid of 1s with 0-regions. Part 1 = one rectangle of 0s. Part 2 = many rectangles.
    // Part 3 = arbitrary connected shapes of 0s (flood fill).
    public class Rectangles {

        // Part 1/2: scan row-major; the first unseen 0 is a rectangle's top-left. Walk right and down to size it.
        // Returns [topRow, leftCol, bottomRow, rightCol] for each rectangle.
        static List<int[]> findRectangles(int[][] g) {
            int R = g.length, C = g[0].length;
            boolean[][] seen = new boolean[R][C];
            List<int[]> out = new ArrayList<>();
            for (int r = 0; r < R; r++)
                for (int c = 0; c < C; c++) {
                    if (g[r][c] != 0 || seen[r][c]) continue;
                    int right = c, bottom = r;
                    while (right + 1 < C && g[r][right + 1] == 0) right++;      // extend along the top edge
                    while (bottom + 1 < R && g[bottom + 1][c] == 0) bottom++;   // extend down the left edge
                    for (int i = r; i <= bottom; i++)                            // mark the block so we skip it later
                        for (int j = c; j <= right; j++) seen[i][j] = true;
                    out.add(new int[]{r, c, bottom, right});
                }
            return out;
        }
        // O(R*C): each cell is marked at most once.

        // Part 3: shapes are any 4-connected region of 0s. BFS each unseen 0 and collect its cells.
        static List<List<int[]>> findShapes(int[][] g) {
            int R = g.length, C = g[0].length;
            boolean[][] seen = new boolean[R][C];
            int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
            List<List<int[]>> shapes = new ArrayList<>();
            for (int r = 0; r < R; r++)
                for (int c = 0; c < C; c++) {
                    if (g[r][c] != 0 || seen[r][c]) continue;
                    List<int[]> cells = new ArrayList<>();
                    Deque<int[]> q = new ArrayDeque<>();
                    q.add(new int[]{r, c}); seen[r][c] = true;                  // mark on enqueue, not dequeue
                    while (!q.isEmpty()) {
                        int[] cur = q.poll(); cells.add(cur);
                        for (int[] d : dirs) {
                            int nr = cur[0] + d[0], nc = cur[1] + d[1];
                            if (nr >= 0 && nr < R && nc >= 0 && nc < C && g[nr][nc] == 0 && !seen[nr][nc]) {
                                seen[nr][nc] = true; q.add(new int[]{nr, nc});
                            }
                        }
                    }
                    shapes.add(cells);
                }
            return shapes;
        }

        public static void main(String[] a) {
            int[][] g = {{1,1,1,1,1,1,1},{1,1,1,1,1,1,1},{1,1,1,0,0,0,1},{1,0,1,0,0,0,1},
                         {1,0,1,1,1,1,1},{1,0,1,0,0,1,1},{1,1,1,0,0,1,1},{1,1,1,1,1,1,0}};
            for (int[] r : findRectangles(g)) System.out.println(Arrays.toString(r));
            System.out.println(findShapes(g).size() + " shapes");   // 4
        }
    }

### 6. Meeting scheduling

Part 1: can a new meeting fit. Part 2: list all free slots in the day.

### Java solution

    import java.util.*;

    // Karat classic. Part 1: given busy meetings [start,end] (HHMM ints), can a new meeting fit?
    // Part 2: return all free intervals in the day (merge overlaps first).
    public class MeetingSlots {

        static int toMin(int hhmm) { return hhmm / 100 * 60 + hhmm % 100; }

        // Fits if it overlaps no meeting. Touching ends is fine: [1300,1400] and [1400,1500] do not overlap.
        static boolean canSchedule(int[][] meetings, int start, int end) {
            for (int[] m : meetings)
                if (toMin(start) < toMin(m[1]) && toMin(m[0]) < toMin(end)) return false;  // standard overlap test
            return true;
        }
        // O(n).

        // Free slots between dayStart and dayEnd. Sort by start, merge, then report the gaps.
        static List<int[]> freeSlots(int[][] meetings, int dayStart, int dayEnd) {
            int[][] ms = meetings.clone();
            Arrays.sort(ms, Comparator.comparingInt(m -> toMin(m[0])));
            List<int[]> free = new ArrayList<>();
            int cursor = dayStart;                                   // end of the busy time seen so far
            for (int[] m : ms) {
                if (toMin(m[0]) > toMin(cursor)) free.add(new int[]{cursor, m[0]});   // a gap before this meeting
                if (toMin(m[1]) > toMin(cursor)) cursor = m[1];      // extend busy time (handles nested meetings)
            }
            if (toMin(dayEnd) > toMin(cursor)) free.add(new int[]{cursor, dayEnd});
            return free;
        }
        // O(n log n) for the sort.

        public static void main(String[] a) {
            int[][] m = {{1300,1500},{930,1200},{830,845}};
            System.out.println(canSchedule(m, 820, 830));    // true
            System.out.println(canSchedule(m, 1450, 1500));  // false
            for (int[] s : freeSlots(m, 0, 2400)) System.out.println(Arrays.toString(s));
        }
    }

### 7. Basic calculator

Part 1: plus and minus with multi-digit numbers. Part 2: parentheses. Part 3 (sometimes): variables from a map.

### Java solution

    import java.util.*;

    // Karat classic. Part 1: "+" and "-" with multi-digit numbers. Part 2: add parentheses.
    // (Part 3 is often variables: pass a Map<String,Integer> and look names up where a number would be.)
    public class Calculator {

        // One pass with a stack that saves (result, sign) when we enter parentheses. Handles Part 1 too.
        static int evaluate(String s) {
            int result = 0, sign = 1, num = 0;
            Deque<Integer> stack = new ArrayDeque<>();
            for (int i = 0; i < s.length(); i++) {
                char ch = s.charAt(i);
                if (Character.isDigit(ch)) {
                    num = num * 10 + (ch - '0');                 // build multi-digit numbers
                } else if (ch == '+' || ch == '-') {
                    result += sign * num;                        // commit the previous number
                    num = 0;
                    sign = ch == '+' ? 1 : -1;
                } else if (ch == '(') {
                    stack.push(result); stack.push(sign);        // save outer state
                    result = 0; sign = 1;                        // start fresh inside the parens
                } else if (ch == ')') {
                    result += sign * num; num = 0;               // finish the inner expression
                    int outerSign = stack.pop(), outerResult = stack.pop();
                    result = outerResult + outerSign * result;   // apply the sign that was before '('
                }                                                // spaces are ignored
            }
            return result + sign * num;
        }
        // O(n) time, O(depth) space.

        public static void main(String[] a) {
            System.out.println(evaluate("6+9-12"));          // 3
            System.out.println(evaluate("1 + 2 - (3 - 4)"));  // 4
            System.out.println(evaluate("-(2+3)+10"));       // 5
        }
    }

### 8. Word wrap and justification

Part 1: break words into lines of at most N characters. Part 2: pad each line to exactly N, extra padding to the left gaps.

### Java solution

    import java.util.*;

    // Karat classic. Part 1: wrap words into lines of at most maxLen, joined by single "-" (or spaces).
    // Part 2: full justification: pad gaps evenly, extra padding goes to the leftmost gaps.
    public class WordWrap {

        static List<List<String>> pack(String[] words, int maxLen) {
            List<List<String>> lines = new ArrayList<>();
            List<String> cur = new ArrayList<>();
            int len = 0;                                         // length of cur including separators
            for (String w : words) {
                int needed = cur.isEmpty() ? w.length() : len + 1 + w.length();
                if (needed > maxLen && !cur.isEmpty()) {         // close the line (a too-long word gets its own line)
                    lines.add(cur); cur = new ArrayList<>(); needed = w.length();
                }
                cur.add(w); len = needed;
            }
            if (!cur.isEmpty()) lines.add(cur);
            return lines;
        }

        static List<String> wrap(String[] words, int maxLen) {
            List<String> out = new ArrayList<>();
            for (List<String> line : pack(words, maxLen)) out.add(String.join("-", line));
            return out;
        }

        static List<String> justify(String[] words, int maxLen) {
            List<String> out = new ArrayList<>();
            for (List<String> line : pack(words, maxLen)) {
                if (line.size() == 1) { out.add(line.get(0) + "-".repeat(Math.max(0, maxLen - line.get(0).length()))); continue; }
                int chars = 0; for (String w : line) chars += w.length();
                int gaps = line.size() - 1, pad = maxLen - chars;
                StringBuilder sb = new StringBuilder(line.get(0));
                for (int g = 0; g < gaps; g++) {
                    int width = pad / gaps + (g < pad % gaps ? 1 : 0);   // leftmost gaps take the remainder
                    sb.append("-".repeat(width)).append(line.get(g + 1));
                }
                out.add(sb.toString());
            }
            return out;
        }
        // O(total characters).

        public static void main(String[] a) {
            String[] w = {"The","day","began","as","still","as","the","night","abruptly","lighted","with","brilliant","flame"};
            System.out.println(wrap(w, 13));
            System.out.println(justify(w, 13));
        }
    }

### 9. Words from letters, then word in a grid

Part 1: which word can be built from a set of letters. Part 2: find a word in a grid moving right or down, returning the path.

### Java solution

    import java.util.*;

    // Karat classic. Part 1: which word in a list can be built from the letters of a string (each letter once)?
    // Part 2: find a word in a grid moving only right or down; return the cell path.
    public class WordFinder {

        static String buildable(String[] words, String letters) {
            int[] have = new int[26];
            for (char c : letters.toCharArray()) have[c - 'a']++;      // letter budget
            for (String w : words) {
                int[] need = new int[26];
                boolean ok = true;
                for (char c : w.toCharArray())
                    if (++need[c - 'a'] > have[c - 'a']) { ok = false; break; }   // used a letter too many times
                if (ok) return w;
            }
            return null;                                                // say what you return when nothing fits
        }
        // O(total characters in words).

        static List<int[]> findInGrid(char[][] g, String word) {
            for (int r = 0; r < g.length; r++)
                for (int c = 0; c < g[0].length; c++) {
                    List<int[]> path = new ArrayList<>();
                    if (dfs(g, word, 0, r, c, path)) return path;
                }
            return List.of();
        }

        // Right/down only means no cycles, so no visited set is needed. (If all 4 directions are allowed, add one.)
        static boolean dfs(char[][] g, String w, int i, int r, int c, List<int[]> path) {
            if (r >= g.length || c >= g[0].length || g[r][c] != w.charAt(i)) return false;
            path.add(new int[]{r, c});
            if (i == w.length() - 1) return true;
            if (dfs(g, w, i + 1, r, c + 1, path) || dfs(g, w, i + 1, r + 1, c, path)) return true;
            path.remove(path.size() - 1);                               // backtrack
            return false;
        }

        public static void main(String[] a) {
            System.out.println(buildable(new String[]{"cat","baby","dog","bird","car","ax"}, "tcabnihjs")); // cat
            char[][] g = {"catnip".toCharArray(),"zbgook".toCharArray(),"rqldog".toCharArray()};
            for (int[] p : findInGrid(g, "atgo")) System.out.print(Arrays.toString(p)); // [0, 1][0, 2][1, 2][1, 3]
            System.out.println();
        }
    }

### 10. Maze / treasure grid

Part 1: legal moves from a cell. Part 2: can every open cell be reached. Part 3: shortest path with BFS.

### Java solution

    import java.util.*;

    // Karat classic: grid of 0 (open) and -1 (wall). Part 1 = legal moves from a cell.
    // Part 2 = can every open cell be reached from start? Part 3 = shortest path (BFS).
    public class Maze {
        static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};

        static List<int[]> legalMoves(int[][] g, int r, int c) {
            List<int[]> moves = new ArrayList<>();
            for (int[] d : DIRS) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < g.length && nc >= 0 && nc < g[0].length && g[nr][nc] == 0) moves.add(new int[]{nr, nc});
            }
            return moves;
        }

        static boolean allReachable(int[][] g, int sr, int sc) {
            int open = 0;
            for (int[] row : g) for (int v : row) if (v == 0) open++;
            boolean[][] seen = new boolean[g.length][g[0].length];
            Deque<int[]> q = new ArrayDeque<>(List.of(new int[]{sr, sc}));
            seen[sr][sc] = true;
            int count = 0;
            while (!q.isEmpty()) {
                int[] cur = q.poll(); count++;
                for (int[] n : legalMoves(g, cur[0], cur[1]))
                    if (!seen[n[0]][n[1]]) { seen[n[0]][n[1]] = true; q.add(n); }
            }
            return count == open;                     // reached every open cell?
        }

        // BFS gives the shortest path in an unweighted grid. Returns -1 when unreachable.
        static int shortestPath(int[][] g, int sr, int sc, int tr, int tc) {
            int[][] dist = new int[g.length][g[0].length];
            for (int[] row : dist) Arrays.fill(row, -1);
            Deque<int[]> q = new ArrayDeque<>(List.of(new int[]{sr, sc}));
            dist[sr][sc] = 0;
            while (!q.isEmpty()) {
                int[] cur = q.poll();
                if (cur[0] == tr && cur[1] == tc) return dist[tr][tc];   // first arrival is the shortest
                for (int[] n : legalMoves(g, cur[0], cur[1]))
                    if (dist[n[0]][n[1]] < 0) { dist[n[0]][n[1]] = dist[cur[0]][cur[1]] + 1; q.add(n); }
            }
            return -1;
        }
        // O(R*C) time and space. Follow-up "must collect all treasures": BFS over state (r, c, bitmask of treasures).

        public static void main(String[] a) {
            int[][] g = {{0,0,0,0,-1},{0,-1,-1,0,0},{0,0,0,0,0},{-1,-1,-1,-1,0},{0,0,0,0,0}};
            System.out.println(legalMoves(g, 1, 0).size());   // 2
            System.out.println(allReachable(g, 0, 0));         // true
            System.out.println(shortestPath(g, 0, 0, 4, 0));   // 12
        }
    }

## Java gotchas to avoid on the clock

- Compare strings with `.equals`, never `==`.
- `Integer` objects: compare with `.equals` or unbox; `==` fails above 127.
- `List.of` and `Map.of` are immutable: wrap in `new ArrayList<>(...)` before adding.
- Use `ArrayDeque` for queues and stacks, not `Stack` or `LinkedList`.
- Print arrays with `Arrays.toString` (or `deepToString` for 2D).
- Need sorted output? `TreeMap` / `TreeSet`, or sort before printing.
- `"0830"` parses to 830: always convert HHMM to minutes before doing arithmetic.
- Comparator overflow: use `Integer.compare(a, b)`, not `a - b`.
