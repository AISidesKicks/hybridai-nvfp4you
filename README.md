# nvfp4you [nvfp4you.hybridai.click](https://nvfp4you.hybridai.click)

nvfp4you is a test drive with **full-blown config** of [Nvidia Nemotron 3 Super](https://developer.nvidia.com/blog/introducing-nemotron-3-super-an-open-hybrid-mamba-transformer-moe-for-agentic-reasoning/), an NVFP4-optimized Large Language Model (LLM) on NeoCloud-based Nvidia Blackwell hardware.

## **Nvidia Nemotron 3 Super** is 120B Hybrid Mamba-Transformer with latent MoE and Multi-token prediction (MTP) + native [NVFP4](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/) pretraining
 - It can have up to 1M context window - but most deployments have set maximum to 256K or even less.
 - **WARNING:** Be also aware than some FREE access providers for this model can use your data for future improvements!

[NVFP4](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/) - the NVIDIA 4-bit floating-point format. Optimized for Blackwell, this significantly cuts memory requirements and speeds up inference.

So for effective NVFP4 execution we need HW with built-in support and optimized SW. Quantization page [HF nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4) shows 16* 5GB chunks, so model weights themselves will be ~80GB on disk and VRAM!

We will need ideally ~190GB of VRAM on Blackwell platform - ***so for sm_101 we will need to run this model on 2 units***.

[Guide - LLM Nemotron 3 SUPER](guides/llm-nemotron3super/README.md)

### 🖥 Hardware Targets (Blackwell Architecture)

#### GPU Types with CUDA Compute Compatibility

| GPU Type | Code Name | VRAM | Units for ~190GB | Compute Capability (sm) | NVFP4 Support | Notes |
|----------|-----------|------|------------------|------------------------|----------------|-------|
| DGX Spark | Blackwell | 128GB LPDDR6 (unified) | 2 (200GB) | sm_101 | ✅ | Desktop DevKit, 1-4TB NVMe (2 units stacked with CABLEs) |
| RTX PRO 6000 Blackwell | Blackwell | 96GB GDDR7 | 2 (192GB) | sm_101 | ✅ | Professional workstation PCIe card |
| B200 | Blackwell | 192GB | 1 | sm_100 | ✅ | Data center |
| B300 | Blackwell | 192GB | 1 | sm_100 | ✅ | Data center |
| GB200 | Blackwell | 192GB | 1 | sm_100 | ✅ | Grace CPU + Blackwell GPU |
| GB300 | Blackwell | 192GB | 1 | sm_100 | ✅ | Grace CPU + Blackwell GPU |

### Interface engines support

All 3 major are maintained in blog, we will start with vLLM.

* **[Guide - vLLM](guides/engine-vllm/README.md)**: High-throughput continuous batching and streaming for Super.
* **[Guide - SGLang](guides/engine-sglang/README.md)**: Fast, lightweight inference optimized for multi-agent tool-calling workloads.
* **[Guide - NVIDIA TensorRT LLM](guides/engine-trtlmm/README.md)**: Fully optimized TensorRT LLM engines with latent MoE kernels for production-grade, low-latency deployment.

### NeoCloud guides

For now I will provide guides for NeoClouds with fully **Prepaid Services**

[Guide - SimplePod](guides/neocloud-simplepod/README.md) docker based example on 2x RTX PRO 6000
[Guide - Verda](guides/neocloud-verda.md/README) docker based examples on 2x RTX PRO 6000 or single B200 (spot prices)

## 🚀 Test Drive Quickstart

### 1. Prerequisites
* **Python:** 3.12
* **Environment:** Conda (recommended)
* **NeoClouds:** For now one with prepaid services for now
  - [SimplePod.ai](https://simplepod.ai)
  - [Verda.com](https://verda.com) 
  - [modal.com](https://modal.com) // Planned 
  - [nebius.com](https://nebius.com) // Planned 

### 2. Setup Local Environment
Clone the repository and set up your Conda environment:

```bash
# Clone the repo
git clone https://github.com/AISidesKicks/hybridai-nvfp4.git
cd hybridai-nvfp4you

# Create and activate the conda environment
conda create -n hybridai-nvfp4you python=3.12 -y

# Source env setup - this will also activate the conda environment
source ./nvfp4you_env_up.sh
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

The NVIDIA Nemotron 3 Super model is licensed under the [NVIDIA Nemotron Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-nemotron-open-model-license/). See the [NVIDIA-Nemotron-3-Super-120B-A12B (model card)](https://build.nvidia.com/nvidia/nemotron-3-super-120b-a12b/modelcard) for details.
