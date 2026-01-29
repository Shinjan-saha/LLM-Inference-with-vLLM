# LLM Serving Inference with vLLM

This repository demonstrates **high-performance LLM inference serving using vLLM**, focusing on efficient GPU utilization, low-latency generation, and scalable deployment.

## Overview
- Uses **vLLM** for optimized LLM serving
- Supports **continuous batching** and **paged KV cache**
- Designed for modern accelerators (e.g., AMD MI300X / NVIDIA GPUs)
- Suitable for benchmarking latency and throughput

## Contents
- `mi300x-vllm-serving.ipynb` – Jupyter notebook for setting up and running vLLM inference serving, along with basic benchmarking and configuration examples

## Key Features
- Fast token generation with reduced memory overhead
- Configurable parameters for concurrency, batch size, and KV cache
- Ideal for experimenting with production-style LLM serving

## Usage
1. Install vLLM and required dependencies
2. Open the notebook
3. Configure model path and serving parameters
4. Run inference or benchmark workloads

## Notes
- Ensure compatible GPU drivers and ROCm/CUDA are installed
- Adjust `max_model_len`, `tensor_parallel_size`, and memory settings based on your hardware