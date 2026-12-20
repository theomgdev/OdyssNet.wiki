[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Experiments-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Vision and experiment guide

## Pick the MNIST question first

Install torchvision compatible with your PyTorch build. The examples download MNIST on first use. These are training runs. Use [Inside the digit demo](https://github.com/theomgdev/OdyssNet/wiki/Playground) for instant inference.

| Question | Input path | Reported accuracy |
|---|---|---:|
| [Can the pixels do the work?](https://github.com/theomgdev/OdyssNet/blob/main/examples/convergence_mnist.py) | 784 inputs, 10 outputs, 10 steps | 98.71% |
| [Can the model be smaller?](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_mnist_record.py) | 16 spiral 7×7 patches, 10 neurons, 4 attention heads | 89.89% |
| [What if we shrink the image?](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_mnist_tiny.py) | 7×7 image, 4,669 parameters | 96.05% |

The spiral model projects each 49-value patch into four input positions. Its 430 core and projection parameters plus 204 attention parameters total 634. All 784 pixels enter, spread across time. A single 7×7 downsampled image contains only 49 values. Keep preprocessing, seeds and evaluation splits with each score.

## From recognizing to generating

[Reverse MNIST](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_mnist_reverse_record.py) generates patches from a class. [Diffusion](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/experiment_diffusion.py) follows a trajectory from noise to image. Separate the number of denoising frames from the recurrent steps inside one frame. The memory sweep compares carrying state across frames with restarting on each frame.

```sh
python -u examples/advanced/experiment_diffusion.py --mode sweep --sweep memory --minutes 4
```

In the [three-minute comparison](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md), both arms had 573,376 parameters. Conditioning fidelity was 83.6% with trajectory memory and 10.4% with independent frames. This measures how often a classifier recognizes the requested class in generated samples.

## Other starting points

* **Timing.** [Latch](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_latch.py) holds a signal. [Stopwatch](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_stopwatch.py) tracks an interval. [Delayed addition](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_adder.py) tests whether a value survives until it is needed.
* **Transfer.** [Skill transfer](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_skill_transfer.py) moves weights across tasks. [Knowledge transfer](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_knowledge_transfer.py) tests what arrives through external rows.

---

← [SFT, DPO and GRPO](https://github.com/theomgdev/OdyssNet/wiki/Alignment)　·　[Reading the GPU results](https://github.com/theomgdev/OdyssNet/wiki/Results) →
