# Contribution Sources

Public records checked on 27 December 2026.

## nano-vllm

- [CUDA graph capture, PR #307](https://github.com/GeeeekExplorer/nano-vllm/pull/307): open. Engine initialization 20.1 s to 13.0 s; graph capture 14.3 s to 7.7 s; graph count 36 to 15. RTX 4060 Laptop 8 GB, WSL2, Qwen3-0.6B, means of five initialization runs. Decode throughput was similar; this is an initialization optimization, not a claimed decode speedup. Only single-GPU testing was reported.
- [Decode token budget, PR #302](https://github.com/GeeeekExplorer/nano-vllm/pull/302): open. Three CPU regression tests, also run under optimized Python; no GPU performance claim.
- [KV-cache block-size validation, PR #301](https://github.com/GeeeekExplorer/nano-vllm/pull/301): open. Four CPU regression tests, also run under optimized Python.

## tiny-vllm

- [Masked-infinity online softmax, PR #16](https://github.com/jmaczan/tiny-vllm/pull/16): merged on 15 November 2026. Five CUDA regression cases and a full-model inference run reported in the PR.
- [Decode RoPE, PR #17](https://github.com/jmaczan/tiny-vllm/pull/17): open. Four existing prompts compared against Hugging Face; matches changed from 0/4 to 4/4. The reported compute-sanitizer memcheck found no memory errors. HIP was not tested.

## Embedded and Supporting Projects

- [ElderCare README and team attribution](https://github.com/Simon-Xu3/cg2028-fall-detection-device): Xu Ruijie / Simon-Xu3 is credited for the EWMA assembly routine, sensor processing, and EWMA test cases.
- [FPGA project README](https://github.com/Simon-Xu3/EE2026-fpga-tic-tac-toe): explicitly describes an incomplete scaffold; the profile labels this project as in progress.
- [ScopedRun](https://github.com/Simon-Xu3/Starlove-Butterfly-techjam-agent-middleware) and [Loan Advisor](https://github.com/Simon-Xu3/Stratton-Oakmont-LoanAdvisor) were reviewed earlier in this chat.

The profile summarizes existing project records. GPU benchmarks and tests were not rerun while preparing this profile.
