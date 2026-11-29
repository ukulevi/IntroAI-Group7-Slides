# PathFinding HCMC — Short Presentation Script (HW1)

**Group 7 · CC01**  
**Course:** Introduction to Artificial Intelligence (CO3061)  
**Advisor:** Dr. Nguyễn Quốc Minh  
**Topic:** Traffic-Aware A* Routing in Ho Chi Minh City (13-Slide PPTX Deck)

## Delivery Plan (Combined 20-Minute Group Slot)

- **Combined timing:** HW1 (**9:00**) + speaker/deck transition (**0:40**) + HW2 (**9:20**) = **19:00**, leaving **1:00 of buffer** within the **20-minute** presentation limit (and within `10m/Topic`).
- **Q&A:** A separate **10-minute period** for both topics combined. Do not read the Q&A section during the main talk.
- Speak only the paragraphs under **Script**. Bracketed directions are silent cues.

---

## Slide 1 — Cover: Traffic-aware A* routing in Ho Chi Minh City

**Target: 0:00–0:20**

**Script**

Good morning. We are Group Seven from CC01. Today we present our first project: traffic-aware A-star routing in Ho Chi Minh City, combining OpenStreetMap roads with historical Kaggle speeds across forty-four thousand one hundred seventy-eight intersection nodes, one hundred and three thousand eight hundred and ten directed edges, one hundred and fifty points of interest, and five provably optimal heuristics.

---

## Slide 2 — 01 · Problem Statement

**Target: 0:20–0:50**

**Script**

Our problem is to find the fastest drivable route between two points of interest in Ho Chi Minh City. Given a start and goal POI—each snapped to the nearest road node—and a fixed historical traffic snapshot for weekday morning peak, eight to eight twenty-nine, we output the minimum-time node sequence in seconds, its distance, and search statistics. The route must be provably optimal and expand fewer nodes than Dijkstra, covering a ten-kilometre box around the city centre with historical data only.

---

## Slide 3 — 02 · Data

**Target: 0:50–1:30**

**Script**

This map shows the real routing graph of forty-four thousand one hundred seventy-eight nodes and over one hundred and three thousand directed edges, with one hundred and fifty POIs snapped to one hundred and forty-seven road nodes. Most roads sit between twenty and twenty-nine kilometres per hour at eight a.m., while blue highways exceed twenty-nine. Our traffic inputs come from Kaggle observations between July twenty-twenty and April twenty-twenty-one, cleaned from ninety thousand nine hundred thirty-eight rows down to sixty-two thousand four hundred thirty-two valid records.

[Point to the blue highway corridors and dark POI dots on the map.]

---

## Slide 4 — 03 · Cost Model

**Target: 1:30–2:15**

**Script**

Each directed edge cost is modeled travel time in seconds: three point six times edge length in metres divided by speed in kilometres per hour. For example, a three-hundred-fifty-metre segment at twenty-one kilometres per hour costs sixty seconds.

To assign speeds when local observations are sparse, we use a five-level fallback requiring at least three valid observations per median: first same street and time bucket, then same street across all times, then same road class and time bucket—which covers ninety-eight thousand six hundred ninety-one edges, about ninety-five percent—followed by road class across all times and an OSM fallback profile.

[Point to the highlighted level 3 bar (`98,691`) on the right.]

---

## Slide 5 — 04 · Algorithm

**Target: 2:15–3:00**

**Script**

Our custom A-star engine orders candidates by path cost g plus heuristic h. It pushes the start node into a min-heap, pops the lowest f-value until reaching the goal, relaxes outgoing edges while picking the cheapest parallel segment, and allows node reopening whenever a cheaper g-cost is found.

Here is a real run from POI one hundred thirty-two to one hundred twenty-one: both searches return the exact same fourteen point zero nine kilometre, one thousand nine hundred ninety-nine second route, but setting h equal to zero expands twenty-five thousand nine hundred sixty-two nodes like a disc, whereas Safe A-star cuts expansions by twenty-seven percent to nineteen thousand and three nodes.

[Point to the orange Dijkstra disc versus the focused blue Safe A* search.]

---

## Slide 6 — 05 · Heuristic Theory

**Target: 3:00–3:45**

**Script**

To guarantee optimality, our Safe heuristic divides Haversine straight-line distance by V, set to one point zero zero one times the maximum edge speed—seventy-four point zero seven kilometres per hour—to stay strict under floating-point rounding.

By the triangle inequality on Haversine distance, and because every real road edge costs at least its straight-line bound at speed V, the heuristic satisfies consistency on every edge, which implies admissibility and guarantees an optimal route without node reopening.

[Trace the solid road edge `c(u, v)` and dashed straight-line bounds on the triangle.]

---

## Slide 7 — 06 · Five Heuristics

**Target: 3:45–4:25**

**Script**

We evaluate five consistent heuristics inside the exact same A-star engine: Zero as the Dijkstra baseline; Safe using global V; Edge-local traffic—which replaces the old non-consistent congestion multiplier by looking one real edge ahead with the minimum of edge cost plus Safe at the neighbor; Joint ALT using eight landmarks on total travel time; and Separate ALT using eight landmarks on free-flow time and delay separately. Because all five are consistent on the fixed snapshot, every one returns the exact same optimal route cost.

---

## Slide 8 — 07 · ALT Theory

**Target: 4:25–5:15**

**Script**

ALT—based on Goldberg and Harrelson, two thousand five—tightens the lower bound using precomputed forward and reverse Dijkstra distances to eight landmarks. By the directed triangle inequality, the remaining time from n to t is at least the distance difference through any landmark L, taking the maximum over forward, reverse, and zero.

For Separate ALT, we decompose each edge into nonnegative free-flow time plus congestion delay and sum two independent ALT bounds. Since each component bounds the same optimal path, their sum remains a valid lower bound.

[Point to the `L-n-t` triangle and the `free(e) + delay(e)` decomposition.]

---

## Slide 9 — 08 · Experimental Setup

**Target: 5:15–5:55**

**Script**

Our evaluation pipeline combines the OSM road graph and sixty-two thousand four hundred thirty-two cleaned Kaggle rows into the weekday eight a.m. snapshot, then runs both our five-heuristic custom A-star and an independent NetworkX Dijkstra reference.

We audit twelve goal POIs across all forty-four thousand and twenty-one non-goal reachable nodes and one hundred and three thousand eight hundred and ten edges using exact reverse-Dijkstra ground truth, and benchmark twenty random POI pairs under seed forty-two with eight farthest-point landmarks, pinning all inputs by SHA-256 hashes.

---

## Slide 10 — 09 · Result: Heuristic Audit

**Target: 5:55–6:40**

**Script**

All five heuristics pass the exhaustive audit with zero admissibility violations and zero consistency violations, and zero edges out of one hundred and three thousand eight hundred and ten break the Safe edge bound, with a minimum margin of zero point zero six five seconds.

Looking at heuristic tightness—h divided by exact remaining cost h-star—Safe recovers only zero point two seven one because straight lines at seventy-four kilometres per hour are optimistic in city traffic. Edge-local edges up slightly to zero point two seven seven, Separate ALT jumps to zero point six three one, and Joint ALT reaches zero point eight six seven, beating Separate ALT on ninety-nine point zero percent of over five hundred twenty-eight thousand node-goal pairs.

[Point to the `0.867` tightness cell and `99.0%` highlight.]

---

## Slide 11 — 10 · Result: Route Benchmark (20 Pairs)

**Target: 6:40–7:35**

**Script**

Across the twenty sampled routes, all five methods match Dijkstra's optimal cost twenty out of twenty times. Mean expanded nodes drop from nine thousand six hundred and five for Dijkstra, to five thousand one hundred seventy-six for Safe, five thousand and eighty-five for Edge-local, one thousand six hundred sixty-nine for Separate ALT, and just three hundred seventy-eight for Joint ALT—a ninety-six percent reduction.

Query time drops ten-fold from fifty-five point seven to five point two milliseconds. Notably, Edge-local cuts only two percent of nodes over Safe yet runs twice as slow at ninety point six milliseconds, because scanning every outgoing edge costs more than it saves. Joint ALT's two point eight second preprocessing and nine megabyte tables pay back after about fifty-five queries.

[Point to the `378` bar and the `5.2 ms / 2.8 s` Joint ALT row.]

---

## Slide 12 — 11 · Conclusion

**Target: 7:35–8:20**

**Script**

In conclusion, we modeled HCMC road costs from historical medians, proved and audited all five heuristics with zero violations and twenty-out-of-twenty optimal routes, and showed that Joint ALT cuts expansions to three hundred seventy-eight nodes and five point two milliseconds, whereas one-step look-ahead doubles query time for minimal tightening.

We also highlight four honest limitations: our costs reflect a fixed historical profile rather than live feeds, only about five percent of edges have street-level speeds, ALT tables must be rebuilt per snapshot, and POI snap access distances are excluded from driving cost.

---

## Slide 13 — 12 · Future Work

**Target: 8:20–9:00**

**Script**

Looking ahead, our next steps address each limitation directly: integrating live traffic feeds with incremental bound checks, using geometric map-matching to lift street-level coverage above five percent, extending ALT and Edge-local to time-dependent departure-time routing, testing sixteen to thirty-two query-driven landmarks or contraction hierarchies, optimizing look-ahead evaluation via flattened adjacency arrays, and evaluating across all time periods with POI access legs included. Thank you, we will now transition to our second topic.

---

## Q&A — Quick Reference Answers (20–35s each)

### 1. Why use a frozen historical profile instead of live real-time traffic?
Live traffic changes continuously and depends on paid external APIs, which prevents fair, reproducible comparison across algorithms. Freezing `weekday 08:00–08:29` ensures all five heuristics and NetworkX Dijkstra run on identical edge weights. (**Slide 2, Slide 12**)

### 2. Why is Safe's tightness only `0.271` on the real HCMC graph?
`V_upper` must exceed the fastest edge in the city (`74.07 km/h`), whereas most urban roads move around `25 km/h`. Straight-line Haversine distance at `74 km/h` therefore underestimates actual city travel time by nearly 4×. (**Slide 6, Slide 10**)

### 3. Why is Edge-local traffic 2× slower (`90.6 ms` vs `43.4 ms`) despite expanding 2% fewer nodes?
Edge-local only tightens `h` from `0.271` to `0.277`, saving just 91 nodes on average, while forcing `h(n)` to iterate over every outgoing edge of `n` and compute `h_safe(v, t)` for each neighbor. Note that `h_edge(n, t)` depends on goal `t`, so optimizing it requires flat adjacency arrays or per-query memoization rather than a static per-node cache. (**Slide 11, Slide 13**)

### 4. Why does Joint ALT beat Separate ALT on 99.0% of pairs and run faster?
Joint ALT applies the triangle inequality directly on total travel time `c_S`, needing only one set of 8-landmark tables (`9.0 MB`, `2.8 s` prep). Separate ALT builds two independent tables (`free` + `delay`, `17.9 MB`, `4.6 s` prep) whose shortest paths can diverge, loosening the summed lower bound. (**Slide 8, Slide 10, Slide 11**)

### 5. How does ALT handle directed one-way streets and unreachable nodes without `inf - inf`?
On directed graphs, some nodes cannot reach or be reached from a landmark `L`. In `src/alt.py`, missing forward and reverse distances are uniformly replaced with finite caps (`M_F` and `M_R`, the maximum finite table values), avoiding `inf - inf` while preserving directed triangle inequalities. (**Slide 8**)

### 6. Why do only ~5% of edges have street-level speeds?
Kaggle traffic sensors cover major corridors, and exact street-name matching leaves smaller OSM residential/tertiary segments uncovered (`491 + 4,494 = 4,985` edges, ~4.8%). Those fall back cleanly to `road-class + time-bucket` medians (`98,691` edges). (**Slide 4, Slide 12, Slide 13**)

### 7. When does Joint ALT's `2.8 s` preprocessing pay off?
Each Joint ALT query saves `50.5 ms` compared to Dijkstra (`55.7 - 5.2 ms`) and `38.2 ms` compared to Safe (`43.4 - 5.2 ms`). Against Dijkstra, the `2.8 s` preprocessing pays back after roughly `55` queries on the same snapshot. (**Slide 11**)

---

## If Rehearsal Runs Long

- **Slide 4:** Skip the `350 m / 21 km/h = 60 s` numerical example; state the formula and highlight level 3 (~95%).
- **Slide 8:** State that ALT uses forward/reverse distances to 8 landmarks and Separate ALT sums `free + delay` bounds; skip reading the full `max(...)` expression aloud.
- **Slide 13:** Summarize the 6 cards in two groups: better live/map-matched data, and time-dependent/faster search.
