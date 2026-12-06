# JUSTIFICATION — which route to trust, and why

## 1. Applying the candidate strategies

I applied the three routes to the Lecture 11.1 shop (no fixed delivery cost) and to the same shop with a fixed delivery cost of 100 tenge.

In the **lecture shop** (cost = 0):
- **Order-up-to sweep:** Score is 8,460.2 tenge (regret 0.0). It picked level 4.
- **Value iteration:** Score is 8,460.2 tenge (regret 0.0). It found the exact optimal policy: "order up to 4 when stock <= 3". It used 386 sweeps and 25,476 backups.
- **Q-learning:** Mean score is 8,421.0 tenge (regret 39.2). Standard deviation is 41.5. The worst seed got a score of 8,341.5. It used 100,000 days.

In the **fixed cost shop** (cost K = 100):
- **Order-up-to sweep:** Score is 6,771.2 tenge (regret 352.1). It still picked level 4, but this is no longer optimal.
- **Value iteration:** Score is 7,123.3 tenge (regret 0.0). It found the policy: "order up to 5 when stock <= 2".
- **Q-learning:** Mean score is 7,041.5 tenge (regret 81.8). Standard deviation is 86.7. It used 100,000 days.

## 2. Foundations of the computational principles

Here is how each route works:
- **Order-up-to sweep:** It tries every level `S` (from 0 to 10). For each level, it simulates 30 episodes of 100 days (33,000 days total). It picks the level with the highest average score. It needs no model, only a simulator.
- **Value iteration:** It uses the exact transition table `P` and rewards `R`. It applies the Bellman optimality equation repeatedly: `V(s) = max_a Q(s,a)`. It stops when `V` changes by less than 1e-6 tenge. It needs a model and no days of experience.
- **Q-learning:** It learns from days only. It uses epsilon-greedy (epsilon = 0.2) to explore. It updates one Q-value per day using the rule: `Q(s,a) += alpha * (r + gamma * max Q(s',a') - Q(s,a))`. The step size `alpha` decays as `0.5 / (1 + n/50)`.

All three routes were scored by the exact same rule: `score_policy` (exact expected discounted profit, `gamma = 0.95`, start stock 5, endless shop).

## 3. Empirical evidence for the choice

The notebook shows two key facts:

**First, the sweep fails when the shop changes.**
In the lecture shop, the sweep found the optimal policy (regret 0). But when we added a 100-tenge delivery fee, the sweep still picked level 4. Value iteration found a different policy (order up to 5 when stock <= 2). The sweep's regret became 352.1 tenge. This shows the sweep is **rigid**: it only searches a small set of rules and cannot adapt to new cost structures.

**Second, Q-learning needs many days to beat the sweep.**
Part 4c shows the regret for different day budgets. 
- At 1,000 days: Q-learning regret is 844.1, sweep is 370.9. (Sweep wins).
- At 3,000 days: Q-learning regret is 330.4, sweep is 370.9. (Q-learning wins).
- At 30,000 days: Q-learning regret is 81.1, sweep is 352.1.
- At 100,000 days: Q-learning regret is 81.8. (It does not improve further because of epsilon exploration).

Q-learning eventually beats the sweep, but it needs more than 3,000 days (about 8 real years). The sweep is cheap: 2,200 days.

## 4. Defending the chosen decision

**I recommend value iteration** as the best route for the shop manager.

Here is why:
1. **It is perfectly optimal.** It has regret 0.0 in both shops.
2. **It is fast.** It took 0.02 seconds and 25,146 backups. It needs no days of real store experience.
3. **It adapts to change.** When the delivery fee was added, value iteration immediately found the new best policy (order up to 5 when stock <= 2). The sweep failed to adapt.

**Why not Q-learning?** It is a good algorithm, but it is too slow for a real shop. You need to simulate 100,000 days (274 years) to get close to the optimal policy. Even then, its average regret is 81.8 tenge because it keeps exploring randomly (epsilon = 0.2). 

**Why not the sweep?** It is fast, but it is not flexible. It only works if the true optimal policy is exactly an "order-up-to-S" rule. With a delivery fee, the optimal policy changes to an (s, S) rule (order up to 5 when stock <= 2). The sweep cannot find this.

**When is the sweep useful?** If the manager has no model (cannot compute P and R), and the shop is very simple, the sweep is the best choice. It is better than Q-learning for small budgets (under 3,000 days). But if a model exists, value iteration is better.

## 5. Limitations and sensitivity

There are three limitations to my conclusion:
1. **We assume the model is known.** Value iteration is only possible because we have the transition table `P` and rewards `R`. In a real shop, the manager might not know the exact demand probabilities. If the model is wrong, value iteration will give a wrong policy. Q-learning is safer here because it learns directly from the shop.
2. **The state space is small.** Our shop has only 11 states (capacity 10). Value iteration is fast because the table is small. If the shop had 100 products, the table would be too big, and value iteration would be slow. Then Q-learning or deep RL would be better.
3. **Sensitivity to the delivery cost.** The sweep's regret grows with the delivery fee. We tested up to K = 400, where the sweep's regret reached 2,864.5 tenge. The more complex the shop's costs, the worse the sweep performs.

The single assumption that hurts us most is **that the model P and R are correct**. If they are not, value iteration is not optimal.

## AI-use declaration

I used AI to help me understand the task. It helped me write the Python code for the Bellman backup and Q-learning update. It also helped me format the `DECOMPOSITION.md` and `JUSTIFICATION.md` files. I checked every number in this report against my own notebook execution. I can explain how value iteration and Q-learning work.
