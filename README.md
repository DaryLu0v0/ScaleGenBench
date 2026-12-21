# ScaleGenBench

Official repository for the paper **"Training Small but Predicting Large: The Scale Generalization Challenge for Artificial Electromagnetic Materials"**.

> **Status:** The data and code will be released here upon acceptance of the paper. Watch or star this repository to be notified.

## Overview

**ScaleGenBench** is a benchmark for scale generalization in artificial electromagnetic materials: models are trained on small supercells and tested on larger ones.

- **Two metasurface systems:** an electric LC (ELC) resonator array (12–28 GHz) and a square ring absorber (1.4–2.7 THz).
- **Source scales:** 1×1, 2×2 and 3×3 supercells.
- **Target scales:** 4×4 and 5×5 supercells.
- **Two protocols:** zero-shot (no target-scale training data) and few-shot (50 or 100 target-scale training samples).

**CLONE** (Coupled Lorentz Oscillator NEtwork) is the physics-informed neural network introduced in the paper.

## Release plan

- [ ] Dataset: simulated spectra and supercell geometries, with the training, validation and test splits
- [ ] Code: model training and evaluation
- [ ] Instructions to reproduce the results in the paper

## Citation

Citation information will be added upon acceptance.
