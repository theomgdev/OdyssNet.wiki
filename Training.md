[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Training-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Training with ChaosGrad

## Choose the smallest loop that fits

Use `fit` for independent samples in memory. It shuffles every epoch. Use `train_batch` for a loader, per-step targets, gradient accumulation or continuous streams. This example updates the model once from two microbatches.

```python
import torch
from odyssnet import OdyssNet, OdyssNetTrainer, set_seed

set_seed(42)
device = 'cuda' if torch.cuda.is_available() else 'cpu'
model = OdyssNet(4, [0, 1], [3], device=device)
trainer = OdyssNetTrainer(model)
x = torch.randn(16, 2, device=device)
for batch in x.chunk(2):
    target = batch.mean(dim=1, keepdim=True)
    loss = trainer.train_batch(batch, target, thinking_steps=5,
                               gradient_accumulation_steps=2)
print(loss, model.W.diagonal().abs().max().item())
```

The second value should be zero. With `full_sequence=True` match the target to the returned sequence and use `mask` to weight positions. Use `output_transform` if the loss expects a different axis order. The trainer handles mixed precision, clipping and the separate update to touched knowledge rows.

## When should I set a learning rate?

Start with `lr=None`. ChaosGrad estimates step scale online with Adam-style per-element normalization. The traction limit anchors updates to initial weight RMS. The trainer reports spikes so the optimizer can reduce its estimate. A fixed `lr=1e-4` is useful for controlled comparisons. It uses AdamW-style updates with family-specific policies. A separately built optimizer can be supplied as `optimizer=...`.

Use `ChaosGrad.from_model(model)` when configuring it yourself. Weight decay applies to the recurrent matrix, projections and attention matrices. Applying it to plasticity logits would move their sigmoid values toward 0.5. Keep the seed, data order, precision, batch and step budget fixed for a comparison. [Trainer](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/training/trainer.py) · [Optimizer](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/training/chaos_optimizer.py)

---

← [Inputs, outputs and state](https://github.com/theomgdev/OdyssNet/wiki/Inputs)　·　[Temporal attention and plasticity](https://github.com/theomgdev/OdyssNet/wiki/Attention) →
