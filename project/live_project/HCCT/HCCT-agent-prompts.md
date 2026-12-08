# HCCT: agent prompts for four text-only tasks

▼▼▼ SHARED BRIEF: COPY FROM HERE ▼▼▼

# ROLE AND GOAL

You are a careful senior front-end engineer working inside an existing repository: **HCCT (Human Cognitive Capability Taxonomy) web prototype v0.2**. It is a vanilla JS web app, already split into modules, with CSS already separated. It currently contains one measurable task, a 12-level **n-back ladder** (working memory), a profile page, and local-storage persistence.

I am adding more **text-only tasks** (stimuli are letters and digits, nothing graphical). Each task has a difficulty ladder running from the **easiest measurable level to a deliberately "impossible" level**.

# CONTEXT YOU MUST RESPECT (project principles)

HCCT is an exploratory research prototype, not a validated test. The code must show these principles:

- **Unknown is not low.** A level with no valid evidence is "Unassessed". A block that cannot be scored is "Not scored". Neither is ever shown or stored as a low score.
- **Non-hierarchical.** No global score, no total IQ, no ranking, no cross-task composite.
- **Construct separation.** Capability is not motivation, practice or experience. Show confounds next to every task.
- **Observable evidence + uncertainty.** Every level shows an evidence rating (1 valid block = Low, 2 = Moderate, 3 or more = Better). Show uncertainty on difference scores.
- **Reproducibility.** Every block stores its random seed, so it can be regenerated exactly.
- Wording: say "very unlikely", never "proven impossible". Say "this task", never "your intelligence".

# STEP 0: DISCOVER BEFORE YOU WRITE ANYTHING

Read the repository first. Do not assume file names. Then print a short **Integration Map** in chat:

1. Folder and file tree (only the relevant parts).
2. Where the n-back task lives: its module shape (exports and fields), how levels are defined, how a block is run, how it is scored and validated.
3. The shared engine pieces I can reuse. Look for: seeded RNG, `mean` and other math helpers, storage wrapper (try/catch around `localStorage`), refresh-rate measurement, timing-drift measurement, `visibilitychange` abort, validity flags and flag text, level statistics and evidence rating, profile chart, JSON/CSV export, page navigation, task/level UI components.
4. What is currently hard-wired to n-back and will need generalising.
5. The CSS file(s), CSS variables, and the existing class names you will reuse (for example `.card`, `.metric`, `.flag`, `.ladder`, `.lv`, `.st`, `.notice`, `.btn`, `.rbtn`, `.stage`, `.cell`).

Continue straight away unless you find a conflict with the rules below. If you do, stop and ask.

# HARD RULES

1. **Do not change n-back behaviour, scoring, level definitions, or stored data.** Existing records must still load. Changes to shared files are **additive** and backward compatible. Do not rename existing exports.
2. **Reuse, don't duplicate.** If the engine already has a helper, import it. If it needs a small generalisation, make it and list it in your report.
3. **No CSS rewrite.** Reuse existing classes and CSS variables. If you must add styles, put them in a new file or section, built only from the existing variables, and keep them minimal.
4. **Text only.** Stimuli are characters rendered as text (large monospace). No images, canvas, SVG (other than the existing profile chart), emoji, or colour that carries meaning.
5. **No new dependencies or build tools** unless the repo already uses them.
6. **Pure logic is separate from the DOM.** Generators and scorers are pure functions: no DOM, no `Date.now`, no `Math.random`. They take a seed and use the engine's seeded RNG. This lets them be tested in Node.
7. **Timing.** Use `performance.now()` and schedule against absolute onsets, as n-back does. Record timing drift. Abort and discard the block if the tab is hidden. For exposures shorter than 100 ms, count display frames (use the measured refresh rate) and record the actual frames used.
8. **Practice mode** gives feedback and is never stored. **Recorded mode** gives no feedback and is stored.
9. **Storage** goes through the existing try/catch wrapper. Use key `hcct-<taskId>-blocks`. If storage is unavailable, still show the result and say it could not be saved.
10. **Input.** Keyboard and on-screen buttons (touch). Avoid the keys n-back uses unless the screens cannot overlap. Provide `aria-live` text for status messages.
11. **Parallel forms.** A new random seed per block, so repeated blocks are different but equivalent.
12. **Do not invent claims.** Capability-link weights are hypotheses and must be labelled as such, exactly as the n-back panel does.

# TASK MODULE CONTRACT

Make every task a module that mirrors the n-back module's shape. If n-back has no explicit shape, define a minimal one and adapt n-back to it **without changing its behaviour**. Each task module provides:

```
meta        { id, name, groups[], construct, procedure, stimuli, primaryMetric,
              difficultyAxis, confounds[], validityRules[] }       // the "task card"
links       [{ capability, weight, kind: primary|secondary|confound, note }]
levels      [{ id, tier, ...parameters }]                          // easiest -> impossible
ruleText(level)            -> string shown to the person
generate(level, seed, mode)-> block spec (pure)
score(level, spec, responses) -> metrics (pure)
validate(metrics, level, timing) -> { valid, flags[] }
statusPolicy(levelBlocks)  -> { status, evidence, ... }            // task-specific
run UI hooks               (start, handle input, finish)           // DOM allowed here
```

# STORED BLOCK RECORD

```
{ id, ts, taskId, levelId, mode:"assessment", seed, valid, flags:[],
  metrics:{...}, timing:{mean,max}, device:{hz,dpr,w,h,touch,ua} }
```

# TESTING (required)

Write plain Node tests (`node tests/<task>.test.js`, using `node:assert`, no framework) for the generator, scorer and validator. Cover: exact trial counts and balances, determinism (same seed gives the same block), variation (different seeds differ), and scorer behaviour on synthetic responders. Each task section below lists its specific cases. Also do a syntax check of every JS file you touched. Run all tests and paste the results.

# DEFINITION OF DONE (check each one)

- [ ] Integration Map printed
- [ ] n-back untouched and still working (run its existing tests, if any, and open the page)
- [ ] All levels of the task playable, with practice and recorded modes
- [ ] Task card (meta + links) visible in the Lab page
- [ ] Profile shows the task (chart, level table, evidence, flags) without breaking n-back
- [ ] JSON/CSV export includes the task
- [ ] Tests written and passing; syntax check clean
- [ ] No console errors on page load, navigation, a full practice block, a full recorded block

# REPORT FORMAT (end of run)

1. Files created and changed (one line each).
2. Shared-engine changes (what, why, backward compatibility).
3. How to run the tests, with the output.
4. Deviations from this brief, and why.
5. Open questions or things I should check by hand.

▲▲▲ END SHARED BRIEF ▲▲▲

---

▼▼▼ RUN 0: FOUNDATION (multi-task engine). COPY FROM HERE ▼▼▼

# RUN 0: make the engine multi-task. No new game yet.

After Step 0, make only these changes. Do not add a new task in this run.

1. **Task registry.** One place that lists task modules (`id`, `name`, module). n-back is the first entry. The Lab page gets a task selector, and the existing n-back view is the default. Level ladder, rule text, task card and construct map render from the selected module.
2. **Per-task status policy.** Today, statuses come from d′ thresholds. Move them behind `statusPolicy` per task. Keep n-back's current policy and numbers identical. Define two policy types:
   - `capability`: Mastered / Developing / Not yet / Unassessed (n-back, and later tasks 1 to 3).
   - `calibration`: Near-optimal / Cautious / Risk-seeking / Unassessed (used later by task 4). Calibration labels must be styled neutrally, with no green/red "good/bad" meaning.
3. **Generic profile.** The Profile page loops over registered tasks. For each task: headline cards, a per-level bar chart whose value axis, thresholds and unit come from the task, a level table (blocks, first, latest, mean of last 3, status, evidence), recent blocks with validity flags, and the "what this profile can and cannot say" note. Tasks with no data show "No recorded blocks yet" (Unassessed). Add an explicit line: "There is no combined score across tasks."
4. **Export.** JSON and CSV include all tasks. The CSV gets generic columns (`taskId, levelId, seed, valid, flags, primary metric name, primary metric value`) plus the existing n-back columns, unchanged.
5. **Storage migration.** Existing n-back data under its current key must keep working with no migration needed.
6. **Tests.** Add tests for the registry, for the n-back status policy (same outputs as before for sample data), and for the generic CSV.

Acceptance: n-back behaves exactly as before. The task selector lists only n-back. The profile for n-back looks and behaves the same. Then follow the report format.

▲▲▲ END RUN 0 ▲▲▲

---

▼▼▼ RUN 1: LETTER FLANKER. COPY FROM HERE ▼▼▼

# RUN 1: add task `flanker` (attention and interference control)

**Task card**
- Construct: selective attention and interference control (Attention › Selective attention; Inhibition › Cognitive inhibition). Plain definition: how well a person responds to the centre letter while ignoring the letters around it.
- Procedure: a string of letters appears. Report the **middle** letter's response group with a key. Ignore the others.
- Stimuli: consonants only. Response mapping: **H and K → left key (F)**; **S and C → right key (J)**. Neutral flanker letter: `X`. Mask letters: random consonants from `B D F G J L M N P Q R T V W X Z`, which never contain H, K, S or C.
- Primary metric: **accuracy on incongruent trials** (used for status). Secondary: median RT of correct trials per condition; **interference cost** = median RT incongruent minus median RT congruent, shown only with a seeded bootstrap 95% interval. Label it "unreliable" if the interval is wider than 100 ms or any condition has fewer than 10 correct trials. The status never uses the interference cost, because difference scores are unreliable.
- Examples: congruent `HHHHH`, incongruent `SSHSS`, neutral `XXHXX`.

**Block:** 60 scored trials, 12 practice trials. Blank interval before each trial is seeded jitter between 400 and 700 ms. The response window is measured from stimulus onset.

**Ladder (easiest to impossible)**

| L | Tier | String length | Trial mix (scored) | Exposure | Response window |
|---|---|---|---|---|---|
| 1 | Easy | 1 (no flankers) | 60 single | until response | 3000 ms |
| 2 | Easy | 3 | 60 neutral | until response | 3000 ms |
| 3 | Moderate | 3 | 30 congruent + 30 incongruent | until response | 2500 ms |
| 4 | Moderate | 5 | 30 + 30 | until response | 2000 ms |
| 5 | Hard | 7 | 30 + 30 | until response | 1500 ms |
| 6 | Hard | 7 | 30 + 30 | 200 ms | 1300 ms |
| 7 | Very hard | 9 | 30 + 30 | 150 ms | 1200 ms |
| 8 | Very hard | 9 | 30 + 30 | 100 ms, then 100 ms random-consonant mask | 1000 ms |
| 9 | Extreme | 11 | 30 + 30 | 50 ms, then 100 ms mask | 900 ms |
| 10 | Impossible | 11 | 30 + 30 | 1 frame (about 17 ms at 60 Hz), then 100 ms mask | 800 ms |

L10 is designed so typical performance is expected to sit near chance (50%). Describe it as "very unlikely to be reliable", never as proven impossible. The UI must say that very short exposures depend on the display refresh rate.

**Generator rules**
- Target letter and response side are balanced: exactly half of the trials per condition need the left key.
- Incongruent: all flankers are one letter from the **opposite** response group (for example, target H gives flankers S or C).
- Congruent: all flankers equal the target.
- The same target letter never appears more than 3 times in a row. Trial order is seeded-shuffled.

**Validity flags** (block becomes "Not scored" when `invalid`)
- `invalid`: no responses at all; timing drift max above 300 ms; tab hidden.
- `warning`: omissions above 25%; anticipations (RT under 150 ms) above 15%; one key above 90% of responses (stuck key); timing drift mean above 40 ms.

**Status policy: `capability`**, on the mean of the last 3 valid blocks per level of incongruent accuracy (chance is 0.5): **Mastered ≥ 0.90**, **Developing ≥ 0.75**, otherwise **Not yet**. L1 and L2 have no incongruent trials, so use overall accuracy there.

**Profile value axis:** incongruent accuracy, 0.5 (chance) to 1.0, with threshold lines at 0.75 and 0.90.

**Construct map (hypotheses)**
- Attention › Selective attention: 0.7, primary
- Inhibition › Cognitive inhibition: 0.5, primary (informative from L3 upward)
- Information processing › Cognitive speed: 0.3, secondary
- Perception › Visual recognition: 0.2, secondary (letter identification under brief exposure)
- Execution › Response speed: 0.2, confound
- Display refresh rate, motivation, practice: confounds

**Tests**
- Trial counts and balance per level (45 of each condition where required, left/right balance, no run above 3).
- Determinism and variation across seeds.
- Scorer: a perfect responder gives accuracy 1 and a finite interference cost with a correct sign; a random responder is about 0.5 over many seeds; an always-left responder raises the stuck-key flag; no responses gives `invalid`.
- Bootstrap interval: same seed gives the same interval; width shrinks as trials increase.
- Status policy: boundaries at 0.75 and 0.90, evidence rating by block count, "Unassessed" with no valid blocks.

▲▲▲ END RUN 1 ▲▲▲

---

▼▼▼ RUN 2: TASK SWITCHING. COPY FROM HERE ▼▼▼

# RUN 2: add task `switching` (flexibility)

**Task card**
- Construct: cognitive flexibility (Adaptation › Behavioral flexibility; Attention › Attentional switching). Plain definition: how well a person changes between rules, and how much that costs in time and accuracy.
- Procedure: a cue letter says which rule to apply to the digit (or letter-digit pair) on screen. Answer with F or J.
- Rules and keys (levels 1 to 9): **P** (parity): odd = F, even = J. **M** (magnitude): below 5 = F, above 5 = J. **V** (vowel/consonant, from L8): vowel = F, consonant = J. Digits are 1 to 9, **excluding 5**. Letters for V: vowels `A E I U`, consonants `B D F G K M P R S T`.
- **Level 10 uses inconsistent mappings:** P: odd = F; M: above 5 = F; V: consonant = F. This is allowed at L10 only, and the rule text must say so.
- Primary metric: **accuracy** (used for status). Secondary: median RT of correct trials; **switch cost** = median RT on switch trials minus on repeat trials (with a seeded bootstrap 95% interval, flagged "unreliable" when wider than 150 ms or when a condition has fewer than 10 correct trials); **mixing cost** = median RT on repeat trials in a mixed level minus median RT at L1 or L2 for the same rule. Mixing cost is shown only if the person has a valid L1 or L2 baseline; otherwise show "needs a baseline", never zero.
- Status never uses the costs, only accuracy.

**Block:** 80 scored trials, 16 practice. Display, in text: the cue letter and the stimulus. "CSI" is the cue-to-stimulus interval (the cue shows alone first, then the stimulus appears). With CSI 0 the cue and stimulus show together.

**Ladder (easiest to impossible)**

| L | Tier | Rules | Sequence | CSI | Window |
|---|---|---|---|---|---|
| 1 | Easy | P only (pure) | none | 0 (cue shown) | 3000 ms |
| 2 | Easy | M only (pure) | none | 0 (cue shown) | 3000 ms |
| 3 | Moderate | P, M | predictable AABB (switch every 2 trials) | 800 ms | 3000 ms |
| 4 | Moderate | P, M | random, 50% switch | 800 ms | 2500 ms |
| 5 | Hard | P, M | random, 50% switch | 500 ms | 2000 ms |
| 6 | Hard | P, M | random, 50% switch | 200 ms | 1800 ms |
| 7 | Very hard | P, M | random, 50% switch | 0 | 1500 ms |
| 8 | Very hard | P, M, V (letter-digit pair) | random, about 67% switch | 0 | 1500 ms |
| 9 | Extreme | P, M, V | no immediate repeats (100% switch) | 0 | 1100 ms |
| 10 | Impossible | P, M, V, inconsistent mappings | 100% switch | cue flashes 80 ms, stimulus shows with it | 700 ms |

L10 is designed so performance is expected to be low for nearly everyone. Describe it as "very unlikely to be performed accurately".

**Generator rules**
- The number of switch trials is **exact** (within 1 trial of the target rate), not a coin flip per trial.
- Response congruency is balanced: about half of the stimuli give the **same key** under all relevant rules, half give different keys (tolerance ±10%).
- No immediate repetition of the same stimulus. No key used more than 4 times in a row.
- Rule counts are balanced for L8 and above.

**Validity flags**
- `invalid`: no responses; timing drift max above 300 ms; tab hidden.
- `warning`: omissions above 25%; anticipations (under 150 ms from stimulus onset) above 15%; stuck key above 90%; fewer than 10 correct trials in either the switch or the repeat condition.

**Status policy: `capability`**, on the mean of the last 3 valid blocks of overall accuracy (chance is 0.5), with omissions counted as errors: **Mastered ≥ 0.90**, **Developing ≥ 0.75**, otherwise **Not yet**.

**Profile value axis:** accuracy 0.5 to 1.0, thresholds at 0.75 and 0.90. Also show a small second table of switch and mixing costs with their uncertainty and the reliability labels.

**Construct map (hypotheses)**
- Adaptation › Behavioral flexibility: 0.7, primary
- Attention › Attentional switching: 0.6, primary
- Memory › Working memory › Mental updating: 0.3, secondary (keeping rules active)
- Inhibition › Cognitive inhibition: 0.3, secondary (suppressing the previous rule)
- Information processing › Cognitive speed: 0.3, secondary
- Execution › Response speed, rule-key mapping learning, practice: confounds

**Tests**
- Exact switch counts per level (including the AABB pattern at L3 and 100% at L9, L10).
- No immediate stimulus repetition; congruency balance within tolerance; digit 5 never appears.
- Mapping tables: for each rule and stimulus, the correct key matches the spec, including the inverted L10 mappings.
- Scorer: synthetic RTs with a **known injected switch cost** (for example +120 ms on switch trials) must recover that cost exactly (no noise), and approximately with noise. Mixing cost returns "needs a baseline" with no L1/L2 data.
- Perfect responder gives accuracy 1; random gives about 0.5; stuck key raises the flag.
- Status boundaries and "Unassessed".

▲▲▲ END RUN 2 ▲▲▲

---

▼▼▼ RUN 3: NUMBER AND LETTER SERIES. COPY FROM HERE ▼▼▼

# RUN 3: add task `series` (inductive reasoning)

**Task card**
- Construct: inductive reasoning (Reasoning › Inductive reasoning; Information processing › Abstraction). Plain definition: finding the rule in a sequence and applying it.
- Procedure: a series is shown with its last term missing, such as `2, 4, 8, 16, ?` or `B, E, H, K, ?`. The person **types** the next term and presses Enter, or presses the **"Can't be determined"** button (also available at every level, so it never gives anything away).
- Stimuli: integers within ±9999, no fractions. Letter series use A to Z with no wrap-around (generated so they never pass Z). This task may use vowels and the full alphabet.
- Primary metric: **correct answers out of 8 items** (used for status). Secondary: median time of correct items, timeouts, **false declines** (pressed "Can't be determined" on a solvable item), **false answers** (typed an answer on an underdetermined item).

**Block:** 8 items (2 practice items), with a visible countdown as text, such as `00:18`. Items within a block are ordered from easier to harder within the level's families.

**Rule families**, ranked by complexity (the generator and the checker both use this registry):
- C1: constant step (±k, k from 1 to 9), numbers or letters
- C2: multiplier (×2, ×3, ×−1 is not allowed)
- C3: second-order (steps grow: +1, +2, +3, or +2, +4, +6)
- C4: two interleaved series (odd and even positions follow different C1/C2 rules)
- C5: recurrence on the previous two terms (Fibonacci-like: a(n) = a(n−1) + a(n−2); and a(n) = 2·a(n−1) − a(n−2))
- C6: composed two-step cycle (for example +3 then ×2, repeating)
- C7: letter series interleaved with a number series, with offset rules
- C8: squares, cubes or triangular numbers with a constant offset
- C9: third-order differences or two nested cycles

**Ladder (easiest to impossible)**

| L | Tier | Families | Terms shown | Time per item | Underdetermined items |
|---|---|---|---|---|---|
| 1 | Easy | C1 (+ only) | 5 | 20 s | 0 of 8 |
| 2 | Easy | C1 (±, larger k) | 5 | 20 s | 0 |
| 3 | Moderate | C2 | 5 | 20 s | 0 |
| 4 | Moderate | C3 | 6 | 30 s | 0 |
| 5 | Hard | C4 | 7 | 30 s | 1 |
| 6 | Hard | C5 | 6 | 30 s | 1 |
| 7 | Very hard | C6, C7 | 7 | 45 s | 1 |
| 8 | Very hard | C8 | 6 | 45 s | 1 |
| 9 | Extreme | C9 | 7 | 45 s | 1 |
| 10 | Impossible | 4 items: very hard solvable (C9 and nested C6/C7) + 4 items: underdetermined | 5 to 7 | 45 s | 4 of 8 |

**The ambiguity checker (core of this task, build it first)**
- Implement `consistentAnswers(shownTerms)`: runs **every** registered family against the shown terms and returns the set of distinct next terms predicted by every family that fits all shown terms.
- A solvable item is generated from a chosen family and accepted **only if** `consistentAnswers` returns exactly one value, equal to the intended answer. Otherwise regenerate (seeded, with a retry limit; fail loudly if the limit is hit).
- An underdetermined item is generated by truncating a series until `consistentAnswers` returns **two or more** distinct values, each from a plausible simple family. Its correct response is "Can't be determined".
- No two items in a block share the same rule and parameters. No repeated series between practice and scored items.

**Scoring rules**
- Solvable item: correct only if the typed answer equals the intended answer. A timeout is wrong and counted as a timeout.
- Underdetermined item: correct only if the person pressed "Can't be determined". A typed answer is a false answer.
- At L10, a person who always presses "Can't be determined" scores 4 of 8 and shows 4 false declines. This is intended.
- At L10, say in the UI that this level also probes whether the person notices when a problem cannot be resolved (self-monitoring), not only reasoning.

**Validity flags**
- `invalid`: no items attempted (all timeouts); tab hidden mid-item.
- `warning`: more than 3 timeouts; every item answered with "Can't be determined".

**Status policy: `capability`**, on the mean of the last 3 valid blocks of items correct: **Mastered ≥ 7 of 8**, **Developing ≥ 5**, otherwise **Not yet**. Uncertainty note: with only 8 items per block one item moves the score by 12.5 points, so say "a single block is a rough hint".

**Profile value axis:** items correct 0 to 8, thresholds at 5 and 7. At L10 also show false declines and false answers.

**Construct map (hypotheses)**
- Reasoning › Inductive reasoning: 0.8, primary
- Information processing › Abstraction: 0.5, primary
- Memory › Working memory: 0.4, secondary
- Metacognition › Self monitoring: 0.3, secondary (informative mainly at L5 and above, and at L10)
- Arithmetic fluency and prior exposure to number series: confounds
- Typing speed: confound for time, not for accuracy

**Tests**
- For **10,000 seeds per family**, every solvable item has exactly one consistent answer equal to the intended answer; all terms are within bounds; letter series never wrap.
- Every underdetermined item has two or more consistent answers.
- Per-level counts: 0, 1 or 4 underdetermined items as specified; the other items belong to the level's families.
- No duplicate series within a block; determinism and variation across seeds.
- Scorer: all-correct, all-timeouts, all "Can't be determined" (L10 gives 4 of 8 and 4 false declines), and mixed cases.
- Status boundaries and "Unassessed".

▲▲▲ END RUN 3 ▲▲▲

---

▼▼▼ RUN 4: TEXT RISK GAME. COPY FROM HERE ▼▼▼

# RUN 4: add task `risk` (decision under risk)

This task uses the **`calibration`** policy created in Run 0. It does **not** grade people as mastered or not yet. Risk preference is partly motivation and personality, not a capability, so labels must be neutral and descriptive.

**Task card**
- Construct: decision making under risk, with learning from outcomes (Decision making › Risk assessment; Learning › Reinforcement learning; Prediction › Outcome prediction). Plain definition: how a person adjusts how much risk they take as they learn the odds.
- Procedure: each round, press **Pump** (key P) to add 1 point to the round's pot, or **Bank** (key B) to keep the pot. Each pump may "burst" the round and the pot is lost. A round ends on a burst or on banking. Display is text only, for example: `Round 7 of 20 · Pot 12 · Banked 87`. A burst shows `BURST. Pot lost.` Never use graphics or colour meaning.
- Primary metric: **risk index** = adjusted pumps (mean pumps on **unburst** rounds) divided by the mean analytic optimal pumps for the rounds. Reference: 1.0.
- Secondary: **efficiency** = mean actual pot per round (bursts count as 0) divided by the mean analytic expected-optimal pot; number of bursts; **post-burst change** (pumps in the next round minus pumps in the burst round) and **post-bank change**, shown as descriptive numbers; learning trend = adjusted pumps in the last third of rounds minus the first third.

**Block:** 20 rounds (4 practice rounds). Burst points for all rounds are **pre-drawn from the seed**, so a block is reproducible. Cap at 128 pumps per round.

**Optimal pumps (pure function `optimalPumps(roundSpec)` and `expectedPot(roundSpec, k)`)**
- Uniform burst point on 1..M (the round bursts on pump number equal to the burst point). Expected pot for banking after k pumps = k × (M − k) / M; optimum near M/2.
- Constant hazard h per pump (disclosed levels): expected pot = k × (1 − h)^k; the optimum is the integer k maximising it.
- Compute by brute force over k = 0..cap. Do not hard-code closed forms.

**Ladder (easiest to impossible)**

| L | Tier | Odds information | Burst mechanism | Extra |
|---|---|---|---|---|
| 1 | Easy | disclosed: "Burst chance per pump: 2%" | constant hazard 2% | none |
| 2 | Easy | disclosed 8% | constant hazard 8% | none |
| 3 | Moderate | disclosed 20% | constant hazard 20% | none |
| 4 | Moderate | disclosed and rising: "Burst chance on next pump: x%" updates every pump | uniform burst point, M = 16 | none |
| 5 | Hard | hidden | uniform, M = 32 | learn from experience |
| 6 | Hard | hidden, two **announced** round types: A (M = 8) and B (M = 64) | uniform per type, random order | type label shown each round |
| 7 | Very hard | hidden | M = 16 for rounds 1 to 10, **unannounced** switch to M = 48 for rounds 11 to 20 | none |
| 8 | Very hard | hidden | uniform, M = 32 | 2 s limit per decision (a timeout auto-banks and counts as a timeout) |
| 9 | Extreme | hidden | M drifts: random walk between 8 and 64, seeded | none |
| 10 | Impossible | hidden | M redrawn every round, log-uniform on 4..128, unannounced | no learnable structure |

At L10 no strategy can be learned. Describe it as "descriptive only: no policy can reach the optimum". Optimal pumps and efficiency are still computed from the true per-round M, for reference.

**Validity flags**
- `invalid`: no pumps and no banks in the whole block; tab hidden.
- `warning`: more than 4 timeouts (L8); banked at 0 pumps in more than half of the rounds (likely not engaging); pumped to the cap in more than 3 rounds.

**Status policy: `calibration`**, on the mean of the last 3 valid blocks of risk index: **Near-optimal 0.8 to 1.2**, **Cautious below 0.8**, **Risk-seeking above 1.2**, "Unassessed" with no valid blocks. Show the evidence rating as in the other tasks. Add this fixed text on the page: "These labels describe behaviour in this game. They are not ranks and not measures of ability. A cautious choice can be a good decision."

**Profile value axis:** risk index with a reference line at 1.0 and shaded band 0.8 to 1.2. Do not colour bars as good or bad.

**Construct map (hypotheses)**
- Decision making › Risk assessment: 0.7, primary
- Learning › Reinforcement learning: 0.5, primary (levels 5 and above)
- Prediction › Outcome prediction: 0.4, secondary
- Risk preference, motivation, loss tolerance: **confounds**, and a dominant influence at this task. State this on the task card.

**Tests**
- `optimalPumps` and `expectedPot` against an independent brute-force loop for uniform M in {8, 16, 32, 64} and hazards {0.02, 0.08, 0.2}. Check, for example, that M = 32 gives an optimum near 16.
- Pre-drawn burst points: reproducible from the seed; empirical mean over many seeds matches the specified distribution within tolerance; L7 changes M at round 11; L9 stays within 8..64; L10 values within 4..128.
- Disclosed hazard text at L1 to L4 matches the true mechanism.
- Scorer on synthetic policies: a policy that always banks at the optimum gives risk index about 1 and efficiency about 1; one that always banks at 1 pump gives a low index and efficiency; one that pumps until it bursts gives a high index. Bursts and adjusted pumps are counted correctly.
- Calibration status boundaries (0.8, 1.2) and "Unassessed".

▲▲▲ END RUN 4 ▲▲▲
