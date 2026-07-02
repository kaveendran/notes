# 11 — Reinforcement Learning: Learning from Consequence

Parent: [[00_CURRICULUM]] | Prev: [[10_PROBABILISTIC_ML]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Most ML learns from a labelled dataset someone handed you. **Reinforcement learning (RL) learns by doing** — it *tries* things, sees what happens, and keeps what worked. That is exactly how you'd tune a **drug-dosing schedule**: no dataset tells you the perfect dose, so you try a schedule, watch the patient's response (the reward), adjust, and repeat. It's also how an animal learns to **forage**: sample patches, remember which ones paid off, and lean toward the good ones. If a problem is "a sequence of decisions where good outcomes come *later* and you must learn from consequences," it's an RL problem.

### 2. The biology picture (no math symbols yet)

A mouse is dropped in a maze. At each moment it is somewhere (a **state**), it can move somewhere (an **action**), and occasionally it finds cheese (a **reward**). Its habit of "in this spot, tend to go left" is its **policy**. The mouse isn't told the map or where the cheese is — it just wanders, and over many runs its policy drifts toward whatever tends to end in cheese.

Two hard parts make RL its own field:

- **Exploration vs exploitation.** Do you return to the patch that already gave cheese (**exploit**), or try an unknown corridor that *might* be better (**explore**)? Always exploiting means you never discover the jackpot; always exploring means you starve while experimenting.
- **Credit assignment.** The cheese appears at step 50, but the *clever turn* happened at step 12. Which of the 50 actions deserves the credit? Untangling "which past action actually caused this reward" is the central puzzle.

> [!tip] The one idea
> No labels, just consequences. The agent's only teacher is **reward**, arriving late and noisily, and its job is to work backward to the actions that earned it.

### 3. Build it from zero

The whole setup is a loop between an **agent** and an **environment**:

- **State** $s$ — what the agent observes right now (maze cell; the patient's current vitals).
- **Action** $a$ — what it does (move left; give 10mg).
- **Reward** $r$ — a single number the environment hands back after the action (+1 cheese; patient improved).
- **Policy** $\pi(a \mid s)$ — the agent's strategy: the probability of taking action $a$ when in state $s$. This is the thing we're trying to *learn*.

**The goal is not the next reward — it's the total future reward.** Add up all rewards from now on, but count far-off rewards a little less (they're uncertain, and sooner is better). That discounted total is the **return** $G_t$:
$$G_t = r_{t+1} + \gamma\, r_{t+2} + \gamma^2\, r_{t+3} + \cdots = \sum_{k=0}^{\infty} \gamma^k\, r_{t+k+1}$$
Here $t$ is the current time step and $\gamma$ (gamma), a number in $[0,1)$, is the **discount factor**. $\gamma = 0$ means "only care about the next reward"; $\gamma$ near $1$ means "care deeply about the long game." The agent's true objective is to make the *expected* return as large as possible.

**Value functions summarize the future so you don't re-simulate it.** The **value** of a state, $V^\pi(s)$, is the return you *expect* to collect starting from state $s$ and following policy $\pi$ afterward — a one-number answer to "how good is it to be here?" The **action-value** $Q^\pi(s,a)$ answers "how good is it to take action $a$ here, then follow $\pi$?" If you knew the best $Q$, choosing the best action would be trivial: pick the $a$ with the highest $Q$.

**Learning from a surprise (the TD idea).** After acting you get $r$ and land in $s'$. You expected value $Q(s,a)$; you now estimate you'll actually get $r + \gamma \max_{a'} Q(s', a')$. The gap between them is the **surprise** (the TD error), and you nudge your estimate a little toward the truth:
$$Q(s,a) \leftarrow Q(s,a) + \alpha\big[\,\underbrace{r + \gamma \max_{a'} Q(s',a')}_{\text{what you now think}} - \underbrace{Q(s,a)}_{\text{what you thought}}\,\big]$$
$\alpha$ (alpha) is the **learning rate** — how big a step to take toward the surprise.

**Policy gradient, at a high level.** Instead of learning values and reading off actions, you can adjust the policy *directly*: run a whole episode, look at the return, and **increase the probability of the actions you took when the return was high**, decrease it when low. That is credit assignment by outcome — simple, and the basis of modern methods (it's how ChatGPT is fine-tuned with human feedback). Written compactly, you climb the gradient $\nabla_\theta J(\theta)$ of expected return $J$ with respect to the policy's parameters $\theta$.

### 4. See it — Mermaid diagrams

**The agent-environment loop (the whole game):**

```mermaid
flowchart LR
    A["Agent<br/>uses policy pi"] -->|"takes action a"| E["Environment"]
    E -->|"gives reward r"| A
    E -->|"gives new state s-prime"| A
```

**Exploration vs exploitation (the core dilemma):**

```mermaid
flowchart TD
    S["In state s, decide"] --> D{"Explore or exploit?"}
    D -->|"exploit"| X["Take best known action<br/>collect reward you trust"]
    D -->|"explore"| Y["Try an unknown action<br/>might discover something better"]
```

**Policy gradient (learn from the return):**

```mermaid
flowchart TD
    R["Run a full episode under policy pi"] --> G["Add up the discounted return G"]
    G --> Q{"Was the return high?"}
    Q -->|"yes"| U1["Raise probability of the actions taken"]
    Q -->|"no"| U2["Lower probability of the actions taken"]
    U1 --> P["Updated policy pi"]
    U2 --> P
    P --> R
```

### 5. Worked by hand (tiny numbers)

**A 3-day drug-dosing episode.** Each day gives a reward = patient improvement. Use discount $\gamma = 0.5$.

$$r_1 = 0 \quad r_2 = 1 \quad r_3 = 4$$

The return from the start of day 1:
$$G = r_1 + \gamma\, r_2 + \gamma^2\, r_3 = 0 + 0.5(1) + 0.25(4) = 0.5 + 1.0 = 1.5$$

Notice the big day-3 payoff of $4$ only contributes $1.0$ once discounted — that's $\gamma$ pulling far-off reward closer to zero.

**Now one learning step.** Say for some state-action pair you currently believe $Q(s,a) = 0$. You take $a$, receive $r = 1$, and land in $s'$ where the best you can do is $\max_{a'} Q(s',a') = 4$. With $\alpha = 0.1$ and $\gamma = 0.5$:
$$Q(s,a) \leftarrow 0 + 0.1\big[\,1 + 0.5(4) - 0\,\big] = 0.1 \times 3 = 0.3$$

Your estimate moved from $0$ toward the target of $3$, taking a $10\%$ step to $0.3$. Repeat this millions of times and $Q$ crawls to the truth — that slow crawl is why RL is famously sample-hungry.

### 6. Run it in Python

```python
import numpy as np

# Foraging as a 3-armed bandit: 3 food patches with unknown TRUE payoff rates.
true_reward = np.array([0.2, 0.5, 0.8])   # patch 2 (index 2) is secretly best
rng = np.random.default_rng(0)

Q      = np.zeros(3)      # our learned value estimate per patch
counts = np.zeros(3)      # how many times we've tried each patch
epsilon = 0.1             # 10% of the time: explore

for step in range(2000):
    # --- exploration vs exploitation ---
    if rng.random() < epsilon:
        a = rng.integers(3)          # explore: random patch
    else:
        a = int(np.argmax(Q))        # exploit: best-known patch

    # --- act, get a noisy reward (1 = found food, 0 = none) ---
    r = 1.0 if rng.random() < true_reward[a] else 0.0

    # --- update value estimate as a running average (a TD step) ---
    counts[a] += 1
    Q[a] += (r - Q[a]) / counts[a]

print("learned patch values:", Q.round(2))     # ~[0.2, 0.5, 0.8]
print("agent settled on patch:", int(np.argmax(Q)))  # 2, the best one
```

Run it. Starting from zero knowledge, the agent's estimates `Q` converge near the true payoffs and it learns to favor patch 2 — trial-and-reward, no labels anywhere.

### 7. 🔗 How this connects

- **← Prerequisite:** [[03_PROBABILITY_AND_STATISTICS]] — rewards, transitions, and policies are all random; return is an **expectation**, and exploration strategies (Thompson sampling, UCB) are pure probability.
- **→ Used next in:** [[13_PRODUCTION_ML]] — deploying an RL policy (dosing, recommendations, RLHF-tuned LLMs) means monitoring reward, guarding against reward hacking, and safe exploration in the wild.
- **⭐ Master patterns:** this note lives on pattern **(3) probability & optimization are duals** (maximizing *expected* return is optimization over a probability distribution) and pattern **(7) uncertainty is information** (exploration is deliberately seeking out what you're uncertain about) — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_08_POLICY_GRADIENT]] — implement REINFORCE and watch a policy improve purely from reward.

### 8. ✅ Check yourself

> [!question] Q1
> An episode gives rewards $r_1 = 0,\ r_2 = 2,\ r_3 = 2$ with discount $\gamma = 0.5$. What is the return $G$ from the start?
> > [!success]- Answer
> > $G = 0 + 0.5(2) + 0.25(2) = 1.0 + 0.5 = 1.5$.

> [!question] Q2
> Define, in one line each, **state**, **action**, **reward**, and **policy** for a mouse in a maze.
> > [!success]- Answer
> > **State** = where the mouse is; **action** = a move it can make; **reward** = a number like +1 for cheese; **policy** $\pi(a\mid s)$ = its strategy (probability of each move in each spot).

> [!question] Q3
> You always take the patch that has paid off before and never try new ones. Which failure of RL is this, and why is it bad?
> > [!success]- Answer
> > Pure **exploitation** with no **exploration** — you can get stuck on a mediocre patch and never discover a better one you never sampled.

> [!question] Q4
> Do one Q-learning update: $Q(s,a) = 2$, reward $r = 0$, $\max_{a'} Q(s',a') = 10$, $\alpha = 0.1$, $\gamma = 1.0$. What is the new $Q(s,a)$?
> > [!success]- Answer
> > $Q \leftarrow 2 + 0.1[\,0 + 1.0(10) - 2\,] = 2 + 0.1(8) = 2.8$.

> [!question] Q5
> In one sentence, what is the **credit assignment problem**?
> > [!success]- Answer
> > Figuring out **which of the many earlier actions** actually deserves credit (or blame) for a reward that arrives much later.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $s,\ a,\ r$ | state, action, reward |
| $\pi(a \mid s)$ | policy — probability of taking action $a$ in state $s$ |
| $\gamma$ | discount factor — how much a future reward is worth today |
| $G_t$ | return — total discounted future reward from time $t$ |
| $V^\pi(s)$ | value — expected return from state $s$ under policy $\pi$ |
| $Q^\pi(s,a)$ | action-value — expected return after taking $a$ in $s$, then following $\pi$ |
| TD error $\delta$ | the "surprise": target minus current estimate |
| $\alpha$ | learning rate — step size toward the surprise |
| $\nabla_\theta J(\theta)$ | policy gradient — direction to nudge policy params to raise return |
| $\varepsilon$-greedy | explore randomly with probability $\varepsilon$, else take the best known action |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (MDPs, Bellman equations, Q-learning/DQN, policy gradient, actor-critic, PPO, RLHF). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: RL is learning by consequence. An agent acts in an environment, receives rewards, and must figure out which past actions caused good outcomes. The credit assignment problem — attributing reward to the right past actions — is the core mathematical challenge.

---

## Theory

### The Markov Decision Process (MDP)

Every RL problem is formalized as an MDP:

```
MDP = (S, A, P, R, γ)

S = state space             (what the agent observes)
A = action space            (what the agent can do)
P(s' | s, a)                (transition dynamics: probability of next state)
R(s, a, s')                 (reward function: immediate feedback)
γ ∈ [0, 1)                  (discount factor: future rewards are worth less)
```

**The agent's goal**: find a policy π(a|s) that maximizes expected discounted return:

```
G_t = R_{t+1} + γR_{t+2} + γ²R_{t+3} + ... = Σ_{k=0}^∞ γᵏ R_{t+k+1}

E[G_t] → maximize over all possible policies π
```

Why discount? (1) Makes math well-defined for infinite horizons. (2) Future rewards are uncertain. (3) Financial analogy: money now > same money later.

---

### Value Functions: Summarizing Future Reward

**State-value function** V^π(s): expected return starting from state s under policy π
```
V^π(s) = E_π[G_t | S_t = s] = E_π[R_{t+1} + γV^π(S_{t+1}) | S_t = s]
                                 ───────────────────────────────────────
                                        Bellman equation for V^π
```

**Action-value function** Q^π(s, a): expected return starting from (s, a) under policy π
```
Q^π(s, a) = E_π[G_t | S_t = s, A_t = a] = E[R + γ V^π(S') | S=s, A=a]
```

**Optimal value functions** (take best action at each step):
```
V*(s) = max_a Q*(s, a)
Q*(s, a) = E[R + γ max_{a'} Q*(S', a') | S=s, A=a]     ← Bellman optimality equation
```

If you know Q*, you have the optimal policy: π*(s) = argmax_a Q*(s, a)

---

### Dynamic Programming: Exact Solutions for Small MDPs

**Policy Evaluation**: given π, compute V^π
```
Iterative update until convergence:
V_{k+1}(s) = Σ_a π(a|s) Σ_{s'} P(s'|s,a) [R + γ V_k(s')]
```

**Policy Improvement**: given V^π, find better π
```
π'(s) = argmax_a Σ_{s'} P(s'|s,a) [R + γ V^π(s')]
```

**Policy Iteration**: alternate evaluation and improvement → converges to optimal π*

DP requires full knowledge of P(s'|s,a). Real RL doesn't have this → we sample.

---

### Q-Learning: Off-Policy TD Control

Learn Q* by experiencing the environment (no model needed):

```
On each step (s, a, r, s'):
  Q(s, a) ← Q(s, a) + α [r + γ max_{a'} Q(s', a') - Q(s, a)]
                           ─────────────────────────────────
                                   TD error (δ)

Target: r + γ max Q(s', a')     ← what we wish Q(s,a) was
Current: Q(s, a)                ← what it currently is
Update: reduce the gap by α
```

Q-learning is guaranteed to converge to Q* (under certain conditions) regardless of the policy used to collect data — **off-policy**.

**Deep Q-Network (DQN)**: replace Q table with a neural network.
```
Loss: L = E[(r + γ max_{a'} Q_target(s', a') - Q(s, a))²]

Key tricks for stability:
  1. Experience replay: store transitions in buffer, sample randomly
     → breaks temporal correlations in training data
  2. Target network: separate Q_target (updated slowly)
     → prevents chasing a moving target
```

---

### Policy Gradient: Directly Optimize the Policy

Instead of learning value functions, directly optimize the policy:

```
Objective: J(θ) = E_{τ~π_θ}[G(τ)]    (expected return)

Policy gradient theorem:
  ∇_θ J(θ) = E_τ[Σ_t ∇_θ log π_θ(aₜ|sₜ) · G_t]

REINFORCE algorithm:
  1. Collect episode under π_θ
  2. For each step t: update θ ← θ + α · ∇_θ log π_θ(aₜ|sₜ) · G_t

Intuition:
  - Actions followed by high return → increase their probability (∇ log π · G > 0)
  - Actions followed by low return → decrease their probability
  - This is "credit assignment by return" — rough, high-variance estimate
```

**The variance problem**: G_t includes all future rewards, including unrelated ones. Solution: subtract a baseline.

```
∇_θ J(θ) = E[∇_θ log π_θ(aₜ|sₜ) · (G_t - b(sₜ))]

b(sₜ) = baseline (doesn't affect gradient in expectation)
Optimal baseline: b(s) = V^π(s)    (advantage function A = G_t - V(sₜ))
```

---

### Actor-Critic: Combining Value and Policy

```
Actor:   π_θ(a|s)   — policy (what to do)
Critic:  V_w(s)     — value function estimate (how good is this state)

Actor update: θ ← θ + α_θ · ∇_θ log π_θ(aₜ|sₜ) · Aₜ
Critic update: w ← w + α_w · δₜ · ∇_w V_w(sₜ)

Advantage: Aₜ = rₜ + γV_w(sₜ₊₁) - V_w(sₜ)   (TD error)
```

**A3C** (Asynchronous Advantage Actor-Critic): multiple workers collect experience in parallel.
**A2C** (synchronous version): simpler, equally effective.

---

### Proximal Policy Optimization (PPO)

Current standard for RL (used in ChatGPT RLHF):

```
Clip objective:
  L_CLIP(θ) = E[min(rₜ(θ)Aₜ, clip(rₜ(θ), 1-ε, 1+ε)Aₜ)]

  rₜ(θ) = π_θ(aₜ|sₜ) / π_θ_old(aₜ|sₜ)   (probability ratio)
  ε = 0.2 (clip range)

Intuition: don't move the policy too far in one update
  - If action was good (Aₜ > 0) and we increased prob (r > 1): clip at 1+ε
  - If action was bad (Aₜ < 0) and we decreased prob (r < 1): clip at 1-ε
  
Effect: conservative, stable updates — can't destroy policy in one step
```

---

### Exploration vs Exploitation

```
Exploitation: take the best known action
Exploration: try unknown actions that might be better

Dilemma: exploit too much → miss better options; explore too much → waste time

Strategies:
ε-greedy:     with prob ε: random; with prob 1-ε: greedy
Boltzmann:    π(a) ∝ exp(Q(s,a)/τ)    (τ=temperature controls exploration)
UCB:          a* = argmax[Q(s,a) + c√(log t / N(s,a))]  (optimism under uncertainty)
Thompson:     maintain uncertainty, sample from posterior
```

**Intrinsic motivation**: reward exploration of novel states (random network distillation, curiosity).

---

### RLHF: Connecting to LLMs

```
Step 1: Supervised fine-tuning (SFT)
  Train policy π₀ on human demonstrations

Step 2: Reward model training
  Humans compare outputs; train r(x, y) to predict preferences

Step 3: RL fine-tuning with PPO
  Objective: maximize E[r(x, y)] - β · KL(π_θ || π_SFT)
                                     ──────────────────────
                                     don't stray too far from SFT model

The KL penalty prevents reward hacking (generating strings that fool r but are bad)
```

---

## Lab Exercises

**Exercise 1**: Implement Q-learning on a gridworld.
```python
import numpy as np

class GridWorld:
    def __init__(self, size=5):
        self.size = size
        self.goal = (4, 4)
        self.reset()
    
    def reset(self):
        self.pos = (0, 0)
        return self._state()
    
    def _state(self):
        return self.pos[0] * self.size + self.pos[1]
    
    def step(self, action):
        dr, dc = [(-1,0),(1,0),(0,-1),(0,1)][action]
        r = max(0, min(4, self.pos[0]+dr))
        c = max(0, min(4, self.pos[1]+dc))
        self.pos = (r, c)
        done = (self.pos == self.goal)
        reward = 1.0 if done else -0.01
        return self._state(), reward, done

# Q-learning
env = GridWorld()
Q = np.zeros((25, 4))
alpha, gamma, epsilon = 0.1, 0.99, 0.1

for episode in range(5000):
    s = env.reset()
    for _ in range(200):
        # ε-greedy
        a = np.random.randint(4) if np.random.rand() < epsilon else Q[s].argmax()
        s_, r, done = env.step(a)
        # Q-learning update
        Q[s, a] += alpha * (r + gamma * Q[s_].max() - Q[s, a])
        s = s_
        if done: break

# Test: greedy policy from start
s = env.reset()
path = [env.pos]
for _ in range(20):
    a = Q[s].argmax()
    s, r, done = env.step(a)
    path.append(env.pos)
    if done: break
print(f"Path to goal: {path}")
```

**Exercise 2**: REINFORCE on CartPole.
```python
import torch, torch.nn as nn
import numpy as np

class Policy(nn.Module):
    def __init__(self, obs_size, n_actions):
        super().__init__()
        self.net = nn.Sequential(nn.Linear(obs_size, 64), nn.Tanh(), nn.Linear(64, n_actions))
    
    def forward(self, x):
        return torch.softmax(self.net(x), dim=-1)

# (See Lab 08 for the full REINFORCE training loop)
print("See LAB_08_POLICY_GRADIENT for complete implementation")
```

---

## Gotchas / Traps

- **Reward shaping is dangerous.** Adding extra reward signals can cause the agent to optimize the shaping instead of the true objective (reward hacking).
- **Off-policy methods (Q-learning) can diverge with function approximation** — this is why DQN needs experience replay and target networks.
- **Sparse rewards are brutal.** An agent exploring randomly may never get reward → learns nothing. Reward shaping or curriculum learning is needed.
- **RL sample efficiency is poor** vs supervised learning. PPO typically needs millions of environment steps. Real-world RL (robotics) requires careful design.
- **Credit assignment gets harder with longer horizons.** RLHF conversations are short for a reason.

## Resources

- Sutton & Barto — [Reinforcement Learning: An Introduction (free)](http://incompleteideas.net/book/the-book-2nd.html) ← the standard reference
- [David Silver UCL Lectures](https://www.davidsilver.uk/teaching/)
- [Spinning Up in Deep RL (OpenAI)](https://spinningup.openai.com/)
- [InstructGPT Paper (RLHF)](https://arxiv.org/abs/2203.02155)

## Next

→ [[12_GRAPH_NEURAL_NETWORKS]] — when data is a graph, not a grid or sequence
