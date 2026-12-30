---
layout: post
title: "Paper Review: SkiMo — Skip-Frame Model-Based RL for Generalizable Robotic Manipulation"
date: 2026-07-16
tags: [paper-review, RL, robotics, English]
description: A review of SkiMo's skill-based model-based RL — skill extraction (VAE), skill dynamics, skill prior, and downstream planning with CEM and TD-MPC.
---

## 1. High-level Summary & Architecture

> Since model-based RL accumulates small errors at each step, the total error becomes massive as time goes on. SkiMo mitigates this by abstracting sequences of actions into skills and "fast-forwarding" $$H$$ steps at a time in the latent space.

**The two-phase architecture:**

- **Phase 1 (offline, task-agnostic):** VAE, reconstruction (REC), skill prior (SP).
- **Phase 2 (online, downstream):** REC′ (latent consistency, reward, value) and RL (negative value + KL between the policy and the prior).

---

## 2. Method Breakdown (Core Loss Equations)

### 2.1 Phase 1 — Task-Agnostic Pre-training

**① Skill Extraction (VAE)**

$$
\mathcal{L}_{\text{VAE}} = \underbrace{\pi(s_i,z)-a_i}_{\text{behavioural cloning}} + \underbrace{\text{KL}\big(q(z \mid (s,a)_{0:H-1}) \,\Vert\, p(z)\big)}_{\text{KL regularizer}}
$$

The skill encoder takes the sequence of actions (the skill) as input and maps it to a tanh-transformed Gaussian distribution.

**② Skill Dynamics & State Reconstruction (Understanding Physics)**

$$
\mathcal{L}_{\text{REC}} = \underbrace{\lambda_O \Vert s_{iH} - O_\theta(E_\psi(s_{iH})) \Vert_2^2}_{\text{Observation reconstruction}} + \underbrace{\lambda_L \Vert D_\psi(\hat{h}_{iH}, z_{iH}) - E_{\psi^-}(s_{(i+1)H}) \Vert_2^2}_{\text{Latent state consistency}}
$$

The observation is the current state, and the output of the skill dynamics model is the future state. That is why the observation term uses $$s_i$$ and the latent state term uses $$s_{i+1}$$.

**③ Skill Prior**

$$
\mathcal{L}_{\text{SP}} = \mathbb{E} \left[ \lambda_{\text{SP}} \cdot \text{KL} \Big( \text{sg}(q_\theta(z \mid (s, a)_{0:H-1})) \;\Big\Vert\; p_\theta(z \mid s_0) \Big) \right]
$$

In this stage we are extracting the prior from the encoder: $$p_\theta$$ is the student learning from the encoder. We don't want the encoder to shift during this alignment, so a stop-gradient restricts the $$q_\theta$$ term.

The total loss is trained **jointly**: $$\mathcal{L} = \mathcal{L}_{\text{VAE}} + \mathcal{L}_{\text{REC}} + \mathcal{L}_{\text{SP}}$$. We want the latent space to keep all of its features aligned. If the losses were trained separately, a space optimized purely for action decoding ($$\mathcal{L}_{\text{VAE}}$$) might not be structured smoothly enough for the dynamics model to predict the physical future accurately ($$\mathcal{L}_{\text{REC}}$$).

---

### 2.2 Phase 2 — Downstream Task Learning

When the agent enters the real environment with task-specific (and sparse) rewards:

**Mental Planning (CEM + MPC)**

The execution side (model-based RL) has two parts: CEM and (TD-)MPC. CEM plans a sequence of skills that solves the task with the highest expected score, and TD-MPC executes only the first skill of that plan.

> Two hyperparameters control the step sizes of CEM planning and MPC execution:
>
> - **$$N$$ — planning size.** Too small: not enough long-horizon information. Too big: prediction errors accumulate.
> - **$$H$$ — skill size.** Too small: the model loses the benefit of being skill-based. Too big: execution errors accumulate.
>
> Both perform best at 10.

**④ Finetuning the Model**

$$
\mathcal{L}_{\text{REC}}' = \underbrace{\text{(Latent consistency)}}_{\text{from Phase 1}} + \underbrace{\lambda_R\Vert r_t - R_\varphi(\hat{h}_t, z_t)\Vert_2^2}_{\text{Reward prediction}} + \underbrace{\lambda_V\Vert r_t + \gamma Q_{\varphi^-} - Q_\varphi\Vert_2^2}_{\text{Value prediction}}
$$

The reward and value terms are only added here, not in Phase 1. The first stage is task-agnostic: even though we can interact with the environment, we cannot get the exact reward and value for a task.

**⑤ Task Policy Optimization (the SAC variant)**

$$
\mathcal{L}_{\text{RL}} = \mathbb{E} \left[ - Q_\varphi(\hat{h}_t, \pi_\varphi(\text{sg}(\hat{h}_t))) + \alpha \cdot \text{KL} \Big( \pi_\varphi(z_t \mid \text{sg}(\hat{h}_t)) \;\Big\Vert\; p_\theta(z_t \mid s_t) \Big) \right]
$$

The actor objective is modified from SAC's original entropy term to a KL term. The prior $$p_\theta$$ here makes sure the chosen actions fit the physical rules.

We apply $$\text{sg}$$ to the imagined state $$\hat{h}_t$$ to **protect the physical rules** learned in Phase 1 inside the model's "brain". Otherwise the policy gradient would shift those rules, and the KL term would diverge.
