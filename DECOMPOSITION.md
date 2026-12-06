# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

(Dimension: Subproblem Identification and Boundaries.)

- Break the task into named subproblems. For each: what does it do, in one or two sentences?

  1. **Shop simulator** — it runs the shop for one day. It takes a state and an action, and it gives the next state and the reward.
  2. **Score rule** — it gives one score to a policy. The score is the expected discounted profit from start stock 5, with γ = 0.95.
  3. **Order-up-to sweep** — it tries many "order up to S" rules and keeps the best S. It uses only the simulator.
  4. **Value iteration** — it uses the model P and R. It finds the exact best policy.
  5. **Q-learning** — it learns from days only, with no model. It updates Q(s,a) each day.
  6. **Change one condition** — it sets a delivery cost K > 0 and runs all three routes again.
  7. **Compare and save** — it compares the three routes and writes `results.json`.

- Do any two overlap? Is anything the task needs not covered by any of them? How would a reader check that your set is complete, and that no part appears twice?

  No, no two parts overlap. Each part has one job. Part 2 is used by parts 3, 4, 5 and 6, but it is not the same as them. Nothing is missing: the 7 parts cover the shop (1), the score (2), the three routes (3, 4, 5), the change (6), and the result (7). A reader can check two things. First, every route uses the same score rule (part 2). Second, every route gives a policy, and part 7 needs all policies and all scores.

- Is there a smaller set that still covers everything? If you kept two subproblems apart, why?

  I could put parts 3, 4 and 5 into one part called "three routes". But they need different things: sweep needs simulation, value iteration needs a model, Q-learning needs only experience. So I keep them apart. This difference is the main idea of the task.

## 2. Inputs, outputs and data flow

(Dimension: Specification of Inputs, Outputs and Data Flow.)

- For each subproblem: what goes in and what comes out, with names and types (and shapes, where there are arrays)?

  - **Part 1 — Shop simulator**
    - In: action `a` (int, units ordered), state `s` (int, stock on shelf).
    - Out: next state `s'` (int), reward `r` (float, tenge), done flag (bool).
  - **Part 2 — Score rule**
    - In: policy `π` (function: state → action), start stock = 5, γ = 0.95.
    - Out: score (float, tenge).
  - **Part 3 — Order-up-to sweep**
    - In: shop simulator (part 1), score rule (part 2).
    - Out: best S (int), best score (float).
  - **Part 4 — Value iteration**
    - In: table `P` (array, shape [S, A, S]), reward `R` (array, shape [S, A]), γ = 0.95.
    - Out: value vector `V` (array, shape [S]), policy `π` (array, shape [S]).
  - **Part 5 — Q-learning**
    - In: shop simulator (part 1), `alpha`, `epsilon`, days (int).
    - Out: Q table (array, shape [S, A]), policy `π` (array, shape [S]).
  - **Part 6 — Change one condition**
    - In: K > 0 (float), the three routes (parts 3, 4, 5).
    - Out: three scores and three regrets for this K.
  - **Part 7 — Compare and save**
    - In: all scores, all regrets, all costs.
    - Out: `results.json` file.

- How does data flow between the subproblems? Say which output feeds which input, in an order someone could follow. A small diagram or numbered list is fine.

  1. Part 1 gives the shop.
  2. Part 2 gives the score rule.
  3. Parts 3, 4 and 5 use parts 1 and 2. They give policies and scores.
  4. Part 6 uses parts 3, 4 and 5 with a new K.
  5. Part 7 uses all results and writes the file.

- Could someone implement one subproblem from your description alone, without seeing the others? What does each one do when its input is wrong or its result is not usable (for example, when it does not converge, or when a route returns a policy that is not allowed)?

  Yes. Each part has clear inputs and outputs. If input is wrong, the part gives an error. If the result is not usable, it gives a warning:
  - Part 1: `a < 0` → error.
  - Part 2: policy not allowed → error.
  - Part 3: no S works → returns the best found and a warning.
  - Part 4: no convergence → stops after max steps and says so.
  - Part 5: too few days → policy may be bad, but it still returns it.
  - Part 6: `K < 0` → error.
  - Part 7: a number is missing → it lists the missing data.

## 3. Constraints, assumptions and the reason for the split

(Dimension: Constraints, Assumptions and Justification of the Split.)

- Which constraints bear on which subproblem (what it may use, what it may not, what it must hold the same as the others)?

  - Part 3 and part 5 can use **only** simulation. They cannot use the model.
  - Part 4 can use **only** the model `P` and `R`. It cannot use days.
  - All routes must use **the same** score rule (part 2) and **the same** γ = 0.95.
  - Part 5 must run on **the same 10 seeds** as part 3.

- Which assumptions are you making, and for which subproblem does each matter?

  - The shop is infinite (no end). This matters for part 4.
  - The score has no simulation noise. This matters for part 2.
  - The state and action space is small. This matters for part 4 (table size).
  - The delivery cost K > 0. This matters for part 6.

- Why this split and not another? Name **one specific alternative split you considered and rejected**, and say why you rejected it.

  Because each route needs different things. This is the main idea of the task. I considered one big part called "find the best policy". I rejected it because the three routes need different inputs (model vs. experience). If they are one part, we cannot see this difference.

- Which single assumption would hurt your approach most if it were wrong?

  That the state space is small. If it is big, the table in part 4 is too big. Then value iteration is too slow.
