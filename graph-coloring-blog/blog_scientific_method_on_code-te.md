# The Scientific Method on Code: How a Hypothesis-Driven AI Learned What Evolution Couldn't

*Part 2 of a series on AI-driven algorithm discovery. Part 1 is [here](https://medium.com/@tamareilam/can-ai-reinvent-algorithms-i-spent-my-api-budget-finding-out-403fbae2850a).*

---

The first blog ended on a cliffhanger.

I had spent weeks running an evolutionary AI framework — OpenEvolve — against a classic graph theory problem, watching it rediscover a 1979 algorithm called DSatur and then spin its wheels. It kept proposing variations on the same idea. It couldn't reason about why things worked or didn't. When I explicitly asked it to implement Kempe chains — an elegant post-processing technique — it produced buggy code that never ran a single useful operation.

The root cause, I argued, was structural: mutation-based evolution finds better code without understanding it. There's no mechanism to ask *why* something works, no way to rule out dead ends, no compounding of knowledge across iterations. The AI was playing a slot machine, not doing science. I speculated that with genetic mutations it is really easy to get stuck in a local minima (hence: DSatur). 

So I decided to try the other philosophy. Instead of evolution, I used a framework built around the scientific method: the [Nous open-source project](https://github.com/AI-native-Systems-Research/agentic-strategy-evolution). Same benchmark. Same problem. Same starting algorithm. Completely different approach.

What followed was one of the more instructive experiments I've run — not because the AI succeeded spectacularly, but because of what the structure of failure and success revealed about where this technology actually is.

---

## A Quick Recap: Graph Coloring and Why It's Hard

If you read Part 1, you can skim this section. If you didn't, here's what you need to know.

Graph coloring is deceptively simple to state: given a graph — a set of nodes connected by edges: assign a color to each node so that no two connected nodes share a color. Use as few colors as possible. The minimum number of colors required is called the **chromatic number**, written χ (chi).

The problem is everywhere in disguise. Scheduling exams so no student has two at the same time? Graph coloring. Assigning radio frequencies so nearby towers don't interfere? Graph coloring. Allocating CPU registers in a compiler? Also graph coloring.

The catch: finding the exact minimum is NP-hard. No efficient algorithm is known, and most researchers believe none exists. So in practice, we use heuristics, i.e., fast algorithms that find good-enough solutions without guaranteeing optimality. The benchmark I used in both experiments is a suite of 22 graphs in DIMACS format drawn from real-world problems, each with a known chromatic number. The score for each graph is a weighted combination of coloring quality (how close to χ) and speed.

In Part 1, OpenEvolve rediscovered **DSatur** (Brélaz, 1979): instead of coloring vertices in arbitrary order, prioritize the vertex with the most differently-colored neighbors already assigned. That's a smart idea — color the most constrained vertex first. OpenEvolve found it by iteration 2 and never moved past it. Combined score: 0.9384, up from the greedy baseline of 0.8934. Not bad. But stuck.

The two failure modes I identified: the AI couldn't reason about computational complexity at scale (it proposed solving an NP-hard subproblem - finding cliques - inside every coloring step), and it couldn't reason about why a proposed post-optimization step was provably always useless. It kept adding post-processing steps that achieved exactly zero recolorings.

The question I wanted to answer with Nous: *can a framework that forces explicit causal reasoning do better?*

---

## A Different Philosophy: The Scientific Method on Code

The difference between OpenEvolve and Nous is not primarily technical. It's philosophical.

OpenEvolve treats the LLM as a **mutation operator**. Give it the current best program. Ask it to make a change. Score the result. Keep the winners. Repeat. No hypothesis required. No explanation needed. Just fitness and selection.

Nous treats the LLM as a **scientist**. Before running any experiment, the AI must commit to a falsifiable claim: *I predict this mechanism will produce this measurable effect, because of this causal explanation.* Then it runs the experiment. Then it extracts structured lessons — whether the hypothesis was confirmed or refuted. Those lessons constrain the next iteration. The system gets smarter over time, and crucially, it can't un-learn what it's already ruled out.

Here's how a Nous campaign works in practice. Each iteration follows a six-phase loop with two LLM agents and two human approval gates:

```
DESIGN (Claude Opus) 
  → Human Design Gate
    → EXECUTE & ANALYZE (Claude Sonnet)
      → Human Findings Gate
        → DONE → next iteration
```

The **Planner** (Opus) explores the codebase, reads the accumulated principles from prior iterations, and produces a hypothesis bundle. The **Executor** (Sonnet) implements all arms, runs experiments in an isolated git worktree, compares observed metrics against predictions, and extracts new principles. The human gates are hard stops — the human reviews the hypothesis bundle before any code runs, and reviews the findings before any conclusions are recorded.

The **hypothesis bundle** is the key structural innovation. Rather than testing one idea, each iteration tests a *family* of related questions simultaneously:

| Arm | Question | Purpose |
|---|---|---|
| **h-main** | Does this mechanism work, and why? | Primary hypothesis with causal explanation |
| **h-ablation** | Which component is load-bearing? | Remove one piece; show what's essential |
| **h-super-additivity** | Do the pieces compound? | Test whether the whole exceeds the sum of parts |
| **h-control-negative** | Where should it *not* work? | Confirms causality, not coincidence |
| **h-robustness** | Does it generalize? | Vary a parameter; test sensitivity |

This structure transforms the question from *"did the score go up?"* to *"do we understand why the score went up?"* — and crucially, *"what exactly can we rule out?"*

Knowledge accumulates in a living principles store. Each confirmed mechanism becomes a constraint on the next design. The Planner cannot propose a bundle that contradicts an established principle without explicit justification. By Iteration 4, the system had 17 active principles — a growing map of what works, what doesn't, and why.

The campaign ran for four iterations in May 2026, using Claude Opus 4 for design and Claude Sonnet 4 for execution, at a total cost of $17.21.

---

## The Campaign: Four Iterations of Structured Discovery

### Iteration 1: Does Vertex Ordering Matter?

**Starting score: 0.8934 → Ending score: 0.9384 (+0.0450)**

The greedy baseline processes vertices in their original order — whatever order they happen to appear in the input file — and assigns the smallest available color to each. It's fast and simple and, as the campaign would confirm, actively harmful on some graphs. The DIMACS natural vertex ordering turns out to be mildly adversarial.

The first research question: *does the order in which we color vertices matter, and if so, what makes an ordering good?*

The answer was unambiguous. DSatur — discovered independently here, as in the OpenEvolve experiment — improved the combined score by +0.0450. But what made this iteration genuinely informative wasn't the score. It was the causal dissection the arms provided.

The **h-ablation** arm tested Largest-First ordering: sort vertices by degree before starting, then proceed greedily. It improved over baseline (+0.0171) but fell well short of DSatur (+0.0450). This isolated a specific mechanism: it's not that *any* informed ordering helps — it's that *dynamic* constraint tracking during coloring is what matters. Knowing a vertex has many neighbors (degree) is useful. Knowing how many *different colors* its neighbors already have (saturation) is more useful, because that's a direct measure of how constrained your choices will be.

The **h-control-negative** arm tested random ordering. This produced a surprising finding: random ordering also improved over baseline (+0.0166), nearly matching the Largest-First improvement. The DIMACS files' natural vertex ordering is so adversarial that even shuffling randomly helps. This fact — that roughly 37% of DSatur's total gain comes simply from *not* using the original order, with 63% attributable to the saturation signal itself — became a precise, quantified principle.

One anomaly worth noting: DSatur actually *regressed* on queen7_7, using 11 colors instead of the baseline's 10. On this particular 7×7 chessboard graph, all vertices have nearly equal saturation degree and overall degree, so DSatur's tiebreaking degenerates to vertex index — restoring an adversarial order. The framework flagged this as a principle: vertex-transitive graphs are specifically resistant to saturation-based heuristics. That flag would matter later.

**Key principles extracted:** Vertex ordering is load-bearing. Dynamic saturation tracking is the mechanism, not just degree. The DIMACS natural order is mildly adversarial. le450_15c — the hardest graph in the suite — improved from 30 to 23 colors but remains far from χ=15: it requires something fundamentally different.

---

### Iteration 2: Build Color Classes, Not Just Pick Vertices

**Starting score: 0.9556 (multi-start RLF discovered as best arm) → h-main: 0.9540 (+0.0156 over DSatur)**

*A note on baselines: throughout this campaign, the h-main result sets the official score for each iteration — it's the primary hypothesis being tested. But sometimes an arm discovers something better. In Iteration 2, the robustness arm found multi-start RLF at 0.9556, which became the baseline for Iteration 3. This is the hypothesis bundle working as intended: structured exploration surfacing unexpected wins.*

DSatur works at the level of individual vertices — it always asks "which single vertex should I color next?" Iteration 2's research question was more ambitious: *what if instead of picking vertices one at a time, we build entire groups of non-conflicting vertices at once?*

This is the idea behind **Recursive Largest First (RLF)**, an algorithm from Frank Leighton in 1979.

#### Understanding Independent Sets

To understand RLF, you need one concept: an **independent set**.

An independent set is a group of vertices in a graph that have no edges between them — they're all strangers to each other. If you can find an independent set, you can color all its members with the same color: no two of them are adjacent, so there's no conflict.

Graph coloring is, at its core, a problem of partitioning vertices into independent sets. Each color class *is* an independent set. The fewer independent sets you need to cover all vertices, the fewer colors you use.

DSatur thinks in terms of vertices. RLF thinks in terms of independent sets — building each color class as a whole before moving to the next.

#### How RLF Builds a Color Class

Here's the key idea. When building a color class, RLF uses what's called the **block-counting rule**:

Among all candidate vertices, choose the one that *maximizes the number of other vertices it will block from joining the current class*.

When you add a vertex to a color class, its neighbors become "blocked" — they can't join the same class, because they're adjacent. Each blocked vertex also potentially blocks *its own* neighbors. RLF counts these second-degree blocks and uses them to prioritize: add the vertex that closes off the most future options.

The intuition: by aggressively blocking, you pack the current color class as tightly as possible. Every vertex you block now has to go into a later color class — but at least you've used the current class efficiently. You're thinking one step ahead at the color-class level, not just the vertex level.

---

#### 🎨 Interactive: Watch RLF Build Color Classes

*[Interactive animation: RLF on a queen6_6 graph, showing the blocked set growing as each vertex is added to the current independent set, color class by color class — linked as external HTML or embedded]*

---

The ablation arm tested RLF *without* block-counting — replacing it with a simple degree heuristic. The result was striking: not only did it fail to match RLF, it actually scored *below* DSatur (0.9249 vs 0.9384). Building independent sets is only better than DSatur when you're building them *correctly*. The block-counting rule isn't an optimization — it's the entire mechanism.

The super-additivity arm tested a DSatur+RLF ensemble: for each graph, run both and keep whichever uses fewer colors. Result: identical to RLF alone on all 22 graphs. RLF uniformly dominated DSatur — not on most graphs, on *every single one*. DSatur was retired.

And then the Kempe chains question, carried over from Part 1.

In the original experiment, I spent considerable effort trying to get OpenEvolve to implement Kempe chain post-processing — swapping color assignments along alternating-color paths to reduce the total color count. It never produced a working implementation. Here, I had the Executor implement it correctly and test it on every graph after RLF coloring. The result: **zero reductions on all 22 graphs**. RLF colorings are already Kempe-stable. Kempe chains, it turns out, can't help after RLF has done its work — there are no paths left to swap that would reduce colors. An entire family of post-processing approaches was ruled out in a single arm, with mathematical certainty.

**Key principles extracted:** Block-counting is the load-bearing mechanism of RLF, not the independent-set framing itself. RLF uniformly dominates DSatur. Kempe-chain post-processing cannot improve RLF colorings on this benchmark. le450_15c remains at 23 — unchanged, resistant to everything.

---

### Iteration 3: What If Randomness Is the Key?

**Starting score: 0.9556 → Ending score: 0.9615 (+0.0059)**

RLF is deterministic. Given the same graph, it always produces the same coloring. That's a limitation: there may be other valid colorings with fewer colors that RLF simply never reaches, because it always makes the same greedy choices.

The research question: *what if we run RLF multiple times with different starting conditions and keep the best result?*

The mechanism is called **multi-start RLF with IS-randomization**. Two sources of randomness are introduced:

1. **Seed diversity**: each run starts from a different first vertex when building the first independent set
2. **IS-randomization**: within each run, when two vertices are tied for the block-count criterion, choose randomly rather than by index

The hypothesis was that different starting points would explore different regions of the coloring space, and running K times adaptively -  more runs for small graphs that are cheap, fewer for large graphs that are expensive — would capture the gains without blowing the time budget.

The ablation arm isolated the two mechanisms cleanly. Seed diversity alone (same K-schedule, deterministic tiebreaks) improved queen11_11 from 14 to 13 colors but couldn't improve queen6_6. IS-randomization alone couldn't be tested directly, but the combination found queen6_6=7 (its chromatic number) while the seed-only version couldn't. The two mechanisms attack *different* graphs — seed diversity helps larger structured queens, IS-randomization helps smaller symmetric ones. Both are needed.

The robustness arm produced the most instructive result of the iteration: a refutation. The hypothesis predicted that uniform K=4 across all graphs would capture most of the gain. It captured *none*. The combined score was 0.9556 — byte-for-byte identical to the Iteration 2 baseline. The gain from multi-start RLF isn't gradual. It's discontinuous: you need at least K=6 for small graphs (n≤130), and anything less is equivalent to K=3 deterministic. This kind of sharp threshold would be invisible to a mutation-based approach, which would have noted "K=4 didn't help" and moved on without understanding *why*.

The Kempe chains question came up again, this time as the super-additivity arm. After multi-start RLF, would Kempe chains finally show any benefit? No. Zero reductions on all 22 graphs. Confirmed closed.

And le450_15c? Still 23. Every greedy and multi-start approach tested across three iterations — with different orderings, multiple seeds, randomized tiebreaks — made no further progress. The graph was accumulating a principle of its own.

**Key principles extracted:** IS-randomization and seed diversity are complementary mechanisms targeting different graph structures. The K-schedule gain is discontinuous — K=6 is a threshold, not a gradient. le450_15c is now confirmed resistant to all greedy and multi-start methods tested across three iterations. A different mechanism class is needed.

---

### Iteration 4: Stop Building — Start Repairing

**Starting score: 0.9615 → Ending score: 0.9690 (+0.0075)**

The first three iterations all worked the same way: find a better algorithm for building a valid coloring from scratch. DSatur picks better vertices. RLF builds better independent sets. Multi-start RLF explores more of the space. All of these are **construction heuristics**.

The principles accumulated over three iterations pointed at a ceiling. Once you have a good construction heuristic, the question changes. The fourth research question made a conceptual jump: *what if we stop building and start repairing?*

The algorithm is **TabuCol** (Hertz & de Werra, 1987). The idea is different in kind from anything tried before:

1. Start with a valid k-coloring from multi-start RLF
2. Forcibly try to squeeze it into k−1 colors: remap some vertices to a reduced color palette, deliberately introducing conflicts
3. Iteratively repair: at each step, identify every conflicted vertex and find the move — vertex v to color c — that most reduces the total conflict count
4. Keep a **tabu list**: recently moved vertices are temporarily forbidden from moving back to their old color, preventing the search from cycling
5. If conflicts reach zero, you have a valid (k−1)-coloring. Try k−2. Repeat until time runs out.

The key insight is step 3: TabuCol doesn't require a move to be beneficial. It will *increase* conflicts if that's the best available option. This is what allows it to escape local minima — temporarily making things worse to reach a region of the search space that opens up further improvement. The tabu list ensures it doesn't immediately undo that escape.

The conflict matrix cc[v][c] — which tracks how many neighbors of vertex v are currently colored c — makes each move evaluation O(1). This is the engineering detail that makes the whole thing practical within tight time budgets.

The main hypothesis was confirmed: combined score 0.9659, with le450_15c finally cracking from 23 to 22 colors. After three iterations of stubborn resistance, the first crack in le450_15c's armor — and it required a completely different mechanism class to produce it.

But the most interesting result came from the robustness arm. The classical recommendation for TabuCol's tabu tenure parameter is 7–15 (Hertz & de Werra's own suggestion). The h-main arm used tenure=7; the robustness arm varied it to tenure=11. Result: 0.9690, the best score across any arm in any iteration. queen7_7 dropped from 9 to 8 colors — an improvement the main arm couldn't achieve. The tenure=11 finding was unexpected. It became the campaign's best result, and the explanation — that queen graphs have longer search cycles requiring a longer "forbidden" period before the algorithm finds its way out — became a principle for future campaigns.

This is the hypothesis bundle doing what it's designed to do: the robustness arm wasn't testing whether TabuCol worked (h-main already confirmed that). It was probing sensitivity to a parameter — and in doing so, found a strictly better configuration that the primary investigation would never have reached.

A note on experimental methodology: Iteration 4's design phase included probe results — the designing agent ran the implementation and measured scores before committing to predictions. This is a known problem in experimental methodology called **HARKing** (Hypothesizing After Results are Known), and it's a real limitation of the current framework. However, the effect here is primarily one of efficiency rather than integrity: the agent used the probe as a signal that TabuCol was worth rigorous investigation, then ran a properly controlled multi-arm experiment. The ablation and control arms — which genuinely isolated mechanisms — provided causal evidence that no amount of probing could replace. The framework's limitation is that it doesn't prevent this, and future versions should enforce a formal separation between exploration and prediction.

**Key principles extracted:** TabuCol operates in conflict-repair space, sidestepping the construction ceiling. The tabu memory mechanism is load-bearing — random walk without tabu is no better than baseline. Tenure=11 is strictly better than tenure=7 for symmetric queen graphs, likely because their local search landscape has longer cycles. le450_15c cracks to 22 — reachable via local search, still far from χ=15.

---

## What the Framework Actually Learned

The principles accumulated across four iterations form a causal chain, not just a list of facts:

**RP-1/2 (Iter-1):** Vertex ordering matters. Dynamic saturation tracking is the mechanism. → This tells us *what signal to track*.

**RP-4 (Iter-1, confirmed across Iter-2 and 3):** le450_15c is resistant to all ordering-based methods. → This rules out an entire approach family before it's tried.

**RP-8 (Iter-2):** Block-counting is the load-bearing component of RLF. → This tells us *why* RLF works, not just *that* it works.

**RP-13 (Iter-3):** Kempe-chain post-processing cannot improve RLF colorings — they are already Kempe-stable. → This permanently closes a direction of inquiry.

**RP-16/17 (Iter-4):** TabuCol's tabu memory is load-bearing. Tenure=11 outperforms the classical tenure=7 on symmetric graphs. → These constrain the next investigation's starting point.

Each principle is a constraint on the next design. The Planner cannot propose testing DSatur variants after RP-9 (RLF uniformly dominates DSatur — established in Iteration 2). It cannot propose Kempe chains after RP-13. This is compounding knowledge in a specific, operational sense: the system gets narrower search space and sharper hypotheses with each iteration.

The overall score progression tells the quantitative story:

| Iteration | Algorithm | Combined Score | Δ |
|---|---|---|---|
| Baseline | Naive greedy | 0.8934 | — |
| 1 | DSatur | 0.9384 | +0.0450 |
| 2 | RLF (best arm: Multi-start RLF) | 0.9556 | +0.0172 |
| 3 | Multi-start RLF with IS-randomization | 0.9615 | +0.0059 |
| 4 | RLF + TabuCol (tenure=11) | 0.9690 | +0.0075 |

The gains are diminishing — which is expected. The easy improvements come first. But crucially, each iteration represents a genuine change in the *kind* of algorithm being used, not just parameter tuning. DSatur → RLF is a shift in granularity (vertices → color classes). RLF → TabuCol is a shift in approach (construction → repair). These are paradigm changes, not refinements.

---

## The Honest Comparison: Nous vs. OpenEvolve

Let me be direct about what the comparison does and doesn't prove.

**Nous clearly produced better results.** OpenEvolve stagnated at 0.9384 (DSatur). Nous reached 0.9690 — a gap of more than 0.03 combined score. Nous made three genuine paradigm shifts across four iterations. OpenEvolve made only one.

**But the comparison has a confound.** Nous used Claude Opus 4 for hypothesis design — a significantly more capable model than what drove OpenEvolve's mutations (earlier Claude and Gemini versions). We can't cleanly separate "better framework" from "better model." It's likely both contributed.

**What the framework difference explains, regardless of model:** OpenEvolve had no mechanism to rule out dead ends. It kept proposing post-optimization recoloring passes that achieved zero recolorings — in experiment after experiment, with different prompts. Nous ruled out Kempe chains definitively in a single arm (RP-13), and that principle was enforced in every subsequent iteration. No equivalent of RP-13 is possible in a mutation-based system, because there's no place to store "this approach is provably useless."

OpenEvolve also couldn't make the construction-to-repair conceptual jump. Every proposal was a variation on the greedy construction paradigm — different vertex orderings, different tie-breaking, different random restarts. Nous's fourth iteration crossed that boundary not because a mutation happened to produce TabuCol, but because the principle accumulation had explicitly eliminated the construction approach as a path to further improvement, forcing the designer to consider a different mechanism class entirely.

The deepest difference: OpenEvolve finds better scores. Nous builds a model of the problem.

---

## Conclusions: What This Tells Us — and What It Doesn't

### What worked

The hypothesis bundle structure genuinely changed the quality of knowledge produced. Having five arms per iteration meant each iteration answered not just "did it improve?" but "which component caused the improvement?", "what does this compare against?", and "where does it break down?" The robustness arm in particular was productive beyond its primary purpose — it surfaced the tenure=11 finding that became the campaign's best result.

The principle accumulation worked as designed. By Iteration 4, the Planner had a 17-principle map of the problem that ruled out entire families of approaches and focused the search on what remained genuinely open. This is the structural difference from mutation-based evolution: the system's search space *narrowed* with each iteration, rather than remaining the same size throughout.

### Limitation 1: Overfitting to 22 graphs

The principles extracted in this campaign are increasingly benchmark-specific. "IS-randomization is load-bearing for small symmetric queens" is a precise finding about queen6_6 and queen7_7. "Tenure=11 outperforms tenure=7 on symmetric graphs" is a finding about the DIMACS queen family. We have no evidence these findings generalize to random geometric graphs, register-allocation graphs from real compilers, wireless network frequency assignment problems, or any other graph class. The campaign optimized 22 particular graphs across 4 iterations. By Iteration 4, the system was learning the personalities of specific benchmark instances. This is a fundamental limitation: structured rediscovery on a fixed benchmark is not the same as general algorithmic insight.

### Limitation 2: No new algorithms were discovered

Every algorithm found in this campaign — DSatur (Brélaz, 1979), RLF (Leighton, 1979), TabuCol (Hertz & de Werra, 1987) — is documented in the literature. The system independently rediscovered 40 years of graph coloring research in four iterations. That's impressive in one reading. In another, it raises a pointed question: is the LLM *reasoning* about the problem, or is it *pattern-matching* to algorithms it encountered during training?

This matters because it's very hard to tell from the outside. The hypothesis bundle structure forces causal explanations, and those explanations were largely correct — but correct explanations are also exactly what you'd produce if you recognized the algorithm from training and then rationalized why it works. The honest answer is that we don't know. Genuine algorithmic novelty — something not present in the training corpus — remains an open question for frameworks like this.

Interestingly, OpenEvolve got *closer* to genuine novelty in one instance: the clique-based tie-breaking from Experiment 6. It was impractical (NP-hard subproblem in the inner loop) and the AI had no idea it was self-defeating — but it was a structural idea not obviously present in the standard literature. The mutation-based approach, because it doesn't pattern-match to known algorithms, may occasionally produce genuinely novel structures precisely because it's operating more blindly.

### Limitation 3: HARKing and probe discipline

The framework currently has no mechanism to enforce a clean separation between exploration and prediction. The designing agent can — and did — run full evaluations during the design phase and write predictions based on already-measured results. For Iterations 3 and 4, some arm predictions were effectively post-hoc confirmations of probe findings rather than genuine forecasts. The ablation and control arms still provided real causal value, but the scientific integrity of the h-main predictions was compromised. Future frameworks should instrument the design phase to log all evaluation calls and flag post-hoc predictions automatically.

### What's next

le450_15c sits at 22 colors with χ=15. That gap of 7 colors represents the campaign's unfinished business — and a useful pointer to what comes next.

The campaign established that construction heuristics hit a ceiling at 23 and TabuCol with a good seed gets to 22. But the academic literature has techniques that go further: hybrid approaches combining TabuCol with backtracking (DSATUR+backtrack), population-based methods that maintain diverse colorings and recombine them (evolutionary algorithms operating at the *coloring* level, not the code level), and exact methods with intelligent pruning for smaller graphs.

The hypothesis-driven framework is well-positioned to explore these systematically. Each of the known harder approaches has a specific mechanism that can be stated as a hypothesis, tested against controls, and compared to the accumulating principles. The question is whether the framework can identify the right mechanism from first principles — or whether it will again converge on what's already documented.

That's a worthwhile experiment. The benchmark is set. The principles are accumulated. The framework knows what it can rule out.

---

## Try It Yourself

The complete Nous campaign — all four iterations, all hypothesis bundles, all findings, all accumulated principles — is preserved at:

🔗 [github.com/eilamt/graph-coloring](https://github.com/eilamt/graph-coloring/tree/main/.nous/graph-coloring-v1)

The Nous framework itself is open-source:

🔗 [github.com/AI-native-Systems-Research/agentic-strategy-evolution](https://github.com/AI-native-Systems-Research/agentic-strategy-evolution)

The OpenEvolve graph coloring example from Part 1:

🔗 [github.com/algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve/tree/main/examples/graph_coloring)

---

*The interactive RLF animation referenced in Iteration 2 is hosted at [link]. All benchmark data uses the standard DIMACS graph coloring instances.*
