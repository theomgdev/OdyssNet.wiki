[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Playground-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Inside the digit demo

[Open the playground](https://theomgdev.github.io/OdyssNet/#playground). Draw one digit in a single box. The first stroke replaces the sample. Lift the pointer to run the model, add more strokes if needed, then move the slider from 1 to 10. **Load sample** cycles through sketches without requiring a pointer.

## What am I seeing?

1. The drawing is cropped, fitted into 20 × 20 pixels with its aspect ratio preserved, centered on 28 × 28 and normalized by `(x − 0.1307) / 0.3081`. Only the weights are fetched. Drawing and inference stay in the tab.
2. The heatmap lays out the first 784 states in the original pixel order. Peach is positive, violet negative. After the first step these values mix information across the entire image. This is an activation map, not a pixel importance score.
3. The last ten positions, multiplied by output scales, give raw scores trained toward ±0.9. The largest wins. Bar length is relative to the current step. Use the numbers to compare steps. Early steps have no direct classification target.

## Reproduce the export

In a separate checkout of the `web` branch with the dependencies from [Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start) and torchvision, run the following. The training command replaces `assets/mnist.bin` in that checkout. Serve the project over HTTP.

```sh
python tools/train.py
python -m http.server 8000 --bind 127.0.0.1
```

[Training](https://github.com/theomgdev/OdyssNet/blob/web/tools/train.py) uses seed 42, 15 epochs, batches of 128, affine augmentation and ten steps. The [browser implementation](https://github.com/theomgdev/OdyssNet/blob/web/lab.js) reads little-endian float32 weights. The shipped model got **9,845 / 10,000** test digits right. Hand-drawn inputs have different stroke widths and centering. The 98.71% full benchmark and the 634-parameter spiral model are [separate experiments](https://github.com/theomgdev/OdyssNet/wiki/Experiments).

---

← [Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start)　·　[How one step works](https://github.com/theomgdev/OdyssNet/wiki/Core) →
