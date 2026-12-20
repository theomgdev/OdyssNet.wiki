[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Inputs-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Inputs, outputs and state

## Pick the interface before the shape

Let B be batch size, T sequence length, N neuron count, I the number of input positions and O the number of output positions.

| Input to trainer | Meaning | Configuration |
|---|---|---|
| float `(B,I)` | one image or vector | `pulse_mode=True` injects once, `False` repeats it |
| float `(B,T,I)` | stream of vectors | `pulse_mode=False`, choose steps divisible by T |
| int64 `(B,T)` | direct indices | no vocabulary, `-1` skips injection |
| int64 `(B,T)` | token IDs | `vocab_size=V`, embedded input and decoded logits |

An integer image tensor takes the index path. Convert measurements to float. A direct index row uses local indices when every value at that step fits the local range. With non-contiguous input IDs use local indices consistently.

```python
import torch
from odyssnet import OdyssNet, OdyssNetTrainer, set_seed

set_seed(42)
model = OdyssNet(8, [0, 1], [6, 7], pulse_mode=False)
trainer = OdyssNetTrainer(model)
x = torch.randn(4, 3, 2)
y = trainer.predict(x, thinking_steps=6, full_sequence=True)
assert y.shape == (4, 3, 2)
```

Each input gets two steps. The trainer returns one readout per input. Without `full_sequence` it returns the last one. Raw `model(x, steps=...)` returns `(outputs, final_state)`. In direct dense mode it expects features already placed in N positions and gives all N positions back. Use the trainer for automatic packing.

## State boundaries

`trainer.predict` resets before every call. For streaming, call the model directly with successive chunks or train with `keep_state=True` and a stable row order. The carried state is detached, so gradients stop at the chunk boundary. Call `model.reset_rows(mask)` when just some streams end. It clears those hidden states and attention histories. A full `reset_state(batch_size=B)` clears the shared Hebbian trace too. A change of batch size can trigger that full reset automatically.

---

← [How one step works](https://github.com/theomgdev/OdyssNet/wiki/Core)　·　[Training with ChaosGrad](https://github.com/theomgdev/OdyssNet/wiki/Training) →
