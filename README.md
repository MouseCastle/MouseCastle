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

[**MouseLens**](https://github.com/MouseCastle/mouselens) — See how C++ and CUDA code maps to CPU and GPU execution. [Analysis details](https://github.com/MouseCastle/mouselens/blob/main/docs/analysis-details.md)

[**MouseTrap**](https://github.com/MouseCastle/mousetrap) — Deterministic performance safety & evidence gate for C++, CUDA, and Python: fuse compiler/profiler evidence, block unsafe agent edits, and reject semantic drift or contract weakening. [How to read the evidence](https://github.com/MouseCastle/mousetrap/blob/main/docs/analysis-reference.md)

[**MousePeek**](https://github.com/MouseCastle/mousepeek) — Find the implementation you need in an unfamiliar codebase. [Benchmarks](https://github.com/MouseCastle/mousepeek/blob/main/docs/benchmarks-and-architecture.md)

[**MousePad**](https://github.com/MouseCastle/mousepad) — Build illustrated explanations and interactive learning materials. [Authoring tools](https://github.com/MouseCastle/mousepad/blob/main/docs/capabilities-and-architecture.md)

---

### Demo: MouseLens (VS Code / Cursor)

Watch how changing the loop order affects memory access and the SIMD width reported by the compiler.

<p align="center">
  <img src="./assets/mouselens-demo.gif" alt="MouseLens VS Code inline SIMD, CUDA bank-conflict Quick Fix, What-If toggles, and Python Kineto runtime overlay walkthrough" width="100%">
</p>

---

### Demo: MouseTrap (Agent Closed-Loop · MCP & CLI)

On a PyTorch `Decoder.forward` loop, MouseTrap protects the defensive copy (`L6 x.clone()` — `BLOCK_DEFENSIVE_COPY`) and rejects an unsafe edit at the equivalence gate (`SEMANTIC_DRIFT` / `CONTRACT_WEAKENED · exit 2`). It then verifies the branchless `torch.where` fix for `L9 PY_IMPLICIT_GPU_SYNC` with zero drift and intact input immutability (`exit 0`).

<p align="center">
  <img src="./assets/mousetrap-demo.gif" alt="MouseTrap coding agent closed-loop MCP session on PyTorch Decoder.forward: protects L6 BLOCK_DEFENSIVE_COPY, blocks unsafe edit with SEMANTIC_DRIFT exit 2, and verifies L9 PY_IMPLICIT_GPU_SYNC fix with exit 0" width="100%">
</p>

---

### Demo: MousePad (Standalone Offline Handbook)

Follow an explanation from a diagram to an interactive example you can explore offline.

<p align="center">
  <img src="./assets/mousepad-demo.gif" alt="MousePad offline handbook, interactive SVG coupling, Ctrl/Cmd+K search, and interactive Canvas simulator walkthrough" width="100%">
</p>
