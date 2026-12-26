<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/suite-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/suite-light.svg">
  <img alt="MouseCastle Tools: standalone engineering tools (MouseLens, MouseTrap, MousePeek, MousePad)" src="./assets/suite-light.svg" width="100%">
</picture>

<p align="center"><img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"> <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"> <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake"> <img src="https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white" alt="Linux"> <a href="https://www.linkedin.com/in/jiseong-yoon-44a865237"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a></p>

---

### Tools for code intelligence, performance engineering, and knowledge creation.

Helping engineers and AI agents navigate unfamiliar codebases, understand hardware execution, diagnose performance bottlenecks, and explain complex ideas.

Each repository is an independent tool—use whichever fits your current task.

| Project | What It Does | Representative Evidence & Details |
| :--- | :--- | :--- |
| [**MouseLens**](https://github.com/MouseCastle/mouselens) | Inspect how C/C++, CUDA, and Python code maps to compiler output, SIMD lanes, cache access, GPU warps, and profiler overlays (VS Code / Cursor + CLI). | `<100ms` prebuilt CMake `.o`/`cuobjdump` fast-path, `PRE`/`POST`/Runtime separation, scoped `fast-path-only` estimates on conditional `memcpy` & versioned SIMD, `Git HEAD` deltas ([details](https://github.com/MouseCastle/mouselens/blob/main/docs/analysis-details.md)) |
| [**MouseTrap**](https://github.com/MouseCastle/mousetrap) | Diagnose CPU and GPU performance bottlenecks from compiler remarks, ASM/PTX, Roofline analysis, and runtime profilers, then validate optimizations (CLI + MCP). | Fuses MSVC/Clang/GCC/PTX with `ncu`, `nsys`, Kineto, `cProfile`, Scalene & `py-spy`; `verify_equivalence()` gate and objective-agnostic `agentPlan` v2 ([reference](https://github.com/MouseCastle/mousetrap/blob/main/docs/analysis-reference.md)) |
| [**MousePeek**](https://github.com/MouseCastle/mousepeek) | Navigate unfamiliar codebases with Tree-sitter AST skeletons, targeted symbol retrieval, reference search, and post-edit symbol diffs (CLI + MCP). | `v0.3.0` baseline: `-91.7%` to `-98.3%` 3-file `skeleton` compression (`5-17ms` warm MCP), `-95.9%` OpenCV `core.hpp` macro `ERROR` nodes, `-36.4%` tokens & `-21.0%` wall time vs `rg` on `vite` ([benchmarks](https://github.com/MouseCastle/mousepeek/blob/main/docs/benchmarks-and-architecture.md)) |
| [**MousePad**](https://github.com/MouseCastle/mousepad) | Create connected explanations, illustrated learning materials, composable SVG diagrams, and offline interactive Canvas simulations for any subject. | Zero-dependency Markdown → offline HTML books, `file:///` `Ctrl/Cmd+K` Omnibox, semantic-preserving `llms.txt` handoff, SVG linter & HiDPI Canvas helpers ([capabilities](https://github.com/MouseCastle/mousepad/blob/main/docs/capabilities-and-architecture.md)) |

---

### Demo: MouseLens (VS Code / Cursor)

Inspecting prebuilt CMake artifacts across C++17, CUDA FP16, and Python — interchanging a column-strided loop to unit-stride AVX2 (`1× → 8×` SIMD width, `13% → 100%` estimated cache-line utilization, `Git HEAD` ghost markers), padding a 2D CUDA shared-memory tile (`[32][32] → [32][33]`) in one click, toggling What-If stride (`s=8`) and `64KB` dynamic-SMEM occupancy (`100% → 17%`), and surfacing PyTorch Kineto `.contiguous()` copies and `.item()` stream syncs:

<p align="center">
  <img src="./assets/mouselens-demo.gif" alt="MouseLens VS Code inline SIMD, CUDA bank-conflict Quick Fix, What-If toggles, and Python Kineto runtime overlay walkthrough" width="100%">
</p>

---

### Demo: MousePad (Standalone Offline Handbook)

An English offline GPU LLM Inference handbook rendered by `mousepad` (`--lang en --strict`) — showing Dark Mode-synced interactive SVG diagrams linked to local `#ref-*` excerpt drawers, `file:///` `Ctrl/Cmd+K` Omnibox search, `Predict:` active-retention checks feeding the book-wide `Recall Queue`, and a companion Transformer KV-Cache Canvas simulator (`demos/kv-inference-sim.html`):

<p align="center">
  <img src="./assets/mousepad-demo.gif" alt="MousePad offline handbook, interactive SVG coupling, Ctrl/Cmd+K search, and interactive Canvas simulator walkthrough" width="100%">
</p>
