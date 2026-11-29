# AI Infrastructure Roadmap: Complete Resource Library

> Companion resource library for the 26-week AI Infrastructure roadmap.
>
> **Window:** October 2026 to April 2027  
> **Goal:** Become the SRE who can understand, benchmark, break, observe, and improve AI systems in production.
>
> The roadmap prioritizes:
> 1. LLM inference and serving
> 2. Reliability and observability
> 3. Distributed systems and systems programming
> 4. GPU performance
>
> The original roadmap explicitly recommends starting with inference serving + observability, then deepening distributed systems and GPU performance. It also assumes roughly 10 to 12 hours/week and emphasizes building before reading more. 

---

## How to use this file

Do **not** try to consume every resource.

Use this hierarchy:

- **Tier 1:** Must study
- **Tier 2:** Strong supplementary material
- **Tier 3:** Reference material, use when a specific problem appears
- **Tier 4:** Advanced/research material, read after the fundamentals

The goal is not to finish a resource list. The goal is to develop engineering judgment.

A good loop is:

```text
Learn
  ↓
Build
  ↓
Measure
  ↓
Break
  ↓
Debug
  ↓
Fix
  ↓
Document
  ↓
Publish
  ↓
Repeat
```

---

# 0. Core Resource Stack

If you want the shortest possible list, start here.

## Inference

- vLLM: https://docs.vllm.ai/
- vLLM GitHub: https://github.com/vllm-project/vllm
- SGLang: https://docs.sglang.ai/
- SGLang GitHub: https://github.com/sgl-project/sglang
- NVIDIA TensorRT-LLM: https://nvidia.github.io/TensorRT-LLM/
- NVIDIA Triton Inference Server: https://docs.nvidia.com/deeplearning/triton-inference-server/
- llama.cpp: https://github.com/ggml-org/llama.cpp
- Hugging Face TGI: https://huggingface.co/docs/text-generation-inference/
- Ray Serve: https://docs.ray.io/en/latest/serve/
- KServe: https://kserve.github.io/website/

## Observability

- Prometheus: https://prometheus.io/docs/
- Grafana: https://grafana.com/docs/
- OpenTelemetry: https://opentelemetry.io/docs/
- Grafana Tempo: https://grafana.com/docs/tempo/latest/
- Grafana Loki: https://grafana.com/docs/loki/latest/
- NVIDIA DCGM: https://docs.nvidia.com/datacenter/dcgm/latest/
- DCGM Exporter: https://github.com/NVIDIA/dcgm-exporter
- Langfuse: https://langfuse.com/docs

## Reliability

- Google SRE Book: https://sre.google/sre-book/table-of-contents/
- Google SRE Workbook: https://sre.google/workbook/table-of-contents/
- Sloth: https://github.com/slok/sloth
- Pyrra: https://github.com/pyrra-dev/pyrra
- Kubernetes: https://kubernetes.io/docs/home/
- Chaos Mesh: https://chaos-mesh.org/
- Toxiproxy: https://github.com/Shopify/toxiproxy
- k6: https://grafana.com/docs/k6/latest/

## Distributed systems

- MIT 6.5840: https://pdos.csail.mit.edu/6.824/
- Designing Data-Intensive Applications: https://dataintensive.net/
- Raft: https://raft.github.io/
- Jepsen: https://jepsen.io/
- Fly.io Distributed Systems Challenges: https://fly.io/dist-sys/

## GPU

- CUDA C++ Programming Guide: https://docs.nvidia.com/cuda/cuda-c-programming-guide/
- CUDA Best Practices: https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/
- Nsight Systems: https://developer.nvidia.com/nsight-systems
- Nsight Compute: https://developer.nvidia.com/nsight-compute
- Triton language: https://triton-lang.org/
- CUTLASS: https://github.com/NVIDIA/cutlass
- GPU MODE: https://github.com/gpu-mode
- PyTorch Profiler: https://pytorch.org/docs/stable/profiler.html

## Systems

- The Rust Book: https://doc.rust-lang.org/book/
- Rust for Rustaceans: https://nostarch.com/rust-rustaceans
- Tokio: https://tokio.rs/tokio/tutorial
- Axum: https://docs.rs/axum/
- Tonic: https://github.com/hyperium/tonic
- Brendan Gregg: https://www.brendangregg.com/
- Linux Performance: https://www.brendangregg.com/linuxperf.html
- eBPF Foundation resources: https://ebpf.foundation/ebpf-resources/

---

# 1. Phase 0: Setup and Baseline

## 1.1 LLM fundamentals

### Tier 1

### Andrej Karpathy: Intro to Large Language Models
https://www.youtube.com/watch?v=zjkBMFhNj_g

Use it for the high-level mental model.

### Andrej Karpathy: Let's build GPT from scratch
https://www.youtube.com/watch?v=kCc8FmEb1nY

Study the mechanics rather than treating it as a black box.

### Karpathy: Zero to Hero
https://karpathy.ai/zero-to-hero.html

A broader path through neural networks and transformers.

### Attention Is All You Need
https://arxiv.org/abs/1706.03762

Read architecture sections first. Do not spend excessive time on every mathematical detail during Phase 0.

### Hugging Face Course
https://huggingface.co/learn

Useful for transformers, tokenization, model architecture, datasets and practical model usage.

---

## 1.2 Local inference

### llama.cpp
https://github.com/ggml-org/llama.cpp

Study:

- model loading
- quantization
- CPU/GPU execution
- context size
- KV cache
- batching
- streaming

### Ollama
https://ollama.com/

Use primarily as a convenient local experimentation tool.

Do not mistake convenience for infrastructure knowledge.

### Hugging Face Transformers
https://huggingface.co/docs/transformers/

Useful for understanding the reference implementation layer underneath serving engines.

---

## 1.3 Containers

### Docker documentation
https://docs.docker.com/

Study:

- images
- layers
- containers
- namespaces
- cgroups
- networking
- volumes
- GPU containers

### NVIDIA Container Toolkit
https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/

Important for GPU workloads.

---

## 1.4 Kubernetes

### Kubernetes documentation
https://kubernetes.io/docs/

Focus initially on:

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- probes
- resource requests/limits
- scheduling
- Jobs
- StatefulSets
- volumes

### kind
https://kind.sigs.k8s.io/

### Minikube
https://minikube.sigs.k8s.io/docs/

Use kind first for the roadmap unless you specifically need Minikube functionality.

---

# 2. Phase 1: LLM Inference Fundamentals

---

# 2.1 Transformer inference

## Tier 1

### Transformer architecture

https://arxiv.org/abs/1706.03762

Understand:

- embeddings
- positional information
- self-attention
- Q/K/V
- attention output
- MLP
- residual connections
- normalization
- autoregressive generation

### Lilian Weng: Large Transformer Model Inference Optimization

https://lilianweng.github.io/posts/2023-01-10-inference-optimization/

Excellent overview of inference optimization.

Study:

- KV cache
- quantization
- batching
- parallelism
- speculative decoding
- memory constraints

### Kipply: Transformer Inference Arithmetic

https://kipp.ly/transformer-inference-arithmetic/

Use this as your capacity-math reference.

---

# 2.2 KV cache

Understand:

```text
Prompt
  ↓
Prefill
  ↓
K,V tensors stored
  ↓
Decode token 1
  ↓
Decode token 2
  ↓
Decode token 3
  ↓
...
```

Study:

- KV cache memory formula
- MHA vs MQA vs GQA
- context length
- batch size
- prefix caching
- paged KV cache
- KV cache fragmentation
- preemption

### Resources

vLLM documentation:
https://docs.vllm.ai/

PagedAttention paper:
https://arxiv.org/abs/2309.06180

vLLM GitHub:
https://github.com/vllm-project/vllm

Hugging Face KV cache documentation:
https://huggingface.co/docs/transformers/main/en/kv_cache

---

# 2.3 Prefill vs decode

Study:

- compute intensity
- memory bandwidth
- arithmetic intensity
- TTFT
- ITL
- output-token throughput
- prompt length
- generation length
- batching behavior

### Useful resource

NVIDIA NIM benchmarking metrics:
https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html

---

# 2.4 Batching

Learn the difference between:

- static batching
- dynamic batching
- continuous batching
- chunked prefill

### Orca

"Orca: A Distributed Serving System for Transformer-Based Generative Models"

https://www.usenix.org/conference/osdi22/presentation/yu

Paper:
https://www.usenix.org/system/files/osdi22-yu.pdf

### vLLM

https://docs.vllm.ai/

Study scheduler behavior and request lifecycle.

---

# 2.5 LLM serving engines

## vLLM

### Official

https://docs.vllm.ai/

https://github.com/vllm-project/vllm

Study source code eventually.

Priority areas:

```text
API server
Scheduler
KV cache manager
Model runner
GPU worker
Attention kernels
Sampling
Metrics
```

### vLLM documentation sections worth studying

- serving
- configuration
- distributed inference
- metrics
- benchmarking
- quantization
- prefix caching
- speculative decoding
- multimodal serving

---

## SGLang

https://docs.sglang.ai/

https://github.com/sgl-project/sglang

Study:

- RadixAttention
- prefix caching
- scheduling
- structured generation
- distributed serving
- production metrics

---

## TensorRT-LLM

https://nvidia.github.io/TensorRT-LLM/

https://github.com/NVIDIA/TensorRT-LLM

Study:

- TensorRT
- quantization
- fused kernels
- in-flight batching
- tensor parallelism
- pipeline parallelism
- speculative decoding

---

## Triton Inference Server

https://docs.nvidia.com/deeplearning/triton-inference-server/

Learn:

- model repository
- dynamic batching
- ensemble models
- metrics
- model lifecycle
- HTTP/gRPC
- Kubernetes deployment

---

## Hugging Face TGI

https://huggingface.co/docs/text-generation-inference/

https://github.com/huggingface/text-generation-inference

Useful for comparison against vLLM/SGLang.

---

## llama.cpp

https://github.com/ggml-org/llama.cpp

Best for understanding lightweight local inference.

---

## Ray Serve

https://docs.ray.io/en/latest/serve/

Useful for understanding distributed Python serving and model composition.

---

# 3. LLM Serving Research Papers

Read these in roughly this order.

## Foundational

1. Attention Is All You Need
   https://arxiv.org/abs/1706.03762

2. The Tail at Scale
   https://research.google/pubs/the-tail-at-scale/

3. Orca
   https://www.usenix.org/conference/osdi22/presentation/yu

4. Efficient Memory Management for Large Language Model Serving with PagedAttention
   https://arxiv.org/abs/2309.06180

5. FlashAttention
   https://arxiv.org/abs/2205.14135

6. FlashAttention-2
   https://arxiv.org/abs/2307.08691

---

## Serving optimization

7. Splitwise
   https://arxiv.org/abs/2211.05102

8. AlpaServe
   https://arxiv.org/abs/2302.11665

9. Sarathi-Serve
   https://arxiv.org/abs/2403.02310

10. DistServe
    https://arxiv.org/abs/2401.09670

11. DéjàVu
    https://arxiv.org/abs/2310.17153

12. FastServe
    https://arxiv.org/abs/2305.07798

13. Orca
    https://www.usenix.org/conference/osdi22/presentation/yu

---

## Advanced inference

14. Speculative decoding
    https://arxiv.org/abs/2211.17192

15. Medusa
    https://arxiv.org/abs/2401.10774

16. EAGLE
    https://arxiv.org/abs/2401.15077

17. AWQ
    https://arxiv.org/abs/2306.00978

18. SmoothQuant
    https://arxiv.org/abs/2211.10438

19. GPTQ
    https://arxiv.org/abs/2210.17323

20. SmoothQuant / quantization literature
    https://github.com/mit-han-lab/smoothquant

---

# 4. Benchmarking Inference

The benchmark vocabulary you must know:

- throughput
- requests/sec
- tokens/sec
- input tokens/sec
- output tokens/sec
- TTFT
- ITL
- end-to-end latency
- p50
- p90
- p95
- p99
- p99.9
- concurrency
- arrival rate
- goodput
- saturation point
- queueing delay

---

## Tools

### vLLM benchmarking

https://docs.vllm.ai/en/latest/benchmarking/

### GuideLLM

https://github.com/vllm-project/guidellm

### NVIDIA AIPerf

https://github.com/ai-dynamo/aiperf

### inference-perf

https://github.com/kubernetes-sigs/inference-perf

### MLPerf Inference

https://github.com/mlcommons/inference

https://mlcommons.org/benchmarks/inference/

### GenAI-Perf

https://github.com/triton-inference-server/perf_analyzer

### Triton Perf Analyzer

https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/perf_analyzer.html

### Locust

https://docs.locust.io/

### k6

https://grafana.com/docs/k6/latest/

### oha

https://github.com/hatoo/oha

### wrk

https://github.com/wg/wrk

### wrk2

https://github.com/giltene/wrk2

---

# 5. Capacity Planning

Learn:

```text
Arrival rate
      ↓
Queue
      ↓
Service rate
      ↓
Utilization
      ↓
Queueing delay
      ↓
Tail latency
```

Resources:

### Little's Law

https://en.wikipedia.org/wiki/Little%27s_law

### Google SRE Capacity Planning

https://sre.google/sre-book/handling-overload/

### Brendan Gregg

https://www.brendangregg.com/

### Anyscale: Reproducible Performance Metrics for LLM Inference

https://www.anyscale.com/blog/reproducible-performance-metrics-for-llm-inference

### Databricks: LLM Inference Performance Engineering

https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices

---

# 6. Phase 2: Observability

---

# 6.1 Prometheus

https://prometheus.io/docs/

Study:

- metric types
- labels
- PromQL
- recording rules
- alerting rules
- scrape model
- exporters
- cardinality
- histograms
- exemplars

### PromQL

https://prometheus.io/docs/prometheus/latest/querying/basics/

### Histograms

https://prometheus.io/docs/practices/histograms/

---

# 6.2 Grafana

https://grafana.com/docs/

Learn:

- dashboards
- variables
- PromQL
- alerting
- annotations
- provisioning
- dashboard-as-code

---

# 6.3 OpenTelemetry

https://opentelemetry.io/docs/

Study:

- traces
- spans
- metrics
- logs
- context propagation
- OTLP
- collectors
- sampling

### OpenTelemetry Collector

https://opentelemetry.io/docs/collector/

---

# 6.4 Tracing

### Grafana Tempo

https://grafana.com/docs/tempo/latest/

### Jaeger

https://www.jaegertracing.io/docs/

### Zipkin

https://zipkin.io/

Understand why distributed tracing becomes more useful when a request crosses:

```text
Client
  ↓
Gateway
  ↓
Router
  ↓
Scheduler
  ↓
Inference worker
  ↓
GPU
```

---

# 6.5 Logs

### Grafana Loki

https://grafana.com/docs/loki/latest/

### OpenSearch

https://opensearch.org/docs/latest/

### Elasticsearch

https://www.elastic.co/docs/

### Vector

https://vector.dev/docs/

### Fluent Bit

https://docs.fluentbit.io/

---

# 6.6 GPU observability

### NVIDIA DCGM

https://docs.nvidia.com/datacenter/dcgm/latest/

### DCGM Exporter

https://github.com/NVIDIA/dcgm-exporter

Track:

- GPU utilization
- SM utilization
- memory used
- memory bandwidth
- power
- temperature
- clocks
- ECC errors
- PCIe traffic
- NVLink
- MIG metrics where applicable

---

# 6.7 LLM-specific observability

### Langfuse

https://langfuse.com/docs

### OpenLIT

https://github.com/openlit/openlit

### Arize Phoenix

https://phoenix.arize.com/

https://github.com/Arize-ai/phoenix

### Helicone

https://www.helicone.ai/

Use these mainly to understand:

- token usage
- latency
- prompt/response tracing
- cost
- model-level telemetry
- evaluation signals

Do not replace infrastructure observability with an LLM observability product.

---

# 7. SRE and SLOs for AI

## Tier 1

### Google SRE Book

https://sre.google/sre-book/table-of-contents/

Prioritize:

- Service Level Objectives
- Monitoring
- Alerting
- Distributed Systems
- Handling Overload
- Cascading Failures
- Managing Critical State
- Data Integrity
- Emergency Response

### Google SRE Workbook

https://sre.google/workbook/table-of-contents/

---

## Books

### Implementing Service Level Objectives
Alex Hidalgo

https://www.oreilly.com/library/view/implementing-service-level-objectives/9781492076803/

### Seeking SRE
David N. Blank-Edelman

https://www.oreilly.com/library/view/seeking-sre/9781491978818/

### Site Reliability Engineering
Google

https://sre.google/sre-book/

---

## AI-specific SLOs to investigate

Do not blindly copy these. Design your own.

### Availability

```text
successful requests / total requests
```

### TTFT SLO

```text
99% of requests receive first token < X ms
```

### ITL SLO

```text
99% of generated tokens arrive within Y ms
```

### Generation completion

Measure the percentage of streams that complete successfully.

### Capacity SLO

Measure goodput under a defined workload.

### Cost SLO

Track cost/request or cost/1M tokens.

---

# 8. Alerting and Error Budgets

### Sloth

https://github.com/slok/sloth

### Pyrra

https://github.com/pyrra-dev/pyrra

Study:

- burn rate
- multi-window alerting
- error budgets
- alert fatigue
- symptom vs cause alerts

---

# 9. Phase 3: Load, Tail Latency and Failure Injection

---

# 9.1 Load testing

### k6

https://grafana.com/docs/k6/latest/

### Locust

https://docs.locust.io/

### oha

https://github.com/hatoo/oha

### Vegeta

https://github.com/tsenart/vegeta

### wrk

https://github.com/wg/wrk

### wrk2

https://github.com/giltene/wrk2

---

# 9.2 Tail latency

### The Tail at Scale

https://research.google/pubs/the-tail-at-scale/

This is a required paper.

Study:

- tail amplification
- hedged requests
- micro-partitioning
- request variance
- fanout
- queueing

---

# 9.3 Failure scenarios

Build experiments for:

```text
KV cache exhaustion
GPU OOM
CPU OOM
queue explosion
long request
slow request
slow consumer
pod crash
node failure
network packet loss
network latency
DNS failure
dependency timeout
retry storm
thundering herd
poison message
stale model
bad model rollout
GPU health failure
```

---

# 9.4 Chaos engineering

### Chaos Mesh

https://chaos-mesh.org/

### LitmusChaos

https://litmuschaos.io/

### Toxiproxy

https://github.com/Shopify/toxiproxy

### Chaos Engineering book

https://principlesofchaos.org/

Book:

> Chaos Engineering: System Resiliency Using Chaos Engineering
> Casey Rosenthal and Nora Jones

---

# 10. Kubernetes for AI Infrastructure

---

# 10.1 Kubernetes fundamentals

https://kubernetes.io/docs/

Learn deeply:

- scheduling
- requests/limits
- QoS classes
- probes
- taints/tolerations
- affinity
- topology spread
- StatefulSets
- Jobs
- Services
- Ingress
- Gateway API
- CRDs
- controllers/operators

---

# 10.2 NVIDIA GPU Operator

https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/

Understand the stack:

```text
Kubernetes
    ↓
GPU Operator
    ↓
NVIDIA Driver
    ↓
Container Toolkit
    ↓
Device Plugin
    ↓
DCGM
    ↓
GPU workload
```

---

# 10.3 KServe

https://kserve.github.io/website/

Study:

- InferenceService
- ServingRuntime
- autoscaling
- canary deployments
- model storage
- inference graphs
- transformer/predictor architecture
- generative inference

KServe's roadmap is particularly relevant because it explicitly targets GenAI inference, multi-GPU serving, custom-metric autoscaling, model caching and LLM gateway functionality.

---

# 10.4 KEDA

https://keda.sh/

Learn:

- event-driven autoscaling
- Prometheus scaler
- queue-based scaling
- custom metrics

For AI inference, investigate scaling based on:

- queue depth
- waiting requests
- tokens/sec
- GPU utilization
- TTFT
- request rate

---

# 10.5 Gateway API

https://gateway-api.sigs.k8s.io/

### Gateway API Inference Extension

https://gateway-api-inference-extension.sigs.k8s.io/

Important for model-aware routing.

---

# 10.6 llm-d

https://llm-d.ai/

https://github.com/llm-d/llm-d

Study as a Kubernetes-native LLM serving architecture.

---

# 10.7 NVIDIA Dynamo

https://github.com/ai-dynamo/dynamo

Study for modern distributed inference and disaggregated serving.

---

# 10.8 LeaderWorkerSet

https://github.com/kubernetes-sigs/lws

Useful for multi-node AI workloads.

---

# 11. Inference Networking and Routing

Study:

- load balancing
- request routing
- model-aware routing
- prefix-aware routing
- KV-cache-aware routing
- locality
- health checks
- circuit breakers
- retries
- timeouts
- connection pooling

Resources:

### Envoy

https://www.envoyproxy.io/docs/envoy/latest/

### Istio

https://istio.io/latest/docs/

### HAProxy

https://www.haproxy.org/

### NGINX

https://docs.nginx.com/

### Gateway API

https://gateway-api.sigs.k8s.io/

---

# 12. Phase 4: GPU Performance

---

# 12.1 GPU architecture

You need to understand:

```text
CPU
 |
PCIe / NVLink
 |
GPU
 |
SMs
 |
Warps
 |
Threads
 |
Registers
 |
Shared Memory
 |
L2
 |
HBM / VRAM
```

---

# 12.2 NVIDIA CUDA

### CUDA C++ Programming Guide

https://docs.nvidia.com/cuda/cuda-c-programming-guide/

### CUDA Best Practices Guide

https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/

### CUDA Samples

https://github.com/NVIDIA/cuda-samples

### CUDA Toolkit

https://developer.nvidia.com/cuda-toolkit

---

# 12.3 Books

### Programming Massively Parallel Processors
https://www.elsevier.com/books/programming-massively-parallel-processors/kirk/978-0-323-91231-0

Study chapters covering:

- GPU architecture
- CUDA programming
- memory hierarchy
- optimization
- parallel algorithms

### Professional CUDA C Programming

https://www.wiley.com/en-us/Professional+CUDA+C+Programming-p-9781118739327

### CUDA by Example

https://developer.nvidia.com/cuda-example

---

# 12.4 GPU profiling

### Nsight Systems

https://developer.nvidia.com/nsight-systems

Use for:

- CPU/GPU timeline
- synchronization
- kernel launches
- CUDA API activity
- process interactions

### Nsight Compute

https://developer.nvidia.com/nsight-compute

Use for:

- kernel-level analysis
- memory throughput
- occupancy
- instruction statistics
- warp behavior
- bottlenecks

### NVIDIA Compute Sanitizer

https://docs.nvidia.com/compute-sanitizer/

Use for:

- memory errors
- race conditions
- synchronization errors

---

# 12.5 GPU MODE

https://github.com/gpu-mode

https://www.gpumode.com/

Study their lectures and kernel optimization challenges.

This is particularly useful once you are comfortable writing CUDA/Triton kernels.

---

# 12.6 Triton

https://triton-lang.org/

Tutorials:

https://triton-lang.org/main/getting-started/tutorials/index.html

Learn:

- block programming
- tiling
- memory coalescing
- program IDs
- warps
- reductions
- fusion
- autotuning

---

# 12.7 CUTLASS

https://github.com/NVIDIA/cutlass

Study when you want to understand production-grade GPU kernels and tensor-core programming.

---

# 12.8 PyTorch internals

### PyTorch documentation

https://pytorch.org/docs/stable/

### Profiler

https://pytorch.org/docs/stable/profiler.html

### torch.compile

https://pytorch.org/docs/stable/torch.compiler.html

### TorchInductor

https://pytorch.org/docs/stable/torch.compiler_get_started.html

### PyTorch performance tuning

https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html

---

# 13. Attention Optimization

---

## FlashAttention

https://arxiv.org/abs/2205.14135

Read carefully.

Understand:

```text
Naive attention
     ↓
Materializes large matrices
     ↓
HBM traffic
     ↓
Slow
```

versus:

```text
Tiled / IO-aware attention
     ↓
Less HBM traffic
     ↓
Better locality
     ↓
Higher performance
```

---

## FlashAttention-2

https://arxiv.org/abs/2307.08691

## FlashAttention-3

https://arxiv.org/abs/2407.08608

## FlashAttention repository

https://github.com/Dao-AILab/flash-attention

---

# 14. Quantization

Learn:

- FP32
- FP16
- BF16
- FP8
- INT8
- INT4
- weight-only quantization
- activation quantization
- GPTQ
- AWQ
- SmoothQuant

Resources:

### Hugging Face Quantization

https://huggingface.co/docs/transformers/main/en/quantization

### GPTQ

https://arxiv.org/abs/2210.17323

### AWQ

https://arxiv.org/abs/2306.00978

### SmoothQuant

https://arxiv.org/abs/2211.10438

### bitsandbytes

https://github.com/bitsandbytes-foundation/bitsandbytes

### NVIDIA Model Optimizer

https://github.com/NVIDIA/Model-Optimizer

---

# 15. GPU Memory

Study:

- fragmentation
- allocation
- reserved vs allocated memory
- CUDA caching allocator
- pinned memory
- unified memory
- HBM bandwidth
- PCIe
- NVLink

Resources:

### PyTorch CUDA memory management

https://pytorch.org/docs/stable/notes/cuda.html#cuda-memory-management

### PyTorch memory snapshot

https://pytorch.org/docs/stable/torch_cuda_memory.html

### NVIDIA CUDA memory documentation

https://docs.nvidia.com/cuda/

---

# 16. GPU Networking

This becomes important after single-GPU serving.

Study:

- PCIe
- NVLink
- InfiniBand
- RoCE
- RDMA
- GPUDirect
- NCCL
- collective communication

---

## NCCL

https://docs.nvidia.com/deeplearning/nccl/

https://github.com/NVIDIA/nccl

Study:

- all-reduce
- all-gather
- reduce-scatter
- broadcast
- ring algorithms
- tree algorithms
- topology

---

## NVIDIA networking

https://developer.nvidia.com/networking

## GPUDirect

https://developer.nvidia.com/gpudirect

---

# 17. Distributed Inference

Learn:

- tensor parallelism
- pipeline parallelism
- expert parallelism
- data parallelism
- context parallelism
- disaggregated prefill/decode
- multi-node inference
- KV-cache transfer

Resources:

### vLLM distributed serving

https://docs.vllm.ai/en/latest/serving/distributed_serving.html

### SGLang distributed serving

https://docs.sglang.ai/

### TensorRT-LLM parallelism

https://nvidia.github.io/TensorRT-LLM/

### NVIDIA Dynamo

https://github.com/ai-dynamo/dynamo

### llm-d

https://llm-d.ai/

---

# 18. Phase 5: Distributed Systems

---

# 18.1 MIT 6.5840

https://pdos.csail.mit.edu/6.824/

Do the labs.

Important topics:

- RPC
- threads
- Raft
- key/value services
- sharding
- replication
- fault tolerance

The course explicitly focuses on fault tolerance, replication and consistency and includes programming labs.

---

# 18.2 Designing Data-Intensive Applications

Martin Kleppmann

https://dataintensive.net/

Highest-priority chapters:

- reliability
- data models
- storage
- replication
- partitioning
- transactions
- distributed systems
- batch processing
- stream processing

---

# 18.3 Raft

### Raft website

https://raft.github.io/

### Raft paper

https://raft.github.io/raft.pdf

### Raft visualization

https://raft.github.io/raftscope/index.html

---

# 18.4 Jepsen

https://jepsen.io/

Read real failure analyses.

Learn to ask:

```text
What did the system promise?
What actually happened?
What failure caused the divergence?
How was it detected?
How could the design prevent it?
```

---

# 18.5 Fly.io Distributed Systems Challenge

https://fly.io/dist-sys/

Excellent practical distributed systems exercises.

---

# 18.6 Distributed systems papers

### Dynamo

https://www.allthingsdistributed.org/files/amazon-dynamo-sosp2007.pdf

### MapReduce

https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/

### Spanner

https://research.google/pubs/spanner-googles-globally-distributed-database/

### Bigtable

https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/

### Kafka

https://www.usenix.org/conference/nsdi11/kafka

### Borg

https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/

### Kubernetes

https://kubernetes.io/docs/concepts/architecture/

---

# 19. Queueing and Messaging

You should understand:

- queues
- streams
- consumer groups
- partitions
- offsets
- acknowledgements
- retries
- dead-letter queues
- ordering
- backpressure
- delivery semantics

---

## Redis Streams

https://redis.io/docs/latest/develop/data-types/streams/

## NATS

https://docs.nats.io/

## JetStream

https://docs.nats.io/nats-concepts/jetstream

## Apache Kafka

https://kafka.apache.org/documentation/

## Redpanda

https://docs.redpanda.com/

## RabbitMQ

https://www.rabbitmq.com/docs

## Apache Pulsar

https://pulsar.apache.org/docs/

---

# 20. Reliability Patterns

Study these until you can implement them without a library:

- timeout
- retry
- exponential backoff
- jitter
- circuit breaker
- bulkhead
- rate limiting
- load shedding
- backpressure
- queue limits
- admission control
- hedged requests
- idempotency
- deduplication
- dead-letter queue

---

# 21. Backpressure

Resources:

### Reactive Manifesto

https://www.reactivemanifesto.org/

### Tokio backpressure concepts

https://tokio.rs/tokio/tutorial

### Google SRE overload handling

https://sre.google/sre-book/handling-overload/

### Netflix resilience engineering

https://netflixtechblog.com/

---

# 22. Rust Systems Track

The original roadmap assigns roughly 1.5 hours/week to this track.

---

# 22.1 Rust fundamentals

### The Rust Book

https://doc.rust-lang.org/book/

### Rust By Example

https://doc.rust-lang.org/rust-by-example/

### Rustlings

https://github.com/rust-lang/rustlings

### Rust Reference

https://doc.rust-lang.org/reference/

### Rustonomicon

https://doc.rust-lang.org/nomicon/

---

# 22.2 Advanced Rust

### Rust for Rustaceans

https://nostarch.com/rust-rustaceans

### Jon Gjengset

https://www.youtube.com/@jon Gjengset

### Jon Gjengset: Crust of Rust

https://www.youtube.com/playlist?list=PLqbS7AVVErFh9oXQ8X4wZg5bZs4Jx7hY

---

# 22.3 Async Rust

### Tokio

https://tokio.rs/

https://tokio.rs/tokio/tutorial

Study:

- runtime
- tasks
- async/await
- channels
- cancellation
- synchronization
- TCP
- backpressure

---

# 22.4 Axum

https://docs.rs/axum/

Use it for your inference gateway.

---

# 22.5 Tonic

https://github.com/hyperium/tonic

Use for gRPC.

---

# 22.6 Rust observability

### tracing

https://docs.rs/tracing/

### tracing-subscriber

https://docs.rs/tracing-subscriber/

### metrics

https://docs.rs/metrics/

### OpenTelemetry Rust

https://opentelemetry.io/docs/languages/rust/

---

# 23. Rust Performance

### Criterion

https://github.com/bheisler/criterion.rs

### hdrhistogram

https://github.com/HdrHistogram/HdrHistogram_rust

### Tokio console

https://tokio.rs/tokio-console

### Flamegraph

https://github.com/flamegraph-rs/flamegraph

---

# 24. Linux Systems

You should be able to investigate a production machine without guessing.

Learn:

- processes
- threads
- scheduling
- virtual memory
- file descriptors
- sockets
- TCP
- syscalls
- cgroups
- namespaces
- I/O
- page cache
- CPU scheduling
- memory pressure

---

# 24.1 Essential tools

```text
ps
top
htop
vmstat
iostat
sar
mpstat
pidstat
ss
ip
tcpdump
strace
lsof
perf
ftrace
dmesg
journalctl
systemctl
nsenter
unshare
```

---

# 24.2 Brendan Gregg

https://www.brendangregg.com/

### Linux Performance

https://www.brendangregg.com/linuxperf.html

### Systems Performance

Book:

https://www.brendangregg.com/systems-performance-2nd-edition-book.html

### BPF Performance Tools

https://www.brendangregg.com/bpf-performance-tools-book.html

### Flame Graphs

https://www.brendangregg.com/flamegraphs.html

---

# 25. eBPF

This is not the main roadmap track, but it is highly valuable for your SRE/system performance direction.

---

## eBPF Foundation

https://ebpf.foundation/

### eBPF documentation

https://docs.ebpf.io/

### Linux kernel BPF documentation

https://docs.kernel.org/bpf/

### bpftrace

https://github.com/bpftrace/bpftrace

### BCC

https://github.com/iovisor/bcc

### libbpf

https://github.com/libbpf/libbpf

### Cilium

https://docs.cilium.io/

### Tetragon

https://github.com/cilium/tetragon

---

## Books

### Learning eBPF
Liz Rice

https://www.oreilly.com/library/view/learning-ebpf/9781098135119/

### Linux Observability with BPF
https://www.oreilly.com/library/view/linux-observability-with/9781492050193/

---

# 26. Networking for AI Infrastructure

Learn:

- TCP
- UDP
- HTTP/1.1
- HTTP/2
- HTTP/3
- gRPC
- TLS
- DNS
- connection pooling
- load balancing
- congestion control
- packet loss
- latency
- bandwidth
- MTU
- ECMP
- RDMA

---

## Resources

### Computer Networking: A Top-Down Approach

https://gaia.cs.umass.edu/kurose_ross/

### Beej's Guide to Network Programming

https://beej.us/guide/bgnet/

### Cloudflare Learning Center

https://www.cloudflare.com/learning/

### Cloudflare Blog

https://blog.cloudflare.com/

### High Performance Browser Networking

https://hpbn.co/

---

# 27. gRPC

https://grpc.io/docs/

Study:

- protobuf
- HTTP/2
- streaming
- deadlines
- retries
- interceptors
- load balancing

### gRPC Rust

https://github.com/hyperium/tonic

### gRPC Go

https://grpc.io/docs/languages/go/

---

# 28. Storage and Databases

AI infrastructure still depends heavily on storage.

Learn:

- WAL
- LSM trees
- B-trees
- compaction
- fsync
- durability
- caching
- object storage
- NVMe
- distributed storage

---

# 28.1 Database Internals

Alex Petrov

https://www.oreilly.com/library/view/database-internals/9781492040347/

Particularly useful for your Rust WAL project.

---

# 28.2 RocksDB

https://github.com/facebook/rocksdb

Study:

- WAL
- memtables
- SSTables
- compaction

---

# 28.3 FoundationDB

https://www.foundationdb.org/

Interesting for distributed transactional storage.

---

# 28.4 MinIO

https://min.io/docs/

Useful for S3-compatible object storage experiments.

---

# 29. Model Storage and Data Plane

Study:

- object storage
- model artifacts
- checkpoints
- model caching
- local SSD
- network storage
- lazy loading
- warm vs cold starts

Resources:

### S3

https://docs.aws.amazon.com/s3/

### MinIO

https://min.io/docs/

### Hugging Face Hub

https://huggingface.co/docs/hub/

---

# 30. Model Loading and Cold Start

Investigate:

```text
Container startup
    ↓
GPU initialization
    ↓
Model download
    ↓
Model deserialization
    ↓
Weight allocation
    ↓
CUDA graph setup
    ↓
Warmup
    ↓
Ready
```

Experiments:

- local SSD vs object storage
- model cache vs cold download
- quantized vs full precision
- one replica vs multiple replicas
- shared model storage
- startup probe behavior

---

# 31. Autoscaling AI Workloads

Learn why CPU-based autoscaling is often insufficient.

Study scaling signals:

```text
request rate
queue depth
waiting requests
GPU utilization
KV cache utilization
TTFT
tokens/sec
goodput
```

Resources:

- KEDA: https://keda.sh/
- Kubernetes HPA: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
- KServe: https://kserve.github.io/website/
- Prometheus Adapter: https://github.com/kubernetes-sigs/prometheus-adapter
- Gateway API Inference Extension: https://gateway-api-inference-extension.sigs.k8s.io/

---

# 32. Model Routing

Study:

- least-loaded routing
- latency-aware routing
- model-aware routing
- prefix-aware routing
- KV-cache-aware routing
- locality-aware routing
- weighted routing
- fallback routing

Resources:

- Gateway API Inference Extension: https://gateway-api-inference-extension.sigs.k8s.io/
- KServe: https://kserve.github.io/website/
- llm-d: https://llm-d.ai/
- NVIDIA Dynamo: https://github.com/ai-dynamo/dynamo
- SGLang: https://docs.sglang.ai/

---

# 33. Multi-Tenancy

Eventually investigate:

- tenant isolation
- GPU sharing
- quotas
- rate limits
- noisy neighbors
- model isolation
- namespace isolation
- cost attribution

Resources:

### Kubernetes ResourceQuota

https://kubernetes.io/docs/concepts/policy/resource-quotas/

### NVIDIA MIG

https://docs.nvidia.com/datacenter/tesla/mig-user-guide/

### Kubernetes Dynamic Resource Allocation

https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/

---

# 34. GPU Sharing

Study:

- MIG
- time slicing
- MPS
- GPU partitioning
- scheduling
- isolation

Resources:

- NVIDIA MIG: https://docs.nvidia.com/datacenter/tesla/mig-user-guide/
- NVIDIA GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/
- Kubernetes DRA: https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/

---

# 35. Distributed GPU Communication

Learn:

```text
GPU 0 ───── GPU 1
 |             |
 |             |
GPU 2 ───── GPU 3
```

and how topology affects:

- all-reduce
- all-gather
- reduce-scatter
- tensor parallelism

Resources:

- NCCL: https://docs.nvidia.com/deeplearning/nccl/
- NCCL GitHub: https://github.com/NVIDIA/nccl
- NVIDIA Networking: https://developer.nvidia.com/networking
- GPUDirect: https://developer.nvidia.com/gpudirect

---

# 36. Cost Engineering

Eventually track:

```text
cost/request
cost/input-token
cost/output-token
GPU utilization
GPU-hours/request
idle GPU time
model loading cost
network cost
storage cost
```

Resources:

### AWS EC2 pricing

https://aws.amazon.com/ec2/pricing/

### AWS GPU instances

https://aws.amazon.com/ec2/instance-types/

### Google Cloud GPU pricing

https://cloud.google.com/compute/gpus-pricing

### Azure GPU VMs

https://azure.microsoft.com/pricing/details/virtual-machines/linux/

### RunPod

https://www.runpod.io/

### Modal

https://modal.com/

### Lambda Cloud

https://lambda.ai/

---

# 37. Advanced Inference Topics

These come **after** the core roadmap.

---

## Speculative decoding

- https://arxiv.org/abs/2211.17192
- https://arxiv.org/abs/2302.01318

Study:

- draft model
- target model
- acceptance rate
- latency trade-offs

---

## Prefix caching

Study:

- shared prefixes
- cache hit rate
- cache eviction
- routing implications

vLLM:
https://docs.vllm.ai/

SGLang:
https://docs.sglang.ai/

---

## Disaggregated serving

Study:

```text
          ┌──────────────┐
Request → │ Prefill GPUs │
          └──────┬───────┘
                 │ KV
                 ↓
          ┌──────────────┐
          │ Decode GPUs  │
          └──────────────┘
```

Resources:

- DistServe: https://arxiv.org/abs/2401.09670
- NVIDIA Dynamo: https://github.com/ai-dynamo/dynamo
- llm-d: https://llm-d.ai/

---

## Mixture of Experts

Study:

- sparse activation
- expert routing
- expert parallelism
- load imbalance
- all-to-all communication

Resources:

### Switch Transformers

https://arxiv.org/abs/2101.03961

### Mixtral

https://arxiv.org/abs/2401.04088

### DeepSeekMoE

https://arxiv.org/abs/2401.06066

---

# 38. AI Systems Design

Useful once you have enough implementation experience.

### AI Infrastructure & System Design resources

https://infra.riteshsonawane.com/

This current resource collection includes dedicated material on inference engineering, GPU engineering, observability, AI system design, vLLM internals and SRE.

### Modelplane inference guide

https://docs.modelplane.ai/guides/inference-guide/

Useful as a stack-oriented reference.

### AER Labs inference resources

https://github.com/aerlabsAI/ai-inference-resources

Covers:

- inference fundamentals
- engines
- attention
- quantization
- CUDA
- distributed inference
- hardware architecture

---

# 39. Production AI Infrastructure Architecture

Practice designing architectures like:

## Single model

```text
Client
  ↓
API Gateway
  ↓
vLLM
  ↓
GPU
```

## Production single-region

```text
Clients
   ↓
Gateway
   ↓
Load Balancer
   ↓
Inference Router
   ↓
┌───────────────┐
│ GPU Worker 1  │
│ GPU Worker 2  │
│ GPU Worker 3  │
└───────────────┘
   ↓
Metrics / Logs / Traces
```

## Queue-based

```text
Client
  ↓
Gateway
  ↓
Queue
  ↓
Workers
  ↓
GPU
```

## Distributed

```text
                  ┌───────────────┐
                  │ Router        │
                  └───────┬───────┘
                          │
            ┌─────────────┼─────────────┐
            ↓             ↓             ↓
       GPU Cluster A GPU Cluster B GPU Cluster C
            │             │             │
         Prefill       Prefill       Prefill
            │             │             │
         Decode        Decode        Decode
```

---

# 40. Flagship Project 1 Resource Map

## Project

**Breaking AI Infra**

Build a production-style vLLM service that you intentionally break.

### Core stack

```text
Kubernetes
vLLM
NVIDIA GPU Operator
Prometheus
Grafana
OpenTelemetry
Tempo
Loki
k6
Chaos Mesh
Toxiproxy
KEDA
```

### Required experiments

- KV cache exhaustion
- GPU OOM
- queue buildup
- long request
- pod crash
- network latency
- network loss
- node throttling
- retry storm
- autoscaling failure

### Required outputs

- reproducible repository
- architecture diagram
- benchmark data
- dashboards
- SLOs
- alert rules
- four+ postmortems
- demo video
- technical article

---

# 41. Flagship Project 2 Resource Map

## Queue-based inference platform

Recommended architecture:

```text
Client
   ↓
Rust Gateway
   ↓
Rate Limiter
   ↓
Queue
   ↓
Scheduler
   ↓
Inference Workers
   ↓
vLLM / SGLang
   ↓
GPU
```

### Rust stack

- Tokio: https://tokio.rs/
- Axum: https://docs.rs/axum/
- Tonic: https://github.com/hyperium/tonic
- tracing: https://docs.rs/tracing/
- hdrhistogram: https://github.com/HdrHistogram/HdrHistogram_rust
- Criterion: https://github.com/bheisler/criterion.rs

### Queue options

Start with one:

- Redis Streams: https://redis.io/docs/latest/develop/data-types/streams/
- NATS JetStream: https://docs.nats.io/nats-concepts/jetstream
- Kafka: https://kafka.apache.org/documentation/

Do not implement all three.

---

# 42. Research Paper Reading Strategy

For every paper, write:

```markdown
# Paper

## Problem

What problem exists?

## Why existing systems fail

What was wrong with the previous approach?

## Core idea

What changed?

## System architecture

How does the system work?

## Bottleneck

What was the expensive resource?

## Evaluation

What workloads were used?

## Result

What improved?

## Failure modes

Where does the approach break?

## What I would change

My own critique.

## Implementation idea

What can I reproduce?
```

---

# 43. Recommended Paper Sequence

## Level 1

1. Attention Is All You Need
2. The Tail at Scale
3. Orca
4. PagedAttention
5. FlashAttention

## Level 2

6. FlashAttention-2
7. Splitwise
8. Sarathi-Serve
9. DistServe
10. FastServe

## Level 3

11. Speculative Decoding
12. Medusa
13. EAGLE
14. AWQ
15. SmoothQuant
16. GPTQ

## Level 4

17. MoE systems papers
18. disaggregated inference papers
19. KV-cache management papers
20. multi-GPU scheduling papers
21. inference networking papers

---

# 44. Courses

## Highest priority

### MIT 6.5840 Distributed Systems

https://pdos.csail.mit.edu/6.824/

### Karpathy Zero to Hero

https://karpathy.ai/zero-to-hero.html

### GPU MODE

https://github.com/gpu-mode

### CUDA courses

https://developer.nvidia.com/cuda-education

### NVIDIA Deep Learning Institute

https://www.nvidia.com/en-us/training/

---

# 45. More Courses

### Full Stack Deep Learning

https://fullstackdeeplearning.com/

Useful for understanding production ML systems.

### Made With ML

https://madewithml.com/

Useful for MLOps foundations.

### Stanford CS336: Language Modeling from Scratch

https://cs336.stanford.edu/

Particularly valuable for deep model/system understanding.

### Stanford CS244B: Distributed Systems

https://web.stanford.edu/class/cs244b/

### CMU systems courses

https://www.cs.cmu.edu/

Search for:

- distributed systems
- operating systems
- computer architecture
- networking
- parallel computing

---

# 46. Books: Priority Ranking

## Tier 1

### Designing Data-Intensive Applications
Martin Kleppmann

https://dataintensive.net/

### Site Reliability Engineering
Google

https://sre.google/sre-book/

### The SRE Workbook
Google

https://sre.google/workbook/

### Systems Performance
Brendan Gregg

https://www.brendangregg.com/systems-performance-2nd-edition-book.html

### Programming Massively Parallel Processors
Hwu, Kirk, Hajj

https://www.elsevier.com/books/programming-massively-parallel-processors/kirk/978-0-323-91231-0

---

## Tier 2

### Database Internals
Alex Petrov

https://www.oreilly.com/library/view/database-internals/9781492040347/

### Observability Engineering
Charity Majors, Liz Fong-Jones, George Miranda

https://www.oreilly.com/library/view/observability-engineering/9781492076438/

### Implementing Service Level Objectives
Alex Hidalgo

https://www.oreilly.com/library/view/implementing-service-level-objectives/9781492076803/

### Rust for Rustaceans
Jon Gjengset

https://nostarch.com/rust-rustaceans

---

## Tier 3

### BPF Performance Tools
Brendan Gregg

https://www.brendangregg.com/bpf-performance-tools-book.html

### Learning eBPF
Liz Rice

https://www.oreilly.com/library/view/learning-ebpf/9781098135119/

### Chaos Engineering
Casey Rosenthal and Nora Jones

https://principlesofchaos.org/

### Computer Networking: A Top-Down Approach

https://gaia.cs.umass.edu/kurose_ross/

---

# 47. Blogs and Engineering Sources

Read these selectively.

### Google Research

https://research.google/

### Google SRE

https://sre.google/

### Google Cloud Blog

https://cloud.google.com/blog/

### NVIDIA Developer Blog

https://developer.nvidia.com/blog/

### NVIDIA Technical Blog

https://developer.nvidia.com/blog/category/deep-learning/

### Meta Engineering

https://engineering.fb.com/

### Microsoft Research

https://www.microsoft.com/en-us/research/

### Netflix Tech Blog

https://netflixtechblog.com/

### Uber Engineering

https://www.uber.com/blog/engineering/

### Cloudflare Blog

https://blog.cloudflare.com/

### AWS Architecture Blog

https://aws.amazon.com/blogs/architecture/

### AWS Machine Learning Blog

https://aws.amazon.com/blogs/machine-learning/

### Databricks Engineering

https://www.databricks.com/blog/category/engineering

### Anyscale Blog

https://www.anyscale.com/blog

### Hugging Face Blog

https://huggingface.co/blog

### Modal Blog

https://modal.com/blog

### Fly.io Blog

https://fly.io/blog/

---

# 48. Source Code Reading Order

Do not read giant repositories randomly.

## First

### llama.cpp

Understand the basic inference loop.

https://github.com/ggml-org/llama.cpp

## Second

### vLLM

Read:

```text
API
↓
engine
↓
scheduler
↓
KV cache
↓
worker
↓
model runner
```

https://github.com/vllm-project/vllm

## Third

### SGLang

Compare architectural choices.

https://github.com/sgl-project/sglang

## Fourth

### TensorRT-LLM

Study optimized execution.

https://github.com/NVIDIA/TensorRT-LLM

## Fifth

### KServe

Understand the serving control plane.

https://github.com/kserve/kserve

## Sixth

### Kubernetes

Read the architecture and controller patterns.

https://github.com/kubernetes/kubernetes

---

# 49. Advanced Tools Worth Knowing

Do not learn these all immediately.

## Serving

- vLLM
- SGLang
- TensorRT-LLM
- Triton
- TGI
- llama.cpp
- Ray Serve
- KServe
- NVIDIA Dynamo
- llm-d

## GPU

- CUDA
- Triton
- CUTLASS
- NCCL
- Nsight Systems
- Nsight Compute
- Compute Sanitizer

## Kubernetes

- GPU Operator
- KServe
- KEDA
- Gateway API
- Gateway API Inference Extension
- LeaderWorkerSet
- DRA

## Observability

- Prometheus
- Grafana
- OpenTelemetry
- Tempo
- Loki
- Jaeger
- DCGM
- Langfuse
- Phoenix

## Reliability

- k6
- Chaos Mesh
- Toxiproxy
- Sloth
- Pyrra

## Systems

- perf
- eBPF
- bpftrace
- BCC
- strace
- tcpdump
- flamegraph

---

# 50. What NOT to Learn Yet

Avoid turning this roadmap into tool collecting.

Do not simultaneously learn:

- every inference engine
- every observability product
- every cloud
- every Kubernetes operator
- every vector database
- every agent framework
- every LLM framework
- every GPU architecture
- every distributed database

For the first six months, depth beats breadth.

---

# 51. Suggested Learning Order

```text
LLM fundamentals
      ↓
Inference arithmetic
      ↓
KV cache
      ↓
Prefill / Decode
      ↓
vLLM
      ↓
Benchmarking
      ↓
Prometheus
      ↓
Grafana
      ↓
OpenTelemetry
      ↓
SLOs
      ↓
Load testing
      ↓
Failure injection
      ↓
Kubernetes GPU workloads
      ↓
GPU architecture
      ↓
CUDA
      ↓
Nsight
      ↓
Triton
      ↓
Distributed systems
      ↓
Rust gateway
      ↓
Queues
      ↓
Backpressure
      ↓
Distributed inference
```

---

# 52. First 30 Resources to Complete

If the full library feels too large, use this exact list.

1. Karpathy Intro to LLMs
2. Karpathy Let's build GPT
3. Attention Is All You Need
4. Kipply Transformer Inference Arithmetic
5. Lilian Weng Inference Optimization
6. vLLM docs
7. PagedAttention
8. Orca
9. The Tail at Scale
10. GuideLLM
11. Prometheus docs
12. Grafana docs
13. OpenTelemetry docs
14. Google SRE Book
15. Google SRE Workbook
16. k6
17. Chaos Mesh
18. Kubernetes docs
19. NVIDIA GPU Operator
20. KServe
21. CUDA Programming Guide
22. CUDA Best Practices
23. Nsight Systems
24. Nsight Compute
25. FlashAttention
26. MIT 6.5840
27. Designing Data-Intensive Applications
28. Raft
29. The Rust Book
30. Systems Performance

---

# 53. First 10 Projects / Experiments

## 1. KV Cache Calculator

Input:

```text
layers
heads
head dimension
dtype
sequence length
batch size
```

Output:

```text
KV memory
```

---

## 2. Single-GPU vLLM benchmark

Run:

```text
concurrency = 1
concurrency = 8
concurrency = 32
concurrency = 64
```

Measure:

- TTFT
- ITL
- p50
- p95
- p99
- output tok/s
- request throughput
- GPU memory

---

## 3. vLLM vs SGLang

Same:

- model
- GPU
- prompt dataset
- output length
- concurrency

Compare honestly.

---

## 4. Inference dashboard

Build:

```text
Request rate
Queue depth
Running requests
Waiting requests
KV cache
TTFT
ITL
GPU utilization
GPU memory
GPU power
```

---

## 5. SLO system

Implement:

```text
availability SLO
TTFT SLO
ITL SLO
burn-rate alert
```

---

## 6. Load-collapse experiment

Increase arrival rate until:

```text
latency
   ↑
   ↑
   ↑
collapse
```

Find the knee.

---

## 7. KV cache exhaustion

Trigger it intentionally.

Document:

```text
trigger
signal
failure
user impact
recovery
prevention
```

---

## 8. GPU OOM experiment

Compare:

- long context
- high concurrency
- large batch
- low memory utilization setting
- fragmentation

---

## 9. Pod-kill experiment

Kill an inference pod during generation.

Measure:

- client behavior
- lost request
- retry behavior
- recovery time

---

## 10. Queue-based Rust inference gateway

Implement:

```text
Axum
+
Tokio
+
Queue
+
Rate limiter
+
Timeout
+
Retry
+
Idempotency
+
Load shedding
+
vLLM
```

---

# 54. Content / Documentation Resources

Your documentation should be treated as engineering output.

### Mermaid

https://mermaid.js.org/

### Excalidraw

https://excalidraw.com/

### MkDocs

https://www.mkdocs.org/

### Docusaurus

https://docusaurus.io/

### GitHub Pages

https://pages.github.com/

---

# 55. Experiment Template

Use this for every experiment:

```markdown
# Experiment: <name>

## Hypothesis

What do I expect?

## Environment

- GPU:
- CPU:
- RAM:
- CUDA:
- Driver:
- Model:
- Engine:
- Version:
- Batch/concurrency:

## Workload

- Input tokens:
- Output tokens:
- Arrival rate:
- Duration:

## Metrics

- TTFT:
- ITL:
- p50:
- p95:
- p99:
- Throughput:
- GPU utilization:
- GPU memory:

## Result

What happened?

## Surprise

What did I get wrong?

## Root cause

Why?

## Fix

What changed?

## Before vs After

| Metric | Before | After |
|---|---:|---:|
| p50 | | |
| p95 | | |
| p99 | | |
| TTFT | | |
| Throughput | | |

## Failure mode

How could this hurt production?

## Next experiment

What should I test next?
```

---

# 56. Postmortem Template

```markdown
# Incident: <name>

## Summary

## Impact

## Timeline

## Detection

## Trigger

## Root Cause

## Contributing Factors

## Why Existing Alerts Failed

## Recovery

## Corrective Actions

### Immediate

### Short-term

### Long-term

## What We Learned

## Reproduction

## Metrics

## Related Experiments
```

---

# 57. Architecture Review Checklist

For every AI serving system, ask:

### Model

- What model?
- What precision?
- How much VRAM?
- How much KV cache?
- How long are requests?

### Serving

- Which engine?
- How does batching work?
- How does scheduling work?
- How does preemption work?

### GPU

- Compute bound or memory bound?
- What is HBM utilization?
- What is SM utilization?
- Is PCIe/NVLink limiting performance?

### Reliability

- What happens on GPU OOM?
- What happens on worker death?
- What happens on queue overload?
- What happens on dependency failure?

### Networking

- Where is the bottleneck?
- How are connections managed?
- What are timeout values?
- What happens when packets are lost?

### Observability

- What are the SLIs?
- What are the SLOs?
- Which metrics detect saturation?
- Can one trace follow a request end-to-end?

### Scaling

- What triggers scaling?
- How long does a new replica take to become ready?
- What happens during scale-up?
- What happens during scale-down?

### Cost

- Cost/request?
- Cost/token?
- GPU idle time?
- Model loading overhead?

---

# 58. Research Discovery Sources

Use these when you need new papers.

### arXiv

https://arxiv.org/

Search:

- LLM inference
- LLM serving
- GPU systems
- distributed inference
- KV cache
- GPU scheduling
- inference optimization

### Papers With Code

https://paperswithcode.com/

### Semantic Scholar

https://www.semanticscholar.org/

### Google Scholar

https://scholar.google.com/

### ACM Digital Library

https://dl.acm.org/

### USENIX

https://www.usenix.org/

### MLSys

https://mlsys.org/

### NeurIPS

https://neurips.cc/

### ICML

https://icml.cc/

### OSDI

https://www.usenix.org/conferences/byname/OSDI

### NSDI

https://www.usenix.org/conferences/byname/NSDI

---

# 59. Communities

Use communities for questions and current engineering discussions, not as your primary source of truth.

- GPU MODE: https://github.com/gpu-mode
- vLLM GitHub Discussions: https://github.com/vllm-project/vllm/discussions
- Kubernetes Slack: https://slack.k8s.io/
- CNCF: https://www.cncf.io/
- eBPF Slack/community: https://ebpf.foundation/
- Rust Users Forum: https://users.rust-lang.org/
- Rust Discord: https://www.rust-lang.org/community
- NVIDIA Developer Forums: https://forums.developer.nvidia.com/
- Hugging Face Forums: https://discuss.huggingface.co/

---

# 60. Current AI Infrastructure Landscape to Track

As you progress, keep an eye on:

```text
vLLM
SGLang
TensorRT-LLM
Triton
NVIDIA Dynamo
llm-d
KServe
Gateway API Inference Extension
Ray Serve
TGI
llama.cpp
```

For GPUs:

```text
CUDA
Triton
CUTLASS
FlashAttention
NCCL
Nsight
DCGM
GPU Operator
DRA
MIG
```

For observability:

```text
Prometheus
Grafana
OpenTelemetry
Tempo
Loki
DCGM
Langfuse
Phoenix
```

For systems:

```text
Rust
Go
Tokio
Axum
gRPC
Kafka
NATS
Redis Streams
eBPF
perf
```

---

# 61. High-Value 2026 Resource Additions

The ecosystem is moving quickly, so these are worth monitoring alongside the original roadmap.

### Pidoku AI Infrastructure Learning Materials

https://infra.riteshsonawane.com/

Contains dedicated learning tracks for inference engineering, GPU engineering, observability, AI system design, vLLM internals, Go and SRE.

### AI Inference Resources

https://github.com/aerlabsAI/ai-inference-resources

A broad curated collection covering inference engines, attention, quantization, CUDA, distributed inference and hardware.

### Modelplane Inference Guide

https://docs.modelplane.ai/guides/inference-guide/

A practical stack-oriented reference for GPU Kubernetes, kernels and inference engines.

### Inference Engineering Course

https://fanout.sh/inference-eng

A structured course covering inference fundamentals, measurement, serving engines, KV memory, profiling and optimization.

### Learn GenAI Inference and Serving

https://learngenai.sunmintz.com/learn/inference-and-serving/

Useful for connecting KV-cache math, serving configuration, capacity planning and production metrics.

---

# 62. The Actual Priority

If time gets tight, use this order:

```text
1. vLLM
2. Inference arithmetic
3. KV cache
4. Benchmarking
5. Prometheus
6. Grafana
7. OpenTelemetry
8. SLOs
9. Kubernetes
10. Failure injection
11. CUDA
12. Nsight
13. Triton
14. Distributed systems
15. Rust
16. Queues
17. Multi-GPU inference
18. Advanced research
```

Do not reverse this order because a topic looks more impressive.

---

# 63. Final Rule

The roadmap is successful only if you can eventually answer this question for an AI system:

> **"It is slow. Why?"**

And then investigate systematically:

```text
Request rate?
    ↓
Queueing?
    ↓
Scheduler?
    ↓
Batching?
    ↓
KV cache?
    ↓
CPU?
    ↓
GPU utilization?
    ↓
Memory bandwidth?
    ↓
Kernel?
    ↓
PCIe / NVLink?
    ↓
Network?
    ↓
Storage?
    ↓
Dependency?
    ↓
Failure / retry?
```

The end state is not knowing 100 tools.

The end state is being able to look at a broken AI system, form a hypothesis, measure it, prove or disprove it, fix it, and explain exactly why the fix worked.

---

# 64. Source Notes

The original roadmap supplied for this library defines the six-month sequence, starting with inference serving and observability, followed by load/failure engineering, GPU performance, distributed systems, and consolidation. It also identifies vLLM, SGLang, TensorRT-LLM, Triton, Prometheus, Grafana, OpenTelemetry, DCGM, Kubernetes, KServe, KEDA, CUDA, Nsight, MIT 6.5840, DDIA and Rust as core resources.

Additional resources in this file were selected to fill gaps around:

- modern inference benchmarking
- multi-GPU and disaggregated serving
- Kubernetes-native GenAI serving
- GPU profiling
- quantization
- networking
- eBPF
- storage
- queueing
- autoscaling
- model routing
- current AI infrastructure platforms

Because AI infrastructure changes quickly, verify tool APIs and deployment instructions against the official documentation before implementing them.
