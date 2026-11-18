# Research proposal workspace — Perplexity Research Fellowship

Prepared 2026-11-18. Status: **thinking aid, not submission copy.**

> **Compliance note.** The official portal states: "You should write your application
> without assistance from other humans or AI models. Submitting writing from other
> humans or AI models as your own will result in permanent disqualification from
> employment at Perplexity." ([Fellowship application portal](https://jobs.ashbyhq.com/Perplexity/ab076e26-adf1-414f-a006-7b1bdc9247c8), application instructions; verified against the live Ashby API 2026-11-18.)
> Use this file to decide *what* you think. Write the application yourself, in your own
> words, with no AI assistance. Nothing here is prose to paste into a form.

---

## 1. Recommended direction — process rewards for wide-and-deep research agents

This is the single most concrete opening in the lab's primary sources. The evidence:

- WANDR is an open 500-task benchmark + harness, released as arXiv `2608.14747` and
  GitHub `perplexityai/wandr`. ([WANDR — intro / footer](https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep))
- The lab's own error analysis says **discovery is the first structural bottleneck**
  and **evidence/excerpt quality is the dominant source of loss**. The median task
  spans 50 members and 4 records per member (245 records); the corpus holds
  170,495 source-backed records. ([WANDR — "What we found"](https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep))
- The post's "What's next" section explicitly proposes RL on WANDR: **record/branch-level
  rewards, partial credit, curricula, and held-out sibling tasks**. ([WANDR — "What's next"](https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep))
- The baseline is low and the headroom is quantified: best system 0.363 soft F1 /
  0.133 hard F1; 14.9-minute median, 3.82M tokens and $5.20 per task. ([WANDR — "What we found"](https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep))
- The lab has already published an RL recipe on adjacent problems: on-policy GRPO
  with gated reward aggregation `R = r_base·s − pen_eff` to prevent reward hacking.
  ([Advancing search-augmented LMs — "Reward design"](https://research.perplexity.ai/articles/advancing-search-augmented-language-models))

**The gap, stated plainly:** the benchmark exposes a rich record/branch structure and
a known failure mode, but the reported training signal is sparse end-task F1. The lab
has published that a dense structural reward is exactly what it wants next.

### Hypothesis (yours to rewrite)

> Structure-aware process rewards derived from WANDR's existing record graph will
> improve research-agent quality at matched compute, because they assign credit to the
> discovery and evidence-selection steps that the published error analysis identifies
> as the dominant loss.

### Method sketch — compare three reward shapes

1. **Sparse baseline.** Final-task soft/hard F1 only. This is the honest control.
2. **Record-level partial credit.** Score each discovered/branch record against the
   170,495-record corpus using the benchmark's existing soft-F1 machinery; no new
   human labels required.
3. **Process reward on discovery + evidence quality.** Reward the two measured failure
   modes, with an explicit penalty term to prevent reward hacking — mirror the lab's
   published gated form `R = r_base·s − pen_eff`. ([Advancing search-augmented LMs — "Reward design"](https://research.perplexity.ai/articles/advancing-search-augmented-language-models))

Add the other two published asks as experiments, not as new contributions:
- **Curriculum** ordered by measured task width/depth.
- **Held-out sibling tasks** to test whether gains generalize rather than memorize.

### Evaluation (pre-register it; they value honest baselines)

- Primary: WANDR soft F1 and hard F1, overall and bucketed by width/depth.
- Diagnostic: discovery recall at the record level; evidence/excerpt precision.
- Efficiency: cost and tokens per task (WANDR spans $0.03–$324.83/task, so efficiency
  is a real axis, not a footnote). ([WANDR — "What we found"](https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep))
- Generalization: gap on held-out sibling tasks.
- Ablations: each reward component removed in turn, matched compute.

The lab states it values "controls, ablations, honest baselines, and simple explanations."
([MTS posting — "Qualifications"](https://jobs.ashbyhq.com/Perplexity/849874fd-ccb4-4d7e-8551-29c5a418e2c7)) Design the experiments to show that, not to show a single winning number.

### Twelve-week shape (the fellowship is 3 months)

| Weeks | Work |
|---|---|
| 1–3 | Reproduce WANDR harness baseline; instrument record-level scoring. |
| 4–6 | Implement the three reward shapes; small-scale on-policy RL on a task subset. |
| 7–9 | Curriculum + held-out sibling experiments; full ablations. |
| 10–12 | Writeup; release code, reward implementation, and eval artifacts. |

"Open by default" is the lab's stated norm, so plan to release artifacts. ([Frontier Research homepage — "Open by default"](https://research.perplexity.ai/))

---

## 2. The outside-discipline hook — the strategic center

The fellowship explicitly recruits from *outside* AI: physics, cognitive science,
quant finance, theoretical mathematics. It says "you may be new to AI." ([Fellowship page — "Who we're looking for"](https://www.perplexity.ai/hub/research/fellowship))
A generic ML proposal wastes that advantage. Lead with a rigorous method from your
own field and aim it at the published gap.

**Fill this slot yourself** — pick the row that is actually yours, then replace the
placeholder with a method you can defend in an interview:

| If your field is | Angle onto the WANDR gap |
|---|---|
| Physics | Information-theoretic or statistical-measure scores for evidence quality; sequential experiment design under a fixed tool budget aimed at the discovery bottleneck. |
| Cognitive science | Models of human information-seeking and source evaluation as a prior or reward for agent search; test agent behavior against human research behavior. |
| Quant finance | Sequential decision-making and risk-adjusted reward shaping; a position-sizing analog for tool-call budgets under the observed $0.03–$324.83 cost spread. |
| Mathematics | Principled partial-credit metrics on the record graph; a branch-quality metric with generalization guarantees on held-out sibling tasks. |

The fellowship asks for "technical depth in your chosen field" and "an understanding of
how people actually work, think, and seek information in your areas of expertise." ([Fellowship page — "Who we're looking for"](https://www.perplexity.ai/hub/research/fellowship))
That is the sentence your background should answer.

---

## 3. Two alternates if WANDR does not fit your skills

- **Continual learning / agent memory.** The lab published a skill loop (evidence →
  reflection → verification → activation) with 80,000+ skills for 20,000+ users and
  SkillLearnBench improving 43.8% → 62.5%. Work on verification, forgetting controls,
  or skill-quality eval beyond SkillLearnBench. ([Self-improving skills — "Introduction" / "Evaluations"](https://www.perplexity.ai/hub/blog/self-improving-skills))
- **Multi-objective RL and reward design.** The search-augmented-LM post names KL drift
  at scale, multi-objective RL, and long-horizon multi-tool trajectories as open. ([Advancing search-augmented LMs — "Conclusion"](https://research.perplexity.ai/articles/advancing-search-augmented-language-models))

Both are source-backed directions. WANDR remains the best first choice because its
"What's next" section is an explicit invitation.

---

## 4. Risks and honest limits

- The lab can change direction; these posts describe published work, not a committed
  project for you. Treat them as alignment signals, not promises.
- The fellowship is **research only, no side projects** — do not pitch a product or a
  startup. ([Fellowship page — "What you can expect"](https://www.perplexity.ai/hub/research/fellowship))
- Computation on 10,000+ GPUs is an asset of the lab, not something you can reproduce
  before being accepted. A proposal is a plan, not a finished result. ([Frontier Research homepage — "The Work"](https://research.perplexity.ai/))
- No fellow names, committee names, cohort size, acceptance rate, or essay questions
  are published. See the brief's "Unverified gaps" section.

---

## Sources

Full citations and the evidence base live in `perplexity-research-fellowship.md` in
this directory. Links above resolve to the same primary sources.
