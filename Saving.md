[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Saving-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Checkpoints and growth

## Resume the same architecture

Run this after the CPU script in [Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start). It saves model, optimizer and trainer state, reconstructs the same configuration and checks a cold prediction. Use a fresh output path if you already have a checkpoint named `xor.pt`.

```python
from odyssnet import save_checkpoint, load_checkpoint, get_checkpoint_info

save_checkpoint(model, trainer.optimizer, len(losses), losses[-1],
                'xor.pt', trainer_state=trainer.state_dict())
print(get_checkpoint_info('xor.pt'))
restored = OdyssNet(3, [0, 1], [2])
again = OdyssNetTrainer(restored)
load_checkpoint(restored, again.optimizer, 'xor.pt', trainer=again)
torch.testing.assert_close(again.predict(x, thinking_steps=5), scores)
```

A checkpoint does not recreate the current attention cache or live recurrent stream. Track the data cursor, RNG state and preprocessing for exact continuation. Preserve external memory files separately. Passing `optimizer=None` saves weights without optimizer state. Use `strict=False` for missing or extra keys. It still rejects incompatible tensor sizes.

## Change the size

* **Grow during training.** `trainer.expand(amount=2)` grows the live core and migrates optimizer state. Read `trainer.optimizer` again after expansion. Attention entries are discarded because their projection inputs changed.
* **Start another model.** Construct the new core, then call `transplant_weights(larger, 'xor.pt')` from `odyssnet`. The overlapping upper-left block carries over. Preserve the meaning of existing neuron IDs. Compare against a fresh core at equal training budget.

[Checkpoint implementation](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/utils/odyssstore.py) · [Expansion](https://github.com/theomgdev/OdyssNet/blob/main/odyssnet/utils/neurogenesis.py)

---

← [Reading the GPU results](https://github.com/theomgdev/OdyssNet/wiki/Results)　·　[Troubleshooting and contributing](https://github.com/theomgdev/OdyssNet/wiki/Help) →
