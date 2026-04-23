# Python Interview Preparation

> From "write a function that reverses a string" to "design a URL shortener." This file is a **study + practice plan** you run during Weeks 22–24 and the 4 weeks after — about 6 weeks total of dedicated interview prep.

---

## Table of contents

1. [How Python interviews are structured](#1-how-python-interviews-are-structured)
2. [Core Python questions (basic → advanced)](#2-core-python-questions)
3. [Data-structures & algorithms](#3-data-structures--algorithms)
4. [Problem-solving strategies](#4-problem-solving-strategies)
5. [System design basics with Python](#5-system-design-basics-with-python)
6. [Behavioral / STAR stories](#6-behavioral--star-stories)
7. [6-week prep schedule](#7-6-week-prep-schedule)
8. [Resources](#8-resources)

---

## 1. How Python interviews are structured

A typical process (startup or big-tech):

| Stage | What they assess |
|-------|------------------|
| Phone screen (30–45 min) | Basic Python fluency + one easy coding problem |
| Technical 1 — coding (60 min) | DSA problem (LeetCode medium) on a shared editor |
| Technical 2 — Python-specific (45–60 min) | Language internals, idioms, standard library |
| Technical 3 — system design (60 min) | Design an API / service / data pipeline |
| Behavioral (45 min) | Teamwork, conflict, ownership — STAR answers |
| Take-home (optional, 4–8 h) | Build a small service or analysis, you choose the stack |

**Junior roles** emphasize stages 1–2 + behavioral.
**Mid/senior roles** emphasize stages 3–4 heavily.

---

## 2. Core Python questions

### Basic (must know cold)

1. **Difference between list and tuple?** — list is mutable, tuple is immutable; tuples can be dict keys; lists have more methods.
2. **`==` vs `is`?** — `==` compares values, `is` compares object identity. Use `is` only with `None`, `True`, `False`.
3. **What is a dictionary?** — Hash map; O(1) average lookup; ordered by insertion (since 3.7).
4. **Truthy/falsy values?** — `None`, `False`, `0`, `0.0`, `""`, `[]`, `{}`, `()` are falsy.
5. **What does `list(range(5))` return?** — `[0, 1, 2, 3, 4]`.
6. **What is `*args` / `**kwargs`?** — Capture extra positional / keyword arguments.
7. **Shallow vs deep copy?** — `copy.copy` copies only the outer container; `copy.deepcopy` recursively copies everything.
8. **Why is `def f(x=[])` dangerous?** — Default arg is created once; mutations persist across calls.
9. **Explain list comprehension.** — Compact syntax to build lists: `[x*x for x in range(5) if x % 2]`.
10. **What does `with open(...)` do?** — Creates a context manager that closes the file deterministically.

### Intermediate

11. **What is the GIL?** — Global Interpreter Lock; only one thread executes Python bytecode at a time in CPython. I/O releases it, CPU does not — use `multiprocessing` for CPU parallelism.
12. **Generator vs iterator?** — All generators are iterators; generators are written with `yield` and lazy.
13. **Decorator — write one.** — A function returning a wrapped function; use `@functools.wraps`.
14. **What is a closure?** — A function that remembers variables from its enclosing scope.
15. **Context manager vs try/finally?** — Context manager encapsulates setup/teardown in a reusable object; `__enter__`/`__exit__`.
16. **MRO?** — Method resolution order; C3 linearization; `Class.__mro__` shows it.
17. **`@classmethod` vs `@staticmethod`?** — `@classmethod` receives `cls`; `@staticmethod` doesn't receive anything implicitly.
18. **When to use `namedtuple` / `dataclass`?** — `namedtuple` for immutable tuples with names; `@dataclass` for mutable records with auto `__init__/__repr__/__eq__`.
19. **`__repr__` vs `__str__`?** — `__repr__` is unambiguous (for devs / REPL); `__str__` is readable (for users). If only one, define `__repr__`.
20. **What does `enumerate` do?** — Yields `(index, value)` pairs: `for i, v in enumerate(xs):`.

### Advanced

21. **Explain async/await.** — `async def` defines a coroutine; `await` yields control to the event loop while waiting for I/O. Single-threaded, cooperative concurrency.
22. **Threads vs processes vs async?** — Threads share memory (good for I/O, limited by GIL); processes don't share memory (good for CPU); async is single-threaded non-blocking (best for high-concurrency I/O).
23. **`__slots__`?** — Prevents `__dict__` per instance; saves memory and attribute-access time; restricts attribute names.
24. **Metaclass — when to use?** — Rarely. When you need to customize class creation (ORMs, plugin systems). Try `__init_subclass__` first.
25. **Descriptor?** — Object implementing `__get__`/`__set__`/`__delete__` — how `@property` / `@classmethod` / `@staticmethod` work internally.
26. **How does `import` work?** — Python searches `sys.path`, finds the module, compiles to `.pyc`, executes the top-level code once, caches in `sys.modules`.
27. **Why `is None`, not `== None`?** — `None` is a singleton; identity is guaranteed; `==` can be overridden by a class.
28. **How does `lru_cache` work?** — Memoization via a dict keyed by arguments; eviction is LRU.
29. **How to debug a memory leak in Python?** — `tracemalloc`, `objgraph`, `gc.get_objects()`; look for cycles and growing containers.
30. **Difference `yield` vs `return`?** — `return` exits a function; `yield` pauses it and resumes where it left off next call to `next()`.

### Gotcha questions often asked

- What does `a = b = []` vs `a, b = [], []` do? (shared vs separate lists)
- What does `[1, 2, 3] + (4, 5, 6)` do? (TypeError — can't add list and tuple)
- Walrus operator `:=` — when is it useful? (Avoid repeating expressions: `if (n := len(x)) > 10:`)
- Late-binding closures in loops — why does `[lambda: i for i in range(3)][0]()` return 2, not 0? (Closures capture variables by reference)
- What prints? `print(True + True)` → `2` (booleans are ints).
- `a = [1, 2, 3]; b = a; b.append(4); print(a)` → `[1, 2, 3, 4]` (same object).

---

## 3. Data-structures & algorithms

### Data structures to know cold

| DS | Python primitive | Big-O |
|----|------------------|-------|
| Array / dynamic array | `list` | append O(1) amortized, index O(1), insert O(n) |
| Hash map | `dict` | get/set O(1) avg |
| Hash set | `set` | add/contains O(1) avg |
| Linked list | — (implement) | insert head O(1); search O(n) |
| Stack | `list` or `deque` | push/pop O(1) |
| Queue | `collections.deque` | append/popleft O(1) |
| Heap / priority queue | `heapq` | push/pop O(log n) |
| Binary tree | — (implement) | depends |
| BST / balanced tree | `sortedcontainers.SortedList` | O(log n) insert/lookup |
| Graph | `dict[node, list[node]]` | depends |
| Trie | — (implement) | O(len(word)) |

### Must-know algorithms

- **Sorting** — merge sort, quicksort, `timsort` (Python's built-in).
- **Searching** — binary search (`bisect`), DFS, BFS.
- **Two pointers** — classic for arrays / linked lists.
- **Sliding window** — substrings, max sum in window.
- **Hashing** — frequency counts, anagrams, pairs summing to target.
- **Recursion + backtracking** — permutations, subsets, N-queens.
- **Dynamic programming** — memoization, tabulation; knapsack, LIS, edit distance.
- **Graph algorithms** — BFS, DFS, Dijkstra, topological sort, union-find.
- **Greedy** — interval scheduling, Huffman.

### LeetCode "blind 75" pattern
Solve roughly these categories (pattern over memorization):

1. **Arrays / Hashing** — Two Sum, Group Anagrams, Valid Anagram, Top K Frequent.
2. **Two Pointers** — Valid Palindrome, 3Sum, Container With Most Water.
3. **Sliding Window** — Longest Substring Without Repeats, Min Window Substring.
4. **Stack** — Valid Parens, Min Stack, Daily Temperatures.
5. **Binary Search** — Search Rotated, Find Min, Median of Two Sorted.
6. **Linked List** — Reverse, Cycle Detect, Merge K Sorted.
7. **Trees** — Invert, Max Depth, Validate BST, Level Order.
8. **Heap / PQ** — Kth Largest, Top K Frequent.
9. **Backtracking** — Subsets, Permutations, Word Search.
10. **Graph** — Number of Islands, Clone Graph, Course Schedule.
11. **DP 1D** — Climb Stairs, House Robber, Coin Change, LIS.
12. **DP 2D** — Unique Paths, LCS, Edit Distance.

**Target:** 80–120 problems solved by interview day, spread across all categories. Quality > quantity.

### Template — write a clean LeetCode answer

```python
# Two Sum — return indices of two numbers summing to target
# Approach: one-pass hash map.
# Time: O(n)   Space: O(n)
from typing import List

class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        seen: dict[int, int] = {}
        for i, n in enumerate(nums):
            complement = target - n
            if complement in seen:
                return [seen[complement], i]
            seen[n] = i
        return []
```

Rules:
- Type hints.
- A 3-line comment: approach, time, space.
- Meaningful names.
- Test mentally on 2 examples before saying "done."

---

## 4. Problem-solving strategies

### UMPIRE — the framework
1. **Understand** — restate the problem; ask clarifying questions (input range? edge cases? empty?).
2. **Match** — does this look like a pattern (sliding window? graph? DP?)
3. **Plan** — talk through an approach before typing.
4. **Implement** — clean, not clever.
5. **Review** — trace through a small example; check edge cases.
6. **Evaluate** — state time/space complexity. Offer optimizations.

### Communicate out loud
Interviewers score you on **thinking**, not just the final answer. Talk through:
- Constraints and assumptions.
- Approaches considered (brute force first, then optimize).
- Tradeoffs (time vs space; readability vs speed).
- Testing — "let me walk through `[1, 2, 3]`…"

### When stuck
1. Re-read the problem.
2. Start with brute force — correctness before performance.
3. Try a tiny example by hand — patterns often emerge.
4. Draw it. Literally.
5. Ask a clarifying question — often the interviewer will nudge.

### Common mistakes
- Silent thinking for 5+ minutes. Think out loud.
- Jumping to code before understanding.
- Forgetting edge cases: empty input, single element, duplicates, negative, overflow.
- Using `list.index()` in a loop (O(n²)).
- Copy-pasting stale variable names.
- Failing to test your own answer.

---

## 5. System design basics with Python

Junior/mid candidates: expect questions about **API design** and **small services**. Senior: **distributed systems**.

### The rough framework

1. **Requirements** — functional (what does it do?) + non-functional (QPS, latency, durability, consistency).
2. **API design** — endpoints, payloads, auth, versioning.
3. **Data model** — tables, relationships, indexes.
4. **Core algorithm / bottleneck** — where will it fail first?
5. **Scalability plan** — caching, sharding, replication, async jobs.
6. **Observability** — logs, metrics, alerts.

### Typical questions (and Python-flavored answers)

**Q: Design a URL shortener.**
- POST `/shorten` → takes URL, returns short code.
- Short code: base62 of incrementing DB id, or hash(url)[:7].
- Storage: Postgres table `shortcodes(code, url, created_at, owner_id)`.
- Read path: Redis cache in front of DB (cache aside).
- Scale: 1000 QPS → single Postgres + Redis handles it easily.
- API: FastAPI; workers for analytics.

**Q: Design a rate limiter.**
- Fixed window vs sliding window vs token bucket.
- Redis + Lua script for atomic increments.
- Middleware in FastAPI / Flask — `@limiter.limit("10/minute")`.

**Q: Design a web crawler.**
- BFS from seed, URL queue (Redis), dedupe set.
- Workers (Celery or async tasks) fetch pages.
- Respect `robots.txt` and polite delays.
- Store pages in object storage (S3) + metadata in Postgres.

**Q: Design a notification service.**
- Message queue (Kafka / SQS) between producers and workers.
- Workers render + send via SES/SendGrid/FCM.
- Retry with exponential backoff; DLQ for poison messages.

### Cheat-sheet numbers (know these approximately)
- L1 cache: 0.5 ns; L2: 7 ns; RAM: 100 ns; SSD read: 150 µs; disk seek: 10 ms.
- Round trip cross-datacenter: 100 ms.
- 1 PostgreSQL instance: **thousands** of simple reads per second, **hundreds** of writes.
- 1 Redis instance: **100k+** ops per second.
- Typical API target: **< 200 ms p99**.

### Design principles to state out loud
- **Stateless services** scale horizontally.
- **Idempotent operations** survive retries.
- **Cache reads, not writes.**
- **Async > sync** for anything that can wait.
- **Measure first, optimize second.**
- **Choose boring technology** (Postgres, Redis, SQS) before reaching for exotic ones (Cassandra, Kafka) — only go exotic when requirements demand it.

---

## 6. Behavioral / STAR stories

**STAR** = Situation, Task, Action, Result.

Prepare 6–8 stories covering these themes (draw from your projects + any prior job/team):

1. A bug you debugged.
2. A feature you built under time pressure.
3. A disagreement with a teammate you resolved.
4. A time you asked for / received feedback.
5. A mistake you made and how you corrected it.
6. A project you led or owned end-to-end.
7. A time you learned a new technology quickly.
8. A time you prioritized between competing demands.

**Template**
- **S (Situation):** 1–2 sentences of context.
- **T (Task):** What was needed?
- **A (Action):** What did *you* (not the team) do?
- **R (Result):** Quantify when you can ("reduced p99 latency from 800 ms to 90 ms").

Write these down. Practice saying them in **90–120 seconds**. Never longer.

### Common behavioral questions
- "Tell me about yourself." (Your 60-second elevator pitch — prepare it.)
- "Why this company?"
- "Why are you leaving your current role?"
- "Tell me about a conflict at work."
- "Tell me about a failure."
- "Where do you see yourself in 3 years?"
- "What's your biggest strength / weakness?" (Real answer, not a humblebrag.)

---

## 7. 6-week prep schedule

Run this **parallel with the final weeks of Phase 4** or after:

### Week 1 — foundations
- Re-read [`01_phase_beginner.md`](01_phase_beginner.md) and [`02_phase_intermediate.md`](02_phase_intermediate.md) quickly.
- Solve **25 LeetCode Easy** problems (arrays, strings, hashmap).
- Write down every Python gotcha you hit in a "quirks.md" file.

### Week 2 — data structures + patterns
- **30 LeetCode Medium**: two pointers, sliding window, stack, linked list.
- Implement from scratch: `Stack`, `Queue`, `LinkedList`, `MinHeap`.
- Write each with tests.

### Week 3 — trees, graphs, DP
- Review DFS/BFS, recursion templates, union-find.
- **25 LeetCode problems** across trees, graphs, DP.
- Do a "DP day": solve 6 DP problems in one sitting (it clicks).

### Week 4 — Python-specific
- Deep-dive: decorators, generators, context managers, descriptors.
- Write 5 explanations in your own words (and blog them).
- Mock-answer 30 Python trivia questions from section 2 above.

### Week 5 — system design + behavioral
- Read *System Design Interview* (Vol. 1) — Alex Xu. Do 4 designs.
- Prepare 8 STAR stories. Record yourself; tighten each to ≤ 120 s.
- Update CV, LinkedIn, GitHub pinned repos.

### Week 6 — mock interviews + applications
- 3 mock interviews (friends, interviewing.io, Pramp).
- Start applying. Volume matters — expect 1 offer per 30 applications.
- Continue solving 2–3 LeetCode/day for muscle memory.

---

## 8. Resources

**Books**
- *Cracking the Coding Interview* — Gayle Laakmann McDowell
- *Elements of Programming Interviews in Python* — Aziz, Lee, Prakash
- *System Design Interview, Vol. 1 & 2* — Alex Xu
- *Designing Data-Intensive Applications* — Martin Kleppmann (for senior interviews)

**Platforms**
- **LeetCode** — core practice
- **NeetCode.io** — curated 150 + video solutions
- **HackerRank** — Python-specific challenges
- **Exercism** — mentored practice
- **Pramp** — free mock peer interviews
- **interviewing.io** — realistic mock interviews (some free)

**YouTube**
- NeetCode — LeetCode walkthroughs (excellent)
- mycodeschool — DS fundamentals
- Gaurav Sen — system design

**GitHub lists**
- `jwasham/coding-interview-university`
- `donnemartin/system-design-primer`

---

## Final interview-day checklist

**24 hours before**
- [ ] Charge laptop + keep charger nearby.
- [ ] Stable internet; headphones tested.
- [ ] Quiet room reserved.
- [ ] Review your 8 STAR stories + quirks.md.
- [ ] Sleep 8 hours. Do NOT cram.

**1 hour before**
- [ ] Bathroom. Water. Light meal.
- [ ] Warm up with 1–2 easy LeetCode problems.
- [ ] Deep breathing. You've prepared — trust it.

**During**
- [ ] Think out loud.
- [ ] Write clean code from the start; don't promise to refactor later.
- [ ] Test your answer before saying "done."
- [ ] Ask thoughtful questions at the end.

**After**
- [ ] Send a thank-you note within 24 hours.
- [ ] Write down every question — future interviews will repeat 60% of them.
- [ ] Review what you stumbled on. Drill it.

Good luck. Preparation is a skill; keep showing up, and offers will come.
