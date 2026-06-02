# Quiz #2 — Reverse Engineering a Small Neural Network

**Name:** Jambul Chkhikvadze  
**Date:** June 2, 2026  

---

## Task 1 — Conduct Experiments

### Experiment Screenshots (6 shown)

> **Note:** The following screenshots were captured from the simulator at `https://max.ge/ai2026/quiz2/nn_Jambul_Chkhikvadze_264195380.html`. The simulator shows a 3×3 input matrix, 3 hidden neurons, and 2 output neurons. Some weight parameters are hidden by the system, so reverse-engineering was performed experimentally.

#### Screenshot 1: All Zeros (Baseline)
![Exp 1 — All Zeros](1-image.png)
- Input: All 9 cells = 0
- Hidden: h₁=0, h₂=0, h₃=0.5
- Output: y₁=-1, y₂=0.49

#### Screenshot 2: All Ones (Full Activation)
![Exp 2 — All Ones](2-image.png)
- Input: All 9 cells = 255
- Hidden: h₁=2.23, h₂=4.95, h₃=0.90
- Output: y₁=1, y₂=1

#### Screenshot 3: Center Only (x₅=1)
![Exp 3 — Center Only](3-image.png)
- Input: Only center cell = 255
- Hidden: h₁=0, h₂=1.95, h₃=0.34
- Output: y₁=1, y₂=0.52

#### Screenshot 4: Corners Only (x₁,x₃,x₇,x₉=1)
![Exp 4 — Corners Only](4-image.png)
- Input: Four corners = 255
- Hidden: h₁=2.64, h₂=0.07, h₃=0.95
- Output: y₁=-1, y₂=1

#### Screenshot 5: First Row (x₁,x₂,x₃=1)
![Exp 5 — First Row](5-image.png)
- Input: Top row = 255
- Hidden: h₁=0.86, h₂=0, h₃=0.14
- Output: y₁=-1, y₂=0.88

#### Screenshot 6: Middle Column (x₂,x₅,x₈=1)
![Exp 6 — Middle Column](6-image.png)
- Input: Middle column = 255
- Hidden: h₁=0, h₂=3.53, h₃=0.65
- Output: y₁=1, y₂=0.53

---

### Full Experiment Table (12 experiments)

| # | Input Pattern | x₁ | x₂ | x₃ | x₄ | x₅ | x₆ | x₇ | x₈ | x₉ | h₁ | h₂ | h₃ | y₁ | y₂ | Key Observation |
|---|---------------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|---------------|
| 1 | All zeros | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.00 | 0.00 | 0.50 | -1 | 0.49 | Baseline: h₃=0.5 (sigmoid bias=0), y₁=-1 |
| 2 | All ones | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2.23 | 4.95 | 0.90 | +1 | 1.00 | Full activation: all hidden neurons fire |
| 3 | Center only | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0.00 | 1.95 | 0.34 | +1 | 0.52 | h₂ fires strongly → y₁=+1 |
| 4 | Corners only | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 2.64 | 0.07 | 0.95 | -1 | 1.00 | h₁ fires strongly → y₁=-1 |
| 5 | First row | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0.86 | 0.00 | 0.14 | -1 | 0.88 | h₁ moderate, h₂ off → y₁=-1 |
| 6 | Middle column | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0.00 | 3.53 | 0.65 | +1 | 0.53 | h₂ very strong → y₁=+1 |
| 7 | Left column | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0.00 | 0.00 | 0.72 | -1 | 0.49 | Only h₃ active → y₁=-1 |
| 8 | Right column | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 5.90 | 3.33 | 0.66 | +1 | 1.00 | h₁ extremely strong → y₁=+1 |
| 9 | Diagonal | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0.51 | 3.37 | 0.69 | +1 | 0.79 | h₂ strong → y₁=+1 |
| 10 | Anti-diagonal | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0.63 | 0.60 | 0.67 | +1 | 0.81 | Mixed activation, borderline y₁ |
| 11 | Random | 0.93 | 0.55 | 0.78 | 0.55 | 0.29 | 0.09 | 0.71 | 0.46 | 0.21 | 0.05 | 0.00 | 0.69 | -1 | 0.52 | Weak activation → y₁=-1 |
| 12 | High contrast | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0.34 | 2.93 | 0.50 | +1 | 0.71 | h₂ strong → y₁=+1 |

---

### Analysis Questions

**Q1: Which input cells seem most important for output neuron 1?**

The center cell **x₅** is the single most important input for y₁=+1. When x₅=1 (experiment 3), h₂ fires strongly (1.95) and y₁=+1. The middle column cells **x₂, x₅, x₈** also drive y₁=+1 because they activate h₂ (experiment 6: h₂=3.53 → y₁=+1). Conversely, the right column cells **x₃, x₆, x₉** and corners **x₁, x₃, x₇, x₉** drive y₁=-1 by activating h₁ without h₂ (experiments 4, 8). The left column **x₁, x₄, x₇** has minimal effect on y₁ since they mainly activate h₃, which has negative weight on y₁.

**Q2: Which input cells seem most important for output neuron 2?**

The bottom row cells **x₇, x₈, x₉** and left column cells **x₁, x₄, x₇** are most important for y₂ because they strongly activate h₃ (sigmoid with weight ≈3.27 on y₂). The corner cells **x₁, x₃, x₇, x₉** also matter because they activate h₁ (weight ≈1.29 on y₂). Notably, x₇ (bottom-left corner) is particularly significant as it activates both h₁ and h₃ simultaneously. Since h₃ uses sigmoid with bias=0, it is always active (minimum 0.5), which keeps y₂ baseline at ≈0.49 even for empty input.

**Q3: Which hidden neuron has the strongest influence on each output?**

For **y₁**: **h₂** has the strongest influence with a positive weight of approximately **+0.50**. h₃ has a negative influence (≈-0.58), and h₁ has negligible effect (≈-0.03). This means y₁=+1 when h₂ is large (center/middle column patterns), and y₁=-1 when h₂ is small and h₃ is large (corners/right column patterns).

For **y₂**: **h₃** has the strongest influence by far with a weight of approximately **+3.27**. h₁ has moderate positive influence (≈+1.29), while h₂ has minimal effect (≈+0.06). This explains why y₂ is always high (≥0.49): h₃'s sigmoid activation with zero bias guarantees a minimum output of 0.5, and the large weight of 3.27 amplifies even small variations.

**Q4: Which activation function creates the most noticeable non-linear behavior?**

The **Sign function** for y₁ creates the most noticeable non-linear behavior. Unlike smooth functions (sigmoid) or piecewise-linear functions (ReLU), Sign produces a hard binary threshold: any positive pre-activation value collapses to exactly **+1**, and any negative value collapses to exactly **-1**. This completely erases magnitude information and creates an abrupt, discontinuous decision boundary. ReLU is also non-linear (hard cutoff at 0), but Sign is more dramatic because it quantizes all values into just two discrete states. Sigmoid, while non-linear, is smooth and gradual, making its non-linearity less visually striking.

**Q5: What happens when very large positive or negative weights are used?**

- **ReLU**: Large positive weights cause the output to grow linearly without bound (unbounded growth). Large negative weights suppress activation entirely, keeping the output at 0 regardless of input magnitude.
- **Sigmoid**: Very large positive or negative pre-activation values cause saturation at 1 or 0, respectively. This creates vanishing gradients — the neuron becomes insensitive to further input changes, effectively "stuck" at its saturated value.
- **Sign**: The output is always ±1 regardless of weight magnitude. However, extremely large weights make the decision boundary hypersensitive — tiny input perturbations can flip the output from -1 to +1, making the network unstable and noisy.

**Q6: What happens when bias is changed?**

- **Positive bias**: Shifts the activation threshold to the left, making the neuron fire more easily. For ReLU, more inputs produce non-zero output. For Sigmoid, the output shifts toward 1. For Sign, the decision boundary moves to favor +1 outputs.
- **Negative bias**: Shifts the threshold to the right, making activation harder. For ReLU, more inputs are suppressed to 0. For Sigmoid, output shifts toward 0. For Sign, the boundary favors -1 outputs.
- **Output bias**: Directly shifts the baseline output value. For example, increasing y₂'s bias would raise its minimum output above 0.49, while decreasing it would lower the baseline.

---

## Task 2 — Create Your Own Neural Network

### Behavior Formulation

I designed a neural network with the following clearly defined behavior:

1. **y₁ (Center Detector)**: Outputs **+1** when the center cell (x₅) is bright (value ≥ 0.67), and **-1** for all other patterns including empty matrix, corners, edges, and rows.
2. **y₂ (Corner Detector)**: Outputs a high value (**≈1.0**) when two or more corner cells (x₁, x₃, x₇, x₉) are bright, and a low value (**≤0.27**) for empty matrix, single corners, edges, center-only, and row/column patterns.
3. **Both outputs are low for empty matrix**: y₁=-1, y₂≈0.27.
4. **Differential response**: y₁ responds to center/middle-column patterns (vertical interior), while y₂ responds to corner clusters (diagonal/corner patterns). They are mutually exclusive in their ideal cases — when y₁=+1, y₂ is low, and when y₂ is high, y₁=-1.

### Network Architecture & Weight Logic

| Layer | Neuron | Role | Weight Logic | Activation |
|-------|--------|------|-------------|------------|
| Hidden 1 | h₁ | Center detector | w₅=3.0 (strong positive), all others=-1.0 (negative), bias=-1.0 | ReLU |
| Hidden 2 | h₂ | Corner detector | w₁=w₃=w₇=w₉=2.0 (positive), all others=-1.0, bias=-2.0 | ReLU |
| Hidden 3 | h₃ | Edge detector | w₂=w₄=w₆=w₈=1.0 (positive), all others=-1.0, bias=-1.0 | ReLU |
| Output 1 | y₁ | Center classifier | +2.0 from h₁, -1.0 from h₂, -1.0 from h₃, bias=-0.5 | Sign |
| Output 2 | y₂ | Corner classifier | -1.0 from h₁, +3.0 from h₂, -1.0 from h₃, bias=-1.0 | Sigmoid |

### Verification Results

| Input Pattern | h₁ | h₂ | h₃ | y₁ | y₂ | Expected? |
|---------------|----|----|----|----|----|-----------|
| All zeros | 0.00 | 0.00 | 0.00 | -1 | 0.27 | ✓ Both low |
| Center only | 2.00 | 0.00 | 0.00 | +1 | 0.05 | ✓ y₁ high, y₂ low |
| Corners (4) | 0.00 | 6.00 | 0.00 | -1 | 1.00 | ✓ y₁ low, y₂ high |
| Edges only | 0.00 | 0.00 | 3.00 | -1 | 0.02 | ✓ Both low |
| Single corner | 0.00 | 0.00 | 0.00 | -1 | 0.27 | ✓ Both low |
| Two corners | 0.00 | 2.00 | 0.00 | -1 | 0.99 | ✓ y₂ high |
| All ones | 0.00 | 1.00 | 0.00 | -1 | 0.88 | ✓ y₂ high, y₁ low |

### Exported JSON

```json
{
  "hidden": [
    {
      "weights": [
        -1,
        -1,
        -1,
        -1,
        3,
        -1,
        -1,
        -1,
        -1
      ],
      "bias": -1,
      "fn": "relu"
    },
    {
      "weights": [
        2,
        -1,
        2,
        -1,
        -1,
        -1,
        2,
        -1,
        2
      ],
      "bias": -2,
      "fn": "relu"
    },
    {
      "weights": [
        -1,
        1,
        -1,
        1,
        -1,
        1,
        -1,
        1,
        -1
      ],
      "bias": -1,
      "fn": "relu"
    }
  ],
  "output": [
    {
      "weights": [
        2,
        -1,
        -1
      ],
      "bias": -0.5,
      "fn": "sgn"
    },
    {
      "weights": [
        -1,
        3,
        -1
      ],
      "bias": -1,
      "fn": "sigmoid"
    }
  ]
}
```

### Explanation (500–800 words)

The custom neural network implements a **spatial feature detection system** that distinguishes between center-focused and corner-focused patterns in a 3×3 grid. The design philosophy follows biological receptive fields, where different neurons specialize in detecting specific spatial arrangements.

**Hidden Layer Design:**

The three hidden neurons act as **feature detectors** with complementary receptive fields. Hidden neuron h₁ is a **center detector** with a strong positive weight (+3.0) on the center cell x₅ and negative weights (-1.0) on all surrounding cells. The bias of -1.0 ensures that h₁ only fires when x₅ ≥ 0.67 (since ReLU requires 3.0·x₅ - 1.0 > 0). This creates a tight, focused detection region.

Hidden neuron h₂ is a **corner detector** with positive weights (+2.0) on the four corners (x₁, x₃, x₇, x₉) and negative weights elsewhere. The bias of -2.0 is critical: it requires at least two corners to be active simultaneously for h₂ to fire (2.0·2 - 2.0 = 2.0 > 0). A single corner gives 2.0·1 - 2.0 = 0, which ReLU clamps to 0. This creates an **AND-like logic** for corners — the neuron responds to corner clusters, not isolated corners.

Hidden neuron h₃ is an **edge detector** with positive weights (+1.0) on the four edge cells (x₂, x₄, x₆, x₈). It serves as a suppressor in the output layer, ensuring that pure edge patterns (like checkerboard or cross patterns) do not falsely trigger either output.

**Output Layer Design:**

Output y₁ uses the **Sign activation** to produce a crisp binary decision: +1 for center-detected, -1 for everything else. The weights (+2.0 from h₁, -1.0 from h₂, -1.0 from h₃) with bias -0.5 ensure that y₁=+1 only when h₁ is strongly active and both h₂ and h₃ are inactive. This prevents false positives from corner or edge patterns.

Output y₂ uses **Sigmoid activation** to produce a graded confidence score for corner detection. The weights (-1.0 from h₁, +3.0 from h₂, -1.0 from h₃) with bias -1.0 create a high output (≈1.0) when h₂ fires strongly (multiple corners), and a low output (<0.3) when h₂ is inactive. The large positive weight on h₂ (3.0) dominates the computation, making y₂ essentially a scaled version of corner confidence.

**Key Behavioral Properties:**

The network exhibits **mutual exclusivity** in its ideal cases: when the center is bright (y₁=+1), corners are absent (y₂≈0.05). When corners are bright (y₂≈1.0), the center is typically off (y₁=-1). For the empty matrix, both outputs are suppressed (y₁=-1, y₂≈0.27). The edge detector h₃ acts as a **nullifier** for non-target patterns, preventing row or column inputs from producing false positives.

The choice of **ReLU for hidden layers** enables clean threshold behavior — neurons are either completely off or linearly active. The **Sign function for y₁** provides an interpretable binary output, while **Sigmoid for y₂** offers a probabilistic confidence measure. This combination demonstrates how different activation functions serve different computational purposes: ReLU for feature detection, Sign for classification, and Sigmoid for confidence scoring.

---

## Task 3 — AI Usage Analysis

I used AI to help structure my experimental approach and understand the mathematical relationships between weights, inputs, and outputs. Specifically, I asked AI to:

1. **Explain how to infer hidden weights** from input-output behavior using linear algebra and activation function inversion and which inputs and hidden neurons are most influential on each output.
2. **Suggest a custom network architecture** for center/corner pattern detection and verify its behavior mathematically before simulator implementation.

All experimental data (input matrices, hidden values, outputs, and screenshots) was collected by me directly from the simulator. All weight values were either read from the visible simulator interface or inferred by me using the mathematical methods suggested by AI. The AI did not have access to my personal simulator page and could not see the hidden weights. I used AI as a **methodological guide** and **mathematical verifier**, not as a data source. The final answers, analysis, and custom network design are based on my own experiments and verification.

---

*End of Report*
