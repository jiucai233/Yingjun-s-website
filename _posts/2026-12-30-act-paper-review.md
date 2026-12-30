---
layout: post
title: "Paper Review: ACT — Action Chunking with Transformers"
date: 2026-12-30
tags: [paper-review, imitation-learning, robotics, English]
description: A review of the algorithmic side of ACT — action chunking, temporal ensembling, the CVAE style variable, and the transformer encoder-decoder, with notes from training ACT on an SO-101 arm.
---

This review concentrates on the algorithmic part of the ACT paper: [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (arXiv 2304.13705)](https://arxiv.org/abs/2304.13705).

---

## 1. Core Idea

### Action chunking

{% include figure.liquid path="assets/img/blog/act/act-1.png" class="img-fluid rounded" zoomable=true alt="Action chunking" %}

The concept comes from psychology: the model predicts several actions at once, as a chunk. The main advantage is that it reduces the compounding error in imitation learning.

> **Compounding error.** Imitation learning trains a model to imitate expert trajectories, but the environment will inevitably put the model in situations that never appeared in the expert distribution. An error occurs, and since every scene after it is unfamiliar to the model, the error keeps accumulating.
>
> If the error per action is $$\epsilon$$ and the horizon is $$T$$ steps, the total compounding error is $$\epsilon T^2$$. With action chunks of length $$k$$, it drops to $$\epsilon (T/k)^2$$.

> "Chunking can also help model non-Markovian behavior in human demonstrations."

Because the model predicts a whole list of actions, it can also capture non-Markovian behavior. This is easier to see with an example from my own ACT implementation.

When I recorded the dataset by teleoperation, I paused briefly at the very beginning of every episode. I then trained ACT on this dataset and ran it with `n_action_steps=3` (execute only the first 3 actions, then re-query). The robot never moved. Why? Every chunk it predicted at the start began with the pause. After I set `n_action_steps` back to 100 (the default), it moved again, because it had "imagined" the actions that come after the pause.

#### Optimal chunk size: 100

> "We observe that performance improves drastically from 1% at k = 1 to 44% at k = 100, then slightly tapers down with higher k."

That is why the default chunk size in LeRobot is also 100. Increasing it much further makes the model more open-loop, and it loses responsiveness.

#### Action chunking generalizes

<div style="max-width: 420px; margin: 0 auto;">
{% include figure.liquid path="assets/img/blog/act/act-2.png" class="img-fluid rounded" zoomable=true alt="Action chunking applied to other methods" %}
</div>

The authors also add action chunking to BC-ConvMLP and VINN. Both improve, which suggests action chunking is a general way to raise success rates in robot manipulation.

### Temporal ensembling

{% include figure.liquid path="assets/img/blog/act/act-3.png" class="img-fluid rounded" zoomable=true alt="Temporal ensembling" %}

Temporal ensembling mixes the action chunks predicted at different time steps, with weights. It helps a lot in generating smooth actions, and it also helps in the scenario above where the model does not move at the start. In my own simulation experiments on a task of grabbing Samsung earbuds, it raised the success rate from 5% to 30%. In the paper, the gain from this technique is smaller.

---

## 2. Overall Architecture

### Training

#### Step 1: Sample data

{% include figure.liquid path="assets/img/blog/act/act-4.png" class="img-fluid rounded" zoomable=true alt="Sampling data" %}

Each sample pairs the observation at time $$t$$ (4 RGB images from ALOHA's cameras + 14 joint positions) with the next $$k$$ actions recorded in the demonstration, a $$k \times 14$$ tensor (14 = total DoF of the two arms). This action sequence is the ground truth the network learns to predict.

#### Step 2: Infer z

{% include figure.liquid path="assets/img/blog/act/act-5.png" class="img-fluid rounded" zoomable=true alt="Inferring the style variable z" %}

$$z$$ is the output of the CVAE encoder. It helps model noisy human data and handle multimodality. Note that it does not take any image inputs.

The figure is mostly self-explanatory, but one thing worth pointing out is the action sequence. The actions have to be executed in order, and self-attention by itself ignores order, so a positional embedding is added to the embedded action sequence.

<div style="max-width: 360px; margin: 0 auto;">
{% include figure.liquid path="assets/img/blog/act/act-6.png" class="img-fluid rounded" zoomable=true alt="CVAE ablation" %}
</div>

Human demonstrations are noisy, and the authors use the CVAE to soften the effect of that noise. The ablation shows it clearly: without the CVAE, the success rate of a model trained on human data drops drastically.

The CVAE outputs a style variable $$z$$, which is fed to ACT as an input **during training**. I stress training here because at inference time $$z$$ is set to 0.

#### Step 3: Predict the action sequence

{% include figure.liquid path="assets/img/blog/act/act-7.png" class="img-fluid rounded" zoomable=true alt="Predicting the action sequence" %}

The image features also get a positional embedding that encodes the spatial position of each feature. The joint positions and $$z$$ are inputs too, and each gets a 1-D learnable positional embedding so the transformer can tell the two inputs apart.

The decoder's position embeddings (marked "fixed" in the figure) let the model distinguish the order of the actions to be predicted. "Fixed" means they do not change with the input. They are still an `nn.Embedding`, so they are learned.

```py
encoder_out = self.encoder(encoder_in_tokens, pos_embed=encoder_in_pos_embed)
decoder_in = torch.zeros(
    (self.config.chunk_size, batch_size, self.config.dim_model),
    dtype=encoder_in_pos_embed.dtype,
    device=encoder_in_pos_embed.device,
)
decoder_out = self.decoder(
    decoder_in,
    encoder_out,
    encoder_pos_embed=encoder_in_pos_embed,
    decoder_pos_embed=self.decoder_pos_embed.weight.unsqueeze(1),
)
```

From this we can see that the decoder's input is all zeros, and the encoder output comes in through cross-attention:

```py
def forward(
    self,
    x: Tensor,
    encoder_out: Tensor,
    decoder_pos_embed: Tensor | None = None,
    encoder_pos_embed: Tensor | None = None,
) -> Tensor:
    """
    Args:
        x: (Decoder Sequence, Batch, Channel) tensor of input tokens.
        encoder_out: (Encoder Sequence, B, C) output features from the last layer of the encoder we are
            cross-attending with.
        encoder_pos_embed: (ES, 1, C) positional embedding for keys (from the encoder).
        decoder_pos_embed: (DS, 1, C) positional embedding for the queries (from the decoder).
    Returns:
        (DS, B, C) tensor of decoder output features.
    """
    skip = x
    if self.pre_norm:
        x = self.norm1(x)
    q = k = self.maybe_add_pos_embed(x, decoder_pos_embed)
    x = self.self_attn(q, k, value=x)[0]  # select just the output, not the attention weights
    x = skip + self.dropout1(x)
    if self.pre_norm:
        skip = x
        x = self.norm2(x)
    else:
        x = self.norm1(x)
        skip = x
    x = self.multihead_attn(
        query=self.maybe_add_pos_embed(x, decoder_pos_embed),
        key=self.maybe_add_pos_embed(encoder_out, encoder_pos_embed),  # encoder_out!
        value=encoder_out,  # encoder_out!
    )[0]  # select just the output, not the attention weights
    x = skip + self.dropout2(x)  # residual connection
    if self.pre_norm:
        skip = x
        x = self.norm3(x)
    else:
        x = self.norm2(x)
        skip = x
    x = self.linear2(self.dropout(self.activation(self.linear1(x))))
    x = skip + self.dropout3(x)
    if not self.pre_norm:
        x = self.norm3(x)
    return x
```

### Testing

{% include figure.liquid path="assets/img/blog/act/act-8.png" class="img-fluid rounded" zoomable=true alt="ACT at test time" %}

As usual, the learned weights are frozen and $$z$$ is set to a zero vector. The predictions are the absolute positions of the motors.
