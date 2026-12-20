[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Core-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# How one step works

For a state `h` of shape `(batch, N)` the default direct, pulse-driven core in evaluation mode computes the following at step `t`. Here `x` has already been placed at input positions and scaled. Multiplication by a vector is elementwise.

```text
mix    = h @ W + B
memory = tanh(h * memory_feedback) * memory_gate
pulse  = x if t == 0 else 0
h_next = RMSNorm(tanh(mix + memory + pulse))
```

* **Routing.** `W[i,j]` carries activity from position i to j. Its diagonal is zero. A separate feedback path controls how much each position keeps of itself.
* **Scale.** Tanh bounds the pre-normalization activity. RMSNorm rescales each row using its root mean square and a learned per-neuron gain. This keeps a long chain of updates usable. With dropout enabled the mask is applied before normalization during training.
* **Readout.** Input positions can become feature carriers. In direct mode the trainer selects `output_ids` and applies output scaling. In vocabulary mode a decoder projects output activity to logits.

## What does depth cost?

A dense core has `N(N−1)` usable cross-connections. `model.get_num_params()` excludes the locked diagonal and counts the other trainable tensors too. For T steps the dense multiply costs roughly `T × batch × N²`. Training retains intermediate values for gradients. Doubling the steps doubles the number of recurrent multiplies even when it adds no weights.

Try `pulse_mode=False` for a fixed control signal that must remain present. For a sequence, distinguish an input token from an internal step. Optional gates, attention and plasticity alter the equation. See [forward](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/core/network.py) and the [configuration reference](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md).

---

← [Inside the digit demo](https://github.com/theomgdev/OdyssNet/wiki/Playground)　·　[Inputs, outputs and state](https://github.com/theomgdev/OdyssNet/wiki/Inputs) →
