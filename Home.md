[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# OdyssNet

What can a neural network learn if you give it more time while keeping its weights fixed in size? OdyssNet explores this question with a recurrent PyTorch core. This guide follows **4.5.1**.

[**Draw a digit in your browser →**](https://theomgdev.github.io/OdyssNet/#playground) · [Source](https://github.com/theomgdev/OdyssNet) · [API reference](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md) · [Research notes](https://github.com/theomgdev/OdyssNet/blob/main/research/README.md)

## Choose a path

* **First hour.** [Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start), then [Inside the digit demo](https://github.com/theomgdev/OdyssNet/wiki/Playground). Change the readout step and watch the winning digit change.
* **Building a model.** [How one step works](https://github.com/theomgdev/OdyssNet/wiki/Core) → [Inputs, outputs and state](https://github.com/theomgdev/OdyssNet/wiki/Inputs) → [Training with ChaosGrad](https://github.com/theomgdev/OdyssNet/wiki/Training) → [Checkpoints and growth](https://github.com/theomgdev/OdyssNet/wiki/Saving).
* **What survives a call?** [Temporal attention and plasticity](https://github.com/theomgdev/OdyssNet/wiki/Attention) → [One memory, eight bodies](https://github.com/theomgdev/OdyssNet/wiki/Hive) → [Knowledge tables and StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory).
* **Training on text.** [Language models and distillation](https://github.com/theomgdev/OdyssNet/wiki/Language) → [SFT, DPO and GRPO](https://github.com/theomgdev/OdyssNet/wiki/Alignment) → [Reading the GPU results](https://github.com/theomgdev/OdyssNet/wiki/Results).
* **Choosing a baseline.** [Vision and experiment guide](https://github.com/theomgdev/OdyssNet/wiki/Experiments) lists the task, the comparison and what to look for. [Troubleshooting and contributing](https://github.com/theomgdev/OdyssNet/wiki/Help) covers failed runs.

## Three terms that matter

**Neuron** means a position in the recurrent vector. **Step** means one update of that entire vector. **Zero hidden** means every position in a direct model has an input or output role. The network still has a changing internal state. Unroll five steps on paper and you will see five nonlinear transformations with tied weights.

---

[Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start) →
