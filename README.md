# H-CGLM

**Hand-Computed Cellulose Gradient Linear Model**

A five-parameter model trained by hand, on paper, with a ballpoint pen. Give it a letter and it returns that letter's place in the alphabet. It trained on 5 letters and answers correctly on the 21 it never saw.

[Read the announcement](https://marwan-ali.github.io/h-cglm/)

![The original model sheet](paper/01-model-sheet.jpg)

## Install

You need paper and a pen. This repository contains no inference code, by design.

1. Copy the weights onto paper with a pen: `16 8 4 2 1`. That is all of [`weights.txt`](weights.txt), 10 bytes. If you prefer to print, use [`H-CGLM-weights.pdf`](H-CGLM-weights.pdf).
2. Pick a letter and find its five-digit code on the sheet.
3. Multiply each digit by its weight and add the results.

```
weights   16 8 4 2 1
k         0  1 0 1 1
answer    8 + 2 + 1 = 11
```

To train your own copy from random numbers, draw the tables by hand or print [`H-CGLM-training-sheet.pdf`](H-CGLM-training-sheet.pdf).

## Model card

| | |
|---|---|
| Developer | Marwan Habeeb Ali |
| Architecture | One linear layer, 5 inputs, 1 output, bias fixed at 0 |
| Training data | 5 letters: p, h, d, b, a |
| Training | 5 epochs, learning rate 0.5, delta rule (Widrow and Hoff, 1960) |
| Held-out accuracy | 21 of 21 |
| Context window | 1 letter |
| Hardware | One yellow ballpoint pen, two sheets of paper |
| Energy used | One cup of Nescafé and five cigarettes |

## Training log

| Epoch | Line 1 | Line 2 | Line 3 | Line 4 | Line 5 | Loss | Held-out correct |
|---|---|---|---|---|---|---|---|
| Start | 2 | 10 | 9 | 6 | 2 | – | 0 / 21 |
| 1 | 9 | 9 | 6.5 | 4 | 1.5 | 26 | 0 / 21 |
| 2 | 12.5 | 8.5 | 5.25 | 3 | 1.25 | 13 | 0 / 21 |
| 3 | 14.25 | 8.25 | 4.625 | 2.5 | 1.125 | 6.5 | 2 / 21 |
| 4 | 15.125 | 8.125 | 4.3125 | 2.25 | 1.0625 | 3.25 | 10 / 21 |
| 5 | 15.5625 | 8.0625 | 4.15625 | 2.125 | 1.03125 | 1.625 | 21 / 21 |

These are the exact values. Loss is the sum of absolute errors, measured as each letter is seen. Held-out results were recomputed by computer; k, m, f and n were also tested by hand. The released weights are the epoch 5 values rounded to whole numbers.

## Limitations

- The codes are letter positions written in binary. That structure is why five examples are enough. With random codes the model would only memorize.
- It answers 27 for `11011`, which is not a letter.

## Errata

In epoch 5 the sheet says 3.56 for line 3 (exact: 4.15625) and 1.06 for line 5 (exact: 1.03125). Without rounding, the handwritten weights score 17 of 21. With rounding they score 21 of 21. The sheet also lists y as 21; y is the 25th letter.

## Share your run

Photograph your sheet and open an issue.

## Acknowledgements

Claude, an AI model made by Anthropic, explained the method, checked the arithmetic and built the project page. The training was done by hand. This project is not affiliated with Anthropic.

## License

[MIT](LICENSE)
