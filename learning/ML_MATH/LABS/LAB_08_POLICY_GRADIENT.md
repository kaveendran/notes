# LAB 08 — Policy Gradient: REINFORCE on CartPole

Parent: [[../00_CURRICULUM]] | Theory: [[../11_REINFORCEMENT_LEARNING]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds the whole lab from zero, using a biology story about **learning a treatment protocol by trial and reward**. Every symbol is explained *before* it is used, and the logic only moves forward. The lab code below trains on **CartPole** (a physics toy that installs in one line and shows learning fast), but CartPole is a *stand-in*: balancing a pole is mathematically the same problem as tuning a drug-dosing schedule or an experimental protocol by trying things and getting scored. When you reach the **"Advanced track begins here"** divider you'll be ready for the original lab. Go top-to-bottom.

### 1. Why you should care (what you'll build + bio framing)

You'll build **REINFORCE**, the simplest algorithm that learns purely from **trial and reward** — no labeled "correct answers", just a score after you act. This is the setting whenever there's no dataset of right moves, only feedback on what you tried:

- **Adaptive drug dosing**: each day you read the patient's state and choose a dose; weeks later you're scored on outcome. No one hands you the optimal schedule — you must discover it.
- **Experimental protocol optimization**: pick reagent concentrations / temperatures / timings, run the assay, get a yield. Repeat, keep what works.
- **Sequential lab decisions**: which experiment to run next to learn the most.

CartPole gives you the same loop in seconds instead of weeks, so you can watch the learning happen. This is the runnable core of the reinforcement-learning module ([[11_REINFORCEMENT_LEARNING]]).

### 2. The biology picture (no symbols yet)

Picture a clinician-in-training with amnesia. Each morning they see the patient's numbers (blood pressure, glucose, the pole's tilt — whatever the "state" is). They must **act** (give drug A or drug B; push the cart left or right). The body responds, time passes, and eventually a **reward** arrives: patient stable = good, patient crashed = bad.

They can't be told the right dose — nobody knows it. So they learn a **policy**: a habit that maps "what I see" to "what I tend to do." The learning rule is brutally simple: after an episode, look back at everything you did; **make the actions that preceded good outcomes more likely, and the ones that preceded bad outcomes less likely.** Do this over hundreds of episodes and a competent protocol emerges from scratch.

Two honest difficulties, both of which you'll see in the lab:

- **Credit assignment**: the patient recovered — but which of the 30 doses actually helped? REINFORCE bluntly credits *every* action that came before the reward.
- **Uncertainty is unavoidable and useful**: the policy is a *probability* over actions, not a fixed rule. Early on it's uncertain and explores; as it learns, it grows confident where the answer is clear. Keeping some randomness is how it discovers better protocols instead of getting stuck.

### 3. The key idea from zero (single-directional)

**State** $s$ = what you observe right now (for CartPole: cart position, cart velocity, pole angle, pole angular velocity). **Action** $a$ = what you do (push left = 0, push right = 1). **Reward** $r$ = the score you get for a step (+1 for every step the pole stays up).

**Policy** $\pi_\theta(a \mid s)$ = "the probability of taking action $a$ when I see state $s$." It's a small neural network with weights $\theta$ that reads $s$ and outputs a probability for each action. Read $\pi$ as "policy" and the subscript $\theta$ as "controlled by tunable weights."

**Return** $G_t$ = the *total future reward* after time $t$, with later rewards discounted so nearer ones count more:
$$G_t = r_t + \gamma\, r_{t+1} + \gamma^2\, r_{t+2} + \cdots$$
$\gamma$ (gamma, between 0 and 1, e.g. 0.99) is the **discount** — "a reward now is worth a bit more than the same reward later." $G_t$ is the number that tells each action how well things ultimately went.

**The learning rule** (policy gradient) nudges the weights to raise the probability of actions that led to high return:
$$\theta \;\leftarrow\; \theta + \alpha \sum_t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\; \cdot\; G_t$$
In words: for each action you took, push its log-probability **up** in proportion to the return $G_t$ that followed. Good outcomes ⇒ do that more; bad outcomes (low/negative $G$) ⇒ do that less. The $\nabla_\theta$ ("gradient") just means "the direction in weight-space that increases this" — the same gradient ascent from the optimization module, now applied to a *probability model*. That fusion is master pattern (3): **probability and optimization are duals.**

**One catch, one fix.** The raw estimate is **noisy** (high variance) — one lucky episode can shove the weights the wrong way. The fix is a **baseline** $b(s)$: subtract a running estimate of "how good this state usually is," so you learn from how much *better than expected* an action was (its **advantage** $G_t - b(s_t)$) rather than the raw score. It cancels noise without biasing the answer — a direct use of pattern (7): **uncertainty is information**, and reducing needless variance is what makes learning stable.

### 4. See it — the trial-and-reward loop

```mermaid
flowchart LR
    S["state s<br/>(patient readings / pole angle)"] --> POL{{"policy<br/>pi(a given s)"}}
    POL --> A["action a<br/>(dose / push)"]
    A --> ENV{{"environment<br/>(body / cart)"}}
    ENV --> R["reward r"]
    ENV --> S2["next state s-prime"]
    S2 --> POL
    R --> RET["returns G_t<br/>(discounted future reward)"]
    RET --> UP["policy update<br/>up-weight actions<br/>with high advantage"]
    UP --> POL
```

### 5. Warm-up by hand (tiny numbers)

Suppose one short episode lasted 3 steps and you got reward $+1$ each step: rewards $= [1, 1, 1]$. Use discount $\gamma = 0.9$. Compute the returns **backwards** (each step's return = its reward plus the discounted return of the next step):

$$G_2 = 1$$
$$G_1 = 1 + 0.9 \cdot G_2 = 1 + 0.9 = 1.9$$
$$G_0 = 1 + 0.9 \cdot G_1 = 1 + 0.9 \cdot 1.9 = 2.71$$

So the **first** action gets the most credit ($2.71$) because it was followed by the most future reward — exactly the logic `compute_returns` uses in Part 1. Now the policy update raises the log-probability of the action taken at step 0 the most.

**Where the baseline helps:** imagine the state at step 0 is usually worth about $b = 2.5$. Then the advantage is $G_0 - b = 2.71 - 2.5 = 0.21$ — only *slightly* better than normal, so nudge gently. Without the baseline you'd act as if $2.71$ were a huge signal and overreact. Same mean, far less jitter.

### 6. Setup in Python (skeleton + shapes)

```python
import torch, torch.nn as nn, torch.nn.functional as F

# State is a small vector; actions are a few discrete choices.
# CartPole: state has 4 numbers, 2 actions. A dosing task might have
# state = [BP, glucose, ...] and actions = {lower, hold, raise dose}.

class Policy(nn.Module):
    def __init__(self, obs_dim, n_actions, hidden=64):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(obs_dim, hidden), nn.Tanh(),
            nn.Linear(hidden, n_actions),
        )
    def forward(self, s):
        return F.softmax(self.net(s), dim=-1)   # a probability per action

def discounted_returns(rewards, gamma=0.99):
    G, out = 0.0, []
    for r in reversed(rewards):     # walk backwards, exactly like section 5
        G = r + gamma * G
        out.insert(0, G)
    return torch.tensor(out)

# Training loop, in words:
#   1) run an episode with the current policy -> states, actions, rewards
#   2) returns  = discounted_returns(rewards)
#   3) loss     = -(log_prob(actions) * (returns - baseline)).mean()
#   4) loss.backward(); optimizer.step()    # gradient ASCENT via a negated loss
```

This is the whole lab in miniature. Note the **minus sign** in the loss: PyTorch *minimizes*, but we want to *maximize* reward, so we minimize the negative — that's the gradient-ascent rule from section 3 in disguise.

### 7. 🔗 How this connects

- **← Module:** [[11_REINFORCEMENT_LEARNING]] — REINFORCE is the foundational algorithm of that note (policies, returns, the policy-gradient theorem, the log-derivative trick). The probability groundwork (sampling, expectation, variance, log-likelihood) is in [[03_PROBABILITY_AND_STATISTICS]].
- **⭐ Master patterns:** this lab makes pattern **(3) probability and optimization are duals** literal — you do gradient ascent *on a probability distribution* over actions — and pattern **(7) uncertainty is information** shows up twice: the policy's randomness *is* exploration, and the baseline exists purely to tame estimator variance. Both are catalogued in [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Map:** [[00_CURRICULUM]] — see where this sits in the full path.

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> Rewards for an episode are $[1, 1]$ with $\gamma = 0.5$. What are the returns $G_0$ and $G_1$?
> > [!success]- Answer
> > Backwards: $G_1 = 1$. $G_0 = 1 + 0.5 \cdot 1 = 1.5$. The earlier action is credited with more future reward.

> [!question] Q2
> Why is the policy a *probability* over actions rather than a single "best" action?
> > [!success]- Answer
> > Randomness = **exploration**. If the agent always took its current-favorite action it could never discover a better one, and there'd be no varied outcomes to learn from. As learning progresses the distribution sharpens where the right move is obvious.

> [!question] Q3
> The update multiplies $\nabla_\theta \log \pi(a_t\mid s_t)$ by $G_t$. In plain words, what happens to an action that was followed by a *high* return? By a *negative* return?
> > [!success]- Answer
> > High return ⇒ its probability is pushed **up** (do it more in that state). Negative return ⇒ probability pushed **down** (avoid it). The return is the "how much / which way" signal.

> [!question] Q4
> What problem does the baseline $b(s)$ fix, and why doesn't it bias the result?
> > [!success]- Answer
> > It fixes **high variance** — raw returns make the gradient jump around, so learning is unstable. Subtracting a state-value baseline centers the signal on "better or worse than expected." In expectation the baseline term contributes zero to the gradient, so the estimate stays **unbiased** — same mean, less noise.

> [!question] Q5
> Map CartPole onto a biology task: what are the state, action, reward, and one episode in an adaptive drug-dosing problem?
> > [!success]- Answer
> > State = the patient's current readings; action = the dose/drug you choose this step; reward = a per-step or final health score; one episode = one full patient treatment course from start to outcome.

### 9. 🌉 Bridge into the lab

You now have the five nouns — **state, action, reward, policy, return** — and the one verb: **raise the probability of actions that beat the baseline.** The lab below implements exactly this: Part 1 is the policy network and `compute_returns` (your backwards sum); Part 2 is the training loop with and without a baseline; Part 3 plots the learning curve and shows the baseline crushing variance; Part 4 reveals the physics the policy discovered from rewards alone; Part 5 proves the gradient estimator is unbiased with the log-derivative trick. Symbol decoder for the denser notes:

| Lab notation | Primer words |
|---|---|
| $\pi_\theta(a\mid s)$ | policy: probability of action $a$ in state $s$, weights $\theta$ |
| $G_t$, $\gamma$ | return (discounted future reward); $\gamma$ = discount factor |
| $\nabla_\theta \log \pi$ | direction in weight-space that makes that action more likely |
| baseline $b(s)$ / $V(s)$, advantage $G_t - b(s_t)$ | "how good is this state usually" / "how much better than usual this action was" |
| $\nabla \mathbb{E}[f] = \mathbb{E}[f\,\nabla\log p]$ | the log-derivative trick — why $\log\pi$ appears at all |

---
### ⏭️ Advanced track begins here
---

> **What you build**: The REINFORCE policy gradient algorithm from scratch. Train a neural network to balance a pole on a cart. You will directly see the credit assignment problem, experience replay, and what it means to optimize under uncertainty.

---

## Objective

1. Implement REINFORCE (vanilla policy gradient)
2. Implement baseline subtraction (variance reduction)
3. Train on CartPole-v1 until consistent 500-step episodes
4. Visualize learning curve and understand what the agent is learning
5. Compare with and without baseline

---

## Setup

```python
pip install torch numpy matplotlib gymnasium
```

---

## Part 1: REINFORCE from Scratch

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import numpy as np
import matplotlib.pyplot as plt
import gymnasium as gym

torch.manual_seed(42)
np.random.seed(42)

class PolicyNetwork(nn.Module):
    """
    The policy π_θ(a|s): given state s, output action probabilities.
    
    CartPole state: [cart_position, cart_velocity, pole_angle, pole_angular_velocity]
    CartPole actions: {0: push left, 1: push right}
    """
    def __init__(self, obs_dim, n_actions, hidden_dim=64):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(obs_dim, hidden_dim),
            nn.Tanh(),             # Tanh works well for RL (smooth, bounded)
            nn.Linear(hidden_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, n_actions),
        )
    
    def forward(self, x):
        logits = self.net(x)
        return F.softmax(logits, dim=-1)
    
    def select_action(self, state):
        """Sample an action from the policy and return log probability"""
        state_tensor = torch.FloatTensor(state).unsqueeze(0)
        probs = self.forward(state_tensor)
        dist = torch.distributions.Categorical(probs)
        action = dist.sample()
        log_prob = dist.log_prob(action)
        return action.item(), log_prob


class ValueNetwork(nn.Module):
    """
    Baseline V(s): estimates expected return from state s.
    Used to reduce variance in policy gradient.
    """
    def __init__(self, obs_dim, hidden_dim=64):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(obs_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, 1)
        )
    
    def forward(self, x):
        return self.net(x).squeeze(-1)


def compute_returns(rewards, gamma=0.99):
    """
    Compute discounted returns G_t = Σ_{k≥t} γ^{k-t} r_k
    
    This is the KEY: every action gets credit for ALL future rewards,
    discounted by how far in the future they occur.
    """
    returns = []
    G = 0
    for r in reversed(rewards):
        G = r + gamma * G
        returns.insert(0, G)
    return torch.FloatTensor(returns)


def collect_episode(env, policy, render=False):
    """Collect one episode of experience"""
    state, _ = env.reset()
    states, actions, log_probs, rewards = [], [], [], []
    
    done = False
    while not done:
        action, log_prob = policy.select_action(state)
        next_state, reward, terminated, truncated, _ = env.step(action)
        done = terminated or truncated
        
        states.append(state)
        actions.append(action)
        log_probs.append(log_prob)
        rewards.append(reward)
        
        state = next_state
    
    return states, actions, log_probs, rewards
```

---

## Part 2: Training Loop — REINFORCE with Baseline

```python
def train_reinforce(use_baseline=True, n_episodes=1000, gamma=0.99,
                    lr_policy=1e-3, lr_value=1e-3):
    """
    REINFORCE algorithm:
    
    For each episode:
      1. Collect trajectory using current policy
      2. Compute returns G_t for each timestep
      3. Update policy: θ ← θ + α ∇_θ Σ_t log π(a_t|s_t) · (G_t - b(s_t))
      
    With baseline:
      b(s_t) = V(s_t) — reduces variance without introducing bias
    """
    env = gym.make('CartPole-v1')
    obs_dim = env.observation_space.shape[0]
    n_actions = env.action_space.n
    
    policy = PolicyNetwork(obs_dim, n_actions)
    policy_optimizer = torch.optim.Adam(policy.parameters(), lr=lr_policy)
    
    if use_baseline:
        value_net = ValueNetwork(obs_dim)
        value_optimizer = torch.optim.Adam(value_net.parameters(), lr=lr_value)
    
    episode_rewards = []
    moving_avg = []
    
    for episode in range(n_episodes):
        # Collect episode
        states, actions, log_probs, rewards = collect_episode(env, policy)
        
        total_reward = sum(rewards)
        episode_rewards.append(total_reward)
        
        # Compute discounted returns
        returns = compute_returns(rewards, gamma)
        
        # Normalize returns (reduces variance, speeds training)
        returns = (returns - returns.mean()) / (returns.std() + 1e-8)
        
        states_tensor = torch.FloatTensor(np.array(states))
        log_probs_tensor = torch.stack(log_probs)
        
        if use_baseline:
            # Value network prediction
            values = value_net(states_tensor)
            
            # Advantage: how much better was this action vs. average?
            with torch.no_grad():
                advantages = returns - values
            
            # Update value network: minimize MSE to actual returns
            value_loss = F.mse_loss(values, returns)
            value_optimizer.zero_grad()
            value_loss.backward()
            value_optimizer.step()
        else:
            advantages = returns  # no baseline: use raw returns
        
        # Policy gradient update
        # Increase probability of actions with positive advantage
        # Decrease probability of actions with negative advantage
        policy_loss = -(log_probs_tensor * advantages.detach()).mean()
        
        policy_optimizer.zero_grad()
        policy_loss.backward()
        # Gradient clipping prevents catastrophically large updates
        torch.nn.utils.clip_grad_norm_(policy.parameters(), 0.5)
        policy_optimizer.step()
        
        # Track moving average
        ma = np.mean(episode_rewards[-50:]) if len(episode_rewards) >= 50 else np.mean(episode_rewards)
        moving_avg.append(ma)
        
        if episode % 100 == 0:
            print(f"Episode {episode:4d}: reward={total_reward:.0f}, MA(50)={ma:.1f}")
        
        if ma >= 490:
            print(f"\nSolved at episode {episode}! MA(50) = {ma:.1f}")
            break
    
    env.close()
    return episode_rewards, moving_avg, policy


# Train with and without baseline
print("=" * 50)
print("Training WITHOUT baseline:")
print("=" * 50)
rewards_no_baseline, ma_no_baseline, _ = train_reinforce(
    use_baseline=False, n_episodes=1500
)

print("\n" + "=" * 50)
print("Training WITH baseline:")
print("=" * 50)
rewards_baseline, ma_baseline, policy = train_reinforce(
    use_baseline=True, n_episodes=1500
)
```

---

## Part 3: Visualize Learning

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Episode rewards
axes[0].plot(rewards_no_baseline, alpha=0.3, color='blue', label='No baseline (raw)')
axes[0].plot(ma_no_baseline, color='blue', linewidth=2, label='No baseline (MA50)')
axes[0].plot(rewards_baseline, alpha=0.3, color='red', label='With baseline (raw)')
axes[0].plot(ma_baseline, color='red', linewidth=2, label='With baseline (MA50)')
axes[0].axhline(y=490, color='green', linestyle='--', label='Solved threshold')
axes[0].set_xlabel('Episode')
axes[0].set_ylabel('Total reward')
axes[0].set_title('REINFORCE: Learning curves')
axes[0].legend()
axes[0].set_ylim(-10, 520)

# Variance comparison: episode-to-episode variability
window = 50
var_no_baseline = [np.std(rewards_no_baseline[max(0,i-window):i+1])
                   for i in range(len(rewards_no_baseline))]
var_baseline = [np.std(rewards_baseline[max(0,i-window):i+1])
                for i in range(len(rewards_baseline))]

axes[1].plot(var_no_baseline, color='blue', label='No baseline')
axes[1].plot(var_baseline, color='red', label='With baseline')
axes[1].set_xlabel('Episode')
axes[1].set_ylabel('Std of reward (50 episodes)')
axes[1].set_title('Reward variance\n(baseline reduces variance)')
axes[1].legend()

plt.suptitle('REINFORCE on CartPole-v1: Effect of Baseline')
plt.tight_layout()
plt.show()
```

---

## Part 4: Understand What the Policy Learned

```python
# Analyze the learned policy: how does it respond to different states?
env = gym.make('CartPole-v1')

# Vary pole angle and velocity, see action probabilities
policy.eval()

angles = np.linspace(-0.3, 0.3, 50)  # pole angle
ang_velocities = np.linspace(-1, 1, 50)  # angular velocity

action_probs = np.zeros((50, 50, 2))

for i, angle in enumerate(angles):
    for j, ang_vel in enumerate(ang_velocities):
        # Typical state: cart at center, not moving
        state = np.array([0, 0, angle, ang_vel])
        state_tensor = torch.FloatTensor(state).unsqueeze(0)
        with torch.no_grad():
            probs = policy(state_tensor).numpy()[0]
        action_probs[i, j] = probs

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Probability of "push right" (action=1)
im0 = axes[0].contourf(ang_velocities, angles, action_probs[:, :, 1],
                       levels=20, cmap='RdYlGn', vmin=0, vmax=1)
plt.colorbar(im0, ax=axes[0])
axes[0].set_xlabel('Angular velocity')
axes[0].set_ylabel('Pole angle')
axes[0].set_title('P(push right | angle, angular_velocity)')
axes[0].axvline(x=0, color='white', linestyle='--', alpha=0.5)
axes[0].axhline(y=0, color='white', linestyle='--', alpha=0.5)

# Policy entropy: high entropy = uncertain, low = confident
entropy = -np.sum(action_probs * np.log(action_probs + 1e-8), axis=2)
im1 = axes[1].contourf(ang_velocities, angles, entropy,
                       levels=20, cmap='viridis')
plt.colorbar(im1, ax=axes[1])
axes[1].set_xlabel('Angular velocity')
axes[1].set_ylabel('Pole angle')
axes[1].set_title('Policy entropy (uncertainty)')

plt.suptitle('Learned policy behavior')
plt.tight_layout()
plt.show()

# Key observation:
# Positive angle → push right (correct!)
# Positive angular velocity → push right (anticipate future angle)
# The policy learned physics intuition from rewards alone
```

---

## Part 5: The Gradient Estimator

```python
# Demonstrate the REINFORCE gradient estimator mathematically

# Policy gradient theorem:
# ∇J(θ) = E_τ[Σ_t ∇log π(a_t|s_t) · G_t]

# Why does this work? Monte Carlo estimate:
# 1. Sample τ ~ π_θ
# 2. Estimate gradient = Σ_t ∇log π · G_t

# KEY INSIGHT: log π appears because:
# ∇E[f(τ)] = ∇∫ f(τ)p(τ)dτ
#           = ∫ f(τ) ∇p(τ) dτ
#           = ∫ f(τ) p(τ) ∇log p(τ) dτ    (log derivative trick)
#           = E[f(τ) ∇log π(τ)]

# Let's verify: compute analytical gradient for a 1-step case
import torch

def policy_gradient_demo():
    """
    Single-step bandit: choose action a, get reward r(a)
    True gradient: ∇J = Σ_a ∇π(a) r(a)
    REINFORCE estimate: ∇J ≈ ∇log π(a) r(a)  (unbiased!)
    """
    logits = torch.tensor([1.0, 2.0], requires_grad=True)
    probs = F.softmax(logits, dim=0)
    rewards = torch.tensor([1.0, 3.0])  # action 1 gets reward 1, action 2 gets reward 3
    
    # Analytical gradient: ∇J = Σ_a π(a) r(a) ∇log π(a)
    #                        = ∇ Σ_a π(a) r(a)
    J_analytical = (probs * rewards).sum()
    J_analytical.backward()
    grad_analytical = logits.grad.clone()
    
    # REINFORCE: sample actions, compute gradient estimator
    logits.grad = None
    n_samples = 100000
    grad_estimates = torch.zeros(2)
    
    for _ in range(n_samples):
        dist = torch.distributions.Categorical(probs=probs.detach())
        a = dist.sample()
        r = rewards[a]
        
        # Gradient estimator: ∇log π(a) · r(a)
        log_prob = torch.log(probs[a])
        log_prob.backward(retain_graph=True)
        grad_estimates += r * logits.grad
        logits.grad = None
    
    grad_estimates /= n_samples
    
    print(f"Analytical gradient:   {grad_analytical.numpy()}")
    print(f"REINFORCE estimate:    {grad_estimates.numpy()}")
    print(f"(Should be equal — REINFORCE is unbiased)")

policy_gradient_demo()
```

---

## What You Should Notice

1. **REINFORCE is high variance** — each episode gives a different gradient estimate. The baseline dramatically reduces variance without changing the mean.
2. **The policy learned physics** — it pushes in the right direction based on pole angle AND angular velocity (anticipating future state).
3. **Credit assignment is hard** — in a 500-step episode, which actions caused the eventual success? REINFORCE bluntly assigns all future reward to each action.
4. **Low-entropy regions** in the policy plot show where the agent is confident (extreme angles → obviously must push in one direction).
5. **The log derivative trick** (∇E[f] = E[f·∇log p]) is the mathematical foundation of all policy gradient methods.

→ Next: [[LAB_09_GNN_NODE_CLASSIFICATION]] — learning on graph-structured data
