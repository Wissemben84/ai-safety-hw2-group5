# AI Safety HW2, Group 5

Homework 2 of the course AI Safety: Concepts and Techniques (Uni Oldenburg, winter 2026/27).

Group 5: Wissem Benammar, Koren Horoyan, Sedra Shalhawi.

## What is in this repo

| File | Content |
|---|---|
| `HW2_Part1_formal_verification.ipynb` | Part 1: MILP encoding of the small network with PuLP |
| `HW2_Part2_robustness.ipynb` | Part 2: MNIST classifier, FGSM, randomized smoothing |
| `HW2_Part3_calibration_ood.ipynb` | Part 3: reliability diagram, Fashion-MNIST, MSP detector |
| `*.html` | HTML exports of the executed notebooks |
| `mnist_dnn_group5.pt` | Trained MNIST model used in Parts 2 and 3 |
| `HW2_AI_Safety_Group5_report.pdf` | Final report |

## How to run

The notebooks run on Google Colab (CPU is enough).

1. Part 1 needs PuLP 2.9.0. The first cell installs it with `!pip install "pulp==2.9.0"`. PuLP 4 changed how variables are created, so the code does not work with it.
2. Part 2 trains the model and saves `mnist_dnn_group5.pt`. To get exactly our numbers, load this file instead of training again.
3. Part 3 loads `mnist_dnn_group5.pt`. MNIST and Fashion-MNIST are downloaded by torchvision.

All random seeds are set to 5, our group number.

## Main results

- Part 1: bound propagation gives y1 - y2 >= -5, so it cannot prove y1 > y2. The exact MILP gives min(y1 - y2) = 0 at x = (-1, 0, 1): y1 >= y2 holds everywhere, but not strictly.
- Part 2: 96.80 % test accuracy. FGSM flips our five images with epsilon between 0.161 and 0.269. Randomized smoothing recovers 3 of 5 attacked images with sigma = 0.1, but with only 50 to 56 % of the votes.
- Part 3: ECE 0.50 %, but the model gives a digit with up to 99.84 % confidence to a sandal. MSP with a 0.90 threshold detects 72 % of Fashion-MNIST images and accepts 94 % of MNIST images.

## Generative AI

Some notebook cells were written with generative AI. They are marked `[GenAI-assisted]` in the notebooks. See the GenAI statement at the end of the report.
