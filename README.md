<div align="center">
  <img src="assets/header.svg" width="1200" alt="Simon Xu — NUS Computer Engineering. AI Infrastructure, Parallel Computing, Software Engineering and HW/SW Co-design. Seeking internships in Singapore.">
</div>

<p align="center">
  <a href="https://github.com/Simon-Xu3"><img src="assets/github.svg" height="34" alt="GitHub"></a>
</p>

## About Me

I'm a **Computer Engineering undergraduate at the National University of Singapore**, interested in **AI infrastructure, parallel computing, software engineering, and hardware/software co-design**.

My open-source work focuses on **LLM inference engines**: debugging CUDA attention kernels, checking prefill/decode consistency, and improving runtime scheduling and initialization. I also work with **ARM assembly and embedded C**, connecting low-level software with real hardware.

I'm **seeking internship opportunities in Singapore** across these areas.

---

## Featured Open Source Work

### nano-vllm · Inference Runtime & GPU Resource Management

<a href="https://github.com/GeeeekExplorer/nano-vllm/pulls?q=is%3Apr+author%3ASimon-Xu3"><img src="assets/nano-vllm.svg" width="1200" alt="nano-vllm: CUDA graph capture, decode scheduling and KV-cache validation; reported engine initialization decreased from 20.1 to 13.0 seconds in PR 307."></a>

Contributions to [GeeeekExplorer/nano-vllm](https://github.com/GeeeekExplorer/nano-vllm), a lightweight LLM inference engine.

- **CUDA graph initialization — [PR #307](https://github.com/GeeeekExplorer/nano-vllm/pull/307), open:** Proposed limiting graph capture to batch buckets supported by the KV cache. My reported single-GPU measurements reduced captured graphs from **36 to 15** and engine initialization from **20.1 s to 13.0 s**, with decode throughput remaining similar.
- **Decode scheduling — [PR #302](https://github.com/GeeeekExplorer/nano-vllm/pull/302), open:** Enforced both token and sequence budgets during decode. Added regression coverage for deferred requests, preemption, and KV-block release.
- **KV-cache configuration — [PR #301](https://github.com/GeeeekExplorer/nano-vllm/pull/301), open:** Rejected invalid block sizes with explicit errors that remain active under Python's optimized mode, with regression tests.

<sub>PR #307 measurements: RTX 4060 Laptop GPU, 8 GB, WSL2, Qwen3-0.6B; initialization figures are means of five runs. Detailed setup and limitations are in the PR.</sub>

<p>
  <a href="https://github.com/Simon-Xu3/nano-vllm"><img src="assets/view-fork.svg" height="32" alt="My nano-vllm fork"></a>&nbsp;
  <a href="https://github.com/GeeeekExplorer/nano-vllm/pulls?q=is%3Apr+author%3ASimon-Xu3"><img src="assets/pull-requests.svg" height="32" alt="My upstream nano-vllm pull requests"></a>
</p>

### tiny-vllm · CUDA Kernel Correctness

<a href="https://github.com/jmaczan/tiny-vllm/pulls?q=is%3Apr+author%3ASimon-Xu3"><img src="assets/tiny-vllm.svg" width="1200" alt="tiny-vllm: merged online-softmax correctness fix, five CUDA test cases, and four of four Hugging Face token matches reported in the open RoPE follow-up."></a>

Contributions to [jmaczan/tiny-vllm](https://github.com/jmaczan/tiny-vllm), a C++/CUDA LLM inference engine.

- **Online softmax — [PR #16](https://github.com/jmaczan/tiny-vllm/pull/16), merged:** Fixed NaNs caused by merging fully masked attention subtrees in both prefill and decode. Added a CUDA/CTest regression suite covering causal masks, masked subtrees, and fully masked rows. All **five test cases passed** in my reported GPU validation.
- **RoPE consistency — [PR #17](https://github.com/jmaczan/tiny-vllm/pull/17), open:** Reused the Llama 3 prefill RoPE kernel during decode, aligning rotation pairing and frequency scaling. Added a Hugging Face token comparison tool; reported matches improved from **0/4 to 4/4 test prompts**, with **zero compute-sanitizer memory errors** on the full run.

<sub>GPU validation reported in these PRs used an RTX 4060 Laptop GPU with CUDA 13.5.</sub>

<p>
  <a href="https://github.com/Simon-Xu3/tiny-vllm"><img src="assets/view-fork.svg" height="32" alt="My tiny-vllm fork"></a>&nbsp;
  <a href="https://github.com/jmaczan/tiny-vllm/pulls?q=is%3Apr+author%3ASimon-Xu3"><img src="assets/pull-requests.svg" height="32" alt="My upstream tiny-vllm pull requests"></a>
</p>

<sub>Pull request statuses checked on 27 December 2026. The inference engines are upstream projects; the linked PRs describe my contributions.</sub>

---

## Hardware / Software Co-design

### ElderCare Fall Detection Band · NUS CG2028

A team project on an **STM32 Cortex-M4F**, processing accelerometer and gyroscope samples at **50 Hz**.

**My work:** ARM Thumb-2 EWMA filtering, sensor processing, and filter test cases. The assembly routine integrates with C through the **AAPCS calling convention**, and its output is checked against a C reference implementation across all six sensor axes.

**C · ARM Assembly · STM32 · Sensor Processing**

[View Project](https://github.com/Simon-Xu3/cg2028-fall-detection-device)

---

## Technical Toolkit

### Languages

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&amp;logo=python&amp;logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&amp;logo=cplusplus&amp;logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat&amp;logo=c&amp;logoColor=black" alt="C">
<img src="https://img.shields.io/badge/ARM%20Assembly-28455C?style=flat" alt="ARM Assembly">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
</p>

### GPU & Inference

<p>
<img src="https://img.shields.io/badge/CUDA-19432A?style=flat&amp;logo=nvidia&amp;logoColor=white" alt="CUDA">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/CMake-064F8C?style=flat&amp;logo=cmake&amp;logoColor=white" alt="CMake">
<img src="https://img.shields.io/badge/CTest-28455C?style=flat" alt="CTest">
</p>

### Systems & Hardware

<p>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&amp;logo=linux&amp;logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/STM32-03234B?style=flat&amp;logo=stmicroelectronics&amp;logoColor=white" alt="STM32">
<img src="https://img.shields.io/badge/Verilog-654EA3?style=flat" alt="Verilog">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&amp;logo=docker&amp;logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Git-F05032?style=flat&amp;logo=git&amp;logoColor=white" alt="Git">
</p>

### Application Engineering

<p>
<img src="https://img.shields.io/badge/React-20232A?style=flat&amp;logo=react&amp;logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/AWS%20EC2-232F3E?style=flat" alt="AWS EC2">
</p>

---

## More Projects

| Project | Focus |
| --- | --- |
| [ScopedRun — Agent Middleware](https://github.com/Simon-Xu3/Starlove-Butterfly-techjam-agent-middleware) | Team prototype for explicit per-run resource delegation and read-only container mounts. |
| [Stratton Oakmont Loan Advisor](https://github.com/Simon-Xu3/Stratton-Oakmont-LoanAdvisor) | Full-stack document review, policy retrieval, AI explanations, and AWS EC2 deployment. |
| [FPGA Tic-Tac-Toe](https://github.com/Simon-Xu3/EE2026-fpga-tic-tac-toe) | In-progress Basys 3 / Verilog course project: top-level interfaces and module integration planning. |
