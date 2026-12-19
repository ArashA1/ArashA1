# Machine Learning, Systems, and Software Engineering

Projects ordered from machine learning and optimization through quantitative Python systems, x86 operating systems, and C++ data structures. Each repository includes runnable source code, automated tests, and GitHub Actions checks.

## Machine Learning & Optimization

### [Small Model Foundry](https://github.com/ArashA1/small-model-foundry)
[![CI](https://github.com/ArashA1/small-model-foundry/actions/workflows/ci.yml/badge.svg)](https://github.com/ArashA1/small-model-foundry/actions/workflows/ci.yml)

PyTorch implementations covering model compression, generative modeling, LLM post-training, and vision-language contrastive learning:
- **Quantization & Adapters** — FP16 `HalfLinear`, group-wise packed 4-bit `Linear4Bit` with checkpoint quantization pre-hooks, frozen-base `LoRALinear`, and `QLoRALinear` with FP32 adapters.
- **Autoregressive Image Generation** — Convolutional `PatchAutoEncoder`, L2-normalized binary spherical quantization (`BSQ`) with straight-through estimator, and causal masked Transformer sampling.
- **LLM & VLM Tuning** — Chain-of-thought prompting, rejection-sampling trace generation, SFT/RFT with prompt masking, `CLIP` symmetric InfoNCE loss, and annotation-derived spatial/count QA pipelines.

[Browse source](https://github.com/ArashA1/small-model-foundry/tree/main/src/small_model_foundry) · [View generated image samples](https://github.com/ArashA1/small-model-foundry#recorded-image-generation-samples)

### [Vision at the Apex](https://github.com/ArashA1/vision-at-the-apex)
[![CI](https://github.com/ArashA1/vision-at-the-apex/actions/workflows/ci.yml/badge.svg)](https://github.com/ArashA1/vision-at-the-apex/actions/workflows/ci.yml)

Four PyTorch computer vision and autonomous-planning implementations paired with logged validation runs:
- **Waypoint Planning** — `MLPPlanner`, cross-attention `TransformerPlanner` (learned waypoint queries with lane-side and position embeddings), 5-stage `CNNPlanner`, masked Smooth-L1 loss, and lateral/longitudinal L1 evaluation.
- **Road Segmentation & Depth** — U-Net `Detector` with skip connections and bilinear alignment for joint semantic segmentation and monocular depth estimation, plus streaming mIoU/depth metrics.
- **Classification & Vectorized Tensor Ops** — Linear, shallow MLP, deep MLP, and residual MLP classifiers (up to 81.1% epoch-50 validation accuracy), plus vectorized tensor ops, k-NN, and time-series utilities.

[Browse source](https://github.com/ArashA1/vision-at-the-apex/tree/main/src/vision_at_the_apex) · [View validation plots](https://github.com/ArashA1/vision-at-the-apex#recorded-validation-results)

### [Convex Workbench](https://github.com/ArashA1/convex-workbench)
[![CI](https://github.com/ArashA1/convex-workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/ArashA1/convex-workbench/actions/workflows/ci.yml)

Typed NumPy library (`mypy --strict`, Ruff, `pytest`) implementing first-order convex and nonsmooth optimization algorithms: fixed-step and exact line-search gradient descent, projected gradient descent, Frank–Wolfe with duality-gap tracking, diminishing-step subgradient descent, and ISTA proximal gradient, paired with recorded convergence figures.

[Browse solvers](https://github.com/ArashA1/convex-workbench/tree/main/src/convex_workbench) · [View convergence plots](https://github.com/ArashA1/convex-workbench#recorded-convergence-figures)

## Quantitative Python & Test Automation

### [Market Replay Lab — Market Analyzer](https://github.com/ArashA1/market-replay-lab)
[![CI](https://github.com/ArashA1/market-replay-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/ArashA1/market-replay-lab/actions/workflows/ci.yml)

Full Python quantitative market analysis, historical equities scanning, and deterministic point-in-time event-replay codebase (82 Python modules, 4 CLIs, 2,270+ tests) using DuckDB, Parquet, `vectorbt`, and an independent .NET 10 QuantConnect LEAN cross-validator.

Includes typed domain/application/adapter layers, walk-forward holdout guards, append-only JSONL audit journals, a standard-library HTTPS empirical data adapter, and 3-job GitHub Actions CI (`ruff`, `mypy --strict`, full `pytest` + `uv build`, .NET 10 LEAN canonical match, and `vectorbt` screening regressions).

[Browse full source](https://github.com/ArashA1/market-replay-lab/tree/main/src/ai_trading_lab) · [Browse .NET LEAN validator](https://github.com/ArashA1/market-replay-lab/tree/main/validation/lean) · [See sample output](https://github.com/ArashA1/market-replay-lab/blob/main/examples/report.json)

## Systems & Data Structures

### [32-bit x86 Operating System & Linux RTC Driver](https://github.com/ArashA1/x86-operating-system)
[![Build and Verify](https://github.com/ArashA1/x86-operating-system/actions/workflows/build.yml/badge.svg)](https://github.com/ArashA1/x86-operating-system/actions/workflows/build.yml)

I worked on a bootable 32-bit x86 operating system in C and x86 assembly covering paging, GDT/IDT setup, 8259 PIC interrupts, PIT/RTC/keyboard drivers, process launch and halt, system calls, a read-only filesystem, and multi-terminal switching (booted and debugged with GRUB, QEMU, and GDB).

The repository also includes the separate **Linux RTC driver** implemented in AT&T-syntax 32-bit x86 assembly (`rtc-driver/`), an ELF header inspector (`elf_info.py`), Multiboot header tests, and Ubuntu CI builds for both the kernel and the RTC driver harness.

[Browse kernel source](https://github.com/ArashA1/x86-operating-system/tree/main/kernel) · [Browse Linux RTC driver](https://github.com/ArashA1/x86-operating-system/tree/main/rtc-driver)

### [Pointer Workbench](https://github.com/ArashA1/pointer-workbench)
[![CI](https://github.com/ArashA1/pointer-workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/ArashA1/pointer-workbench/actions/workflows/ci.yml)

C++17 templated doubly linked list (`LinkedList<T>`) with RAII copy/move semantics, bidirectional iterators, zero-allocation pointer relinking (`reverse`, `reverse_nth`, `waterfall`, `split`, `merge_with`), and stable recursive merge sort. Verified with GCC and Clang under `-Wall -Wextra -Werror -pedantic -fsanitize=address,undefined`.

[Browse header](https://github.com/ArashA1/pointer-workbench/blob/main/include/linked_list.hpp) · [Browse tests](https://github.com/ArashA1/pointer-workbench/blob/main/tests/test_linked_list.cpp)
