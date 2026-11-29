# AI Infrastructure Roadmap: Complete Resource Library

**Companion to:** `AI Infrastructure Roadmap.md`  
**Roadmap window:** October 2026 to April 2027  
**Primary goal:** Become an SRE who can understand, benchmark, observe, stress-test, and improve production AI inference systems.

> This is a curated resource catalogue, not a requirement to consume every link. The roadmap's original sequence remains the priority: inference and serving, observability and SLOs, load and failure testing, GPU performance, then distributed systems for AI workloads. Use the additional resources as references when a project exposes a specific knowledge gap.

## How to use this library

- **Core** means start here. These resources directly support the roadmap's weekly work.
- **Deep dive** means use when you need more theory or implementation detail.
- **Reference** means keep bookmarked and consult while building or debugging.
- Prefer official documentation for commands and configuration. Prefer papers for system design and trade-offs. Prefer experiments for performance claims.
- Documentation changes quickly. Check the version and compatibility matrix before copying commands, especially for CUDA, vLLM, Kubernetes, GPU Operator, and serving engines.
- Do not try to read every book or paper in parallel. Read only what supports the current week's experiment.

---

# 0. Setup and baseline

## 0.1 LLM and transformer mental models

### Core

| Resource | Type | Why it is useful |
|---|---|---|
| [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g), Andrej Karpathy | Video | A compact mental model of LLMs, training, inference, and the surrounding ecosystem. |
| [Let's build GPT from scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY), Andrej Karpathy | Video + code | Understand the Transformer forward pass and autoregressive generation by implementing a small GPT. |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | Code | Small, readable GPT training implementation. Useful for connecting model internals to execution. |
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Paper | Read the architecture sections to understand self-attention, multi-head attention, and the Transformer block. |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) | Free course | Structured grounding in Transformers, tokenizers, datasets, fine-tuning, and inference. |

### Deep dive

| Resource | Type | Why it is useful |
|---|---|---|
| [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/@AndrejKarpathy) | Video channel | Longer treatment of the end-to-end LLM lifecycle. Find the current Deep Dive and Zero to Hero series here. |
| [Let's build the GPT tokenizer](https://www.youtube.com/@AndrejKarpathy) | Video | Understand byte-pair encoding, tokenization, and why token counts matter for inference cost and context capacity. |
| [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Article | Visual explanation of the Transformer architecture. |
| [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) | Article + code | A line-by-line implementation and explanation of the original Transformer. |
| [Dive into Deep Learning](https://d2l.ai/) | Online textbook | Neural-network and attention foundations with executable examples. |

## 0.2 Local model execution and GPU access

| Resource | Type | Use |
|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Runtime + code | Run quantized models locally, inspect GGUF, and understand CPU/GPU offload trade-offs. |
| [llama.cpp server documentation](https://github.com/ggml-org/llama.cpp/tree/master/examples/server) | Reference | Run its HTTP server and exercise an OpenAI-compatible API. |
| [Ollama](https://ollama.com/) | Runtime | Fast local smoke tests when you only need to see a model generate tokens. |
| [Ollama API documentation](https://docs.ollama.com/api) | Reference | Script model requests and measure basic request behavior. |
| [Google Colab](https://colab.research.google.com/) | Hosted notebooks | First GPU experiments without managing a machine. Availability and limits vary. |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Hosted notebooks | Alternative hosted GPU environment for small experiments. Check current accelerator quotas. |
| [RunPod documentation](https://docs.runpod.io/) | GPU rental | Rent GPU instances for controlled benchmarking. Set an hourly and monthly spending cap. |
| [Lambda Cloud documentation](https://docs.lambda.ai/) | GPU rental | Alternative GPU instances for longer experiments. |
| [Modal documentation](https://modal.com/docs) | GPU rental / serverless | Run GPU workloads and experiments without managing a persistent VM. |
| [NVIDIA System Management Interface](https://docs.nvidia.com/deploy/nvidia-smi/index.html) | Reference | Inspect GPU identity, utilization, memory, clocks, processes, and power. |
| [Docker Get Started](https://docs.docker.com/get-started/) | Tutorial | Build and run containers before putting inference behind Kubernetes. |
| [kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/) | Tutorial | Run Kubernetes locally for deployment and failure experiments. |

## 0.3 Environment checklist

- [Docker Engine / Docker Desktop](https://docs.docker.com/engine/)
- [Docker Compose](https://docs.docker.com/compose/)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/)
- [CUDA Toolkit downloads](https://developer.nvidia.com/cuda-downloads)
- [kubectl installation](https://kubernetes.io/docs/tasks/tools/)
- [kind](https://kind.sigs.k8s.io/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [Git](https://git-scm.com/doc)
- [GitHub Actions documentation](https://docs.github.com/actions) for reproducible CI checks, not as a new roadmap focus.

---

# 1. Inference fundamentals and first deployment

**Roadmap weeks:** 3 to 6  
**Target output:** A model served through vLLM, benchmarked under repeatable load, and compared with another engine.

## 1.1 Inference architecture and arithmetic

### Core

| Resource | Type | Focus |
|---|---|---|
| [Transformer Inference Arithmetic](https://kipp.ly/transformer-inference-arithmetic/) | Article | Estimate parameter memory, KV-cache memory, throughput, and hardware requirements. Work through the arithmetic yourself. |
| [Large Transformer Model Inference Optimization](https://lilianweng.github.io/posts/2023-01-10-inference-optimization/) | Article | Broad map of inference optimization techniques and their motivation. |
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Paper | Architecture foundation. Avoid reading it as an inference systems paper. |
| [PagedAttention paper](https://arxiv.org/abs/2309.06180) | Paper | Understand KV-cache fragmentation, paging, block management, and the design behind vLLM. |
| [Orca: A Distributed Serving System for Transformer-Based Generative Models](https://www.usenix.org/system/files/osdi22-yu.pdf) | Paper | Understand iteration-level scheduling and the origin of continuous batching in this line of work. |

### Deep dive: prefill, decode, and KV cache

- [Splitwise: Efficient Generative LLM Inference Using Phase Splitting](https://www.microsoft.com/en-us/research/publication/splitwise-efficient-generative-llm-inference-using-phase-splitting/) explains why prefill and decode can benefit from different hardware and separate resource pools.
- [Sarathi-Serve](https://arxiv.org/abs/2403.02310) studies chunked prefill and scheduling to balance throughput against latency.
- [DistServe](https://arxiv.org/abs/2401.09670) studies disaggregating prefill and decode to optimize goodput under latency SLOs.
- [Fast Inference from Transformers via Speculative Decoding](https://proceedings.mlr.press/v202/leviathan23a.html) introduces lossless speculative sampling.
- [Hugging Face generation strategies](https://huggingface.co/docs/transformers/generation_strategies) is a practical reference for decoding behavior and generation parameters.
- [Hugging Face KV cache documentation](https://huggingface.co/docs/transformers/kv_cache) explains cache types and memory behavior in Transformers.
- [Awesome Speculative Decoding](https://github.com/NeuraLiying/awesome-speculative-decoding) is a changing paper and implementation index. Use it after the foundational speculative decoding paper.
- [Awesome ML Systems](https://github.com/csarron/awesome-ml-systems) is a broad index for ML systems research and tools.

### Topics to be able to explain

- Prefill versus decode, and why their bottlenecks differ.
- Time to first token (TTFT), time per output token / inter-token latency (TPOT / ITL), end-to-end latency, and goodput.
- KV-cache size as a function of layers, KV heads, head dimension, sequence length, batch size, and element size.
- MHA versus MQA versus GQA and how KV-head count affects cache memory.
- Static batching versus continuous batching versus chunked prefill.
- Prefix caching, KV-cache reuse, cache eviction, and cache offload.
- Quantization, speculative decoding, tensor parallelism, and pipeline parallelism as separate optimization levers.

## 1.2 vLLM: primary serving engine

### Core

- [vLLM documentation](https://docs.vllm.ai/en/latest/) - start with Quickstart, User Guide, and Production Metrics.
- [vLLM GitHub repository](https://github.com/vllm-project/vllm) - source code, issues, releases, examples, and benchmarks.
- [vLLM production metrics](https://docs.vllm.ai/en/latest/usage/metrics/) - inspect the metrics exported by the server. If this route changes, search the docs for **Production Metrics**.
- [vLLM online serving](https://docs.vllm.ai/en/latest/serving/online_serving/) - serving setup and API behavior.
- [vLLM performance and tuning](https://docs.vllm.ai/en/latest/performance/) - performance-related configuration and guidance.
- [vLLM distributed serving](https://docs.vllm.ai/en/latest/serving/distributed_serving/) - multi-GPU and distributed execution concepts.

### Practical exercises

1. Serve a small model using the OpenAI-compatible API.
2. Record startup logs, GPU memory allocation, model load time, and available KV-cache capacity.
3. Inspect `/metrics` before and during load.
4. Change context length, maximum running sequences, batch limits, and GPU memory utilization one variable at a time.
5. Record the exact model revision, engine version, CUDA version, GPU model, command line, and workload used.

## 1.3 Compare serving engines

| Engine | Resources | When to study it |
|---|---|---|
| **SGLang** | [Documentation](https://sgl-project.github.io/), [GitHub](https://github.com/sgl-project/sglang) | First comparison engine. Study RadixAttention, prefix caching, scheduling, and serving performance. |
| **TensorRT-LLM** | [Documentation](https://nvidia.github.io/TensorRT-LLM/), [GitHub](https://github.com/NVIDIA/TensorRT-LLM) | Study NVIDIA-specific optimized inference, quantization, multi-GPU execution, and deployment trade-offs. |
| **Triton Inference Server** | [Documentation](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/), [GitHub](https://github.com/triton-inference-server/server) | Study model management, dynamic batching, metrics, and multi-framework serving. |
| **llama.cpp** | [GitHub](https://github.com/ggml-org/llama.cpp) | Useful CPU and edge-serving comparison, quantized formats, and heterogeneous offload. |
| **Hugging Face TGI** | [Documentation](https://huggingface.co/docs/text-generation-inference/index), [GitHub](https://github.com/huggingface/text-generation-inference) | Additional production serving implementation to inspect. |
| **Ray Serve LLM** | [LLM serving docs](https://docs.ray.io/en/latest/serve/llm/index.html) | Study orchestration, multi-node serving, model replicas, routing, and autoscaling. |

**Comparison rule:** Keep the model, model revision, hardware, prompt/output distribution, sampling parameters, concurrency or arrival rate, and measurement window consistent. Otherwise, the benchmark does not isolate the engine.

## 1.4 Benchmarking and performance measurement

### Core

- [GuideLLM](https://github.com/vllm-project/guidellm) and [GuideLLM documentation](https://vllm-project.github.io/guidellm/stable/) - profile LLM serving at specified request rates and concurrency levels.
- [vLLM benchmark scripts](https://github.com/vllm-project/vllm/tree/main/benchmarks) - use the benchmark utilities maintained with the serving engine.
- [NVIDIA GenAI-Perf](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/perf_benchmark/genai-perf-README.html) - measure TTFT, inter-token latency, throughput, and request behavior for generative inference.
- [k6 constant-arrival-rate executor](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) - model open-loop request arrival rates.
- [k6 open versus closed workload models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/) - understand coordinated omission and load-model differences.
- [oha](https://github.com/hatoo/oha) - simple HTTP load generation and latency reporting.
- [Locust documentation](https://docs.locust.io/) - script realistic user behavior and load patterns.

### Deep dive

- [wrk2](https://github.com/giltene/wrk2) - constant-throughput HTTP benchmarking and latency measurement.
- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram) - high-dynamic-range latency histograms.
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) - required reading for tail-latency reasoning.
- [Coordinated omission explained](https://www.scylladb.com/2021/04/22/on-coordinated-omission/) - understand a common latency-measurement failure mode.
- [MLPerf Inference](https://mlcommons.org/benchmarks/inference/) - learn how standardized inference benchmarking is structured.

### Benchmark record template

Record at least:

- Hardware: GPU model/count, CPU, RAM, storage, GPU interconnect if relevant.
- Software: OS, driver, CUDA, framework, engine, container image, model revision.
- Workload: arrival rate, concurrency, prompt-length distribution, output-length distribution, input dataset, streaming setting.
- Configuration: tensor parallel size, max model length, scheduler limits, KV-cache settings, quantization, batching settings.
- Results: request throughput, output tokens/s, TTFT p50/p95/p99, ITL p50/p95/p99, end-to-end latency, errors, GPU memory, GPU utilization.
- Reproducibility: exact command, timestamp, warm-up duration, measurement duration, raw output, and known caveats.

---

# 2. Observability and SLOs for inference

**Roadmap weeks:** 7 to 10  
**Target output:** Prometheus and Grafana dashboards, GPU telemetry, distributed traces, structured logs, SLIs/SLOs, and burn-rate alerts.

## 2.1 Metrics and dashboards

| Resource | Type | Use |
|---|---|---|
| [Prometheus documentation](https://prometheus.io/docs/introduction/overview/) | Official docs | Data model, scraping, PromQL, exporters, recording rules, and alerting. |
| [Prometheus getting started](https://prometheus.io/docs/prometheus/latest/getting_started/) | Tutorial | Bring up Prometheus and scrape an application. |
| [Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/) | Reference | Understand counters, gauges, histograms, and summaries. |
| [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) | Tutorial | Query time series and build useful panels. |
| [Prometheus histogram practices](https://prometheus.io/docs/practices/histograms/) | Guide | Use histograms for latency distributions and quantile estimation. |
| [Grafana documentation](https://grafana.com/docs/grafana/latest/) | Official docs | Dashboards, data sources, alerting, provisioning, and operations. |
| [Grafana dashboards](https://grafana.com/docs/grafana/latest/dashboards/) | Guide | Design panels and variables for operational investigation. |
| [Grafana alerting](https://grafana.com/docs/grafana/latest/alerting/) | Guide | Define alert rules, contact points, and notification policies. |
| [Prometheus Operator](https://prometheus-operator.dev/) | Project docs | Kubernetes-native management of Prometheus and related resources. |
| [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus) | Deployment | Reference stack for Kubernetes monitoring. |

### Dashboard panels for the inference service

- Request rate, success rate, and error rate.
- Running requests, waiting requests, queue depth, and queue wait time.
- TTFT and ITL/TPOT distributions, not just averages.
- Prompt tokens/s, output tokens/s, and total tokens/s.
- KV-cache usage, preemption, cache hit/reuse indicators where exposed.
- Model load time, worker restarts, request cancellations, and timeout counts.
- GPU utilization, memory use, power, temperature, and memory bandwidth where available.

## 2.2 GPU telemetry

- [NVIDIA DCGM documentation](https://docs.nvidia.com/datacenter/dcgm/latest/) - GPU management, diagnostics, health, and field identifiers.
- [NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) - export GPU telemetry in Prometheus format.
- [Install DCGM Exporter](https://docs.nvidia.com/datacenter/dcgm/latest/installation/install-dcgm-exporter.html) - deployment methods, version compatibility, Prometheus integration, and metric selection. The same documentation links to the full metrics reference.
- [NVIDIA SMI documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html) - quick inspection and troubleshooting.
- [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/) - Kubernetes components for operating NVIDIA GPUs.

**Important:** GPU utilization is not synonymous with useful work or efficiency. Correlate utilization with memory bandwidth, power, clocks, tensor-core activity where available, queueing, and actual tokens/s.

## 2.3 Distributed tracing and logs

| Resource | Type | Use |
|---|---|---|
| [OpenTelemetry documentation](https://opentelemetry.io/docs/) | Official docs | Learn traces, metrics, logs, context propagation, SDKs, and collectors. |
| [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/) | Language docs | Instrument a Python inference gateway or service. |
| [Manual Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/) | Tutorial | Create spans, metrics, and attributes manually. |
| [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) | Docs | Receive, process, and export telemetry independently of the application. |
| [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) | Reference | Use consistent span and metric names. |
| [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions/tree/main/docs/gen-ai) | Evolving spec | Inspect conventions for model calls, token usage, and AI operations. Check status before adopting because some conventions may still be developmental. |
| [Grafana Tempo](https://grafana.com/docs/tempo/latest/) | Trace backend | Store and query traces, then correlate traces with metrics and logs. |
| [Grafana Loki](https://grafana.com/docs/loki/latest/) | Log backend | Aggregate structured logs and query with LogQL. |
| [vLLM Prometheus and Grafana example](https://docs.vllm.ai/en/latest/examples/observability/prometheus_grafana/) | Example | Concrete integration reference for the inference server and metrics stack. |
| [vLLM OpenTelemetry example](https://docs.vllm.ai/en/latest/examples/observability/opentelemetry/) | Example | Practical reference for tracing vLLM-related operations. |
| [Jaeger](https://www.jaegertracing.io/docs/latest/) | Trace backend | Alternative open-source distributed tracing backend. |
| [Langfuse documentation](https://langfuse.com/docs) | LLM observability | Trace LLM application-level events, prompts, generations, and evaluations. |

### Trace one inference request

Instrument these boundaries separately where possible:

1. Client request arrival and gateway validation.
2. Authentication, routing, and admission control.
3. Queue wait and scheduler admission.
4. Model prefill.
5. Decode/generation, including streaming chunks where useful.
6. Response completion, cancellation, timeout, or error.

Do not indiscriminately log full prompts, completions, credentials, or user data. Define retention, redaction, sampling, and access controls before collecting sensitive payloads.

## 2.4 SRE, SLI, SLO, and alerting

### Core

- [Google Site Reliability Engineering book](https://sre.google/sre-book/table-of-contents/) - read Service Level Objectives, Monitoring Distributed Systems, Practical Alerting, Effective Troubleshooting, Managing Incidents, and Testing for Reliability.
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) - focus on Implementing SLOs, Monitoring, Alerting on SLOs, Incident Response, Postmortem Culture, Managing Load, and Identifying and Recovering from Overload.
- [Sloth](https://sloth.dev/) - generate Prometheus SLO rules and alerts from SLO definitions.
- [Pyrra](https://pyrra.dev/) - define and visualize SLOs with Prometheus-compatible tooling.
- [Implementing Service Level Objectives](https://www.oreilly.com/library/view/implementing-service-level/9781492076810/) by Alex Hidalgo - practical SLO design and operation.

### SLO exercises

- Define a request-success SLI and an availability SLO.
- Define a latency SLI for TTFT and decide whether it is measured at p95, p99, or as a fraction of requests under a threshold.
- Separate service availability from model quality and user-perceived usefulness.
- Define an error budget and a multi-window, multi-burn-rate alert policy.
- Test how retries, client disconnects, queue rejection, and streaming interruptions affect each SLI.
- Write an example SLO document and an alert runbook.

## 2.5 Observability books

- [Observability Engineering, 2nd Edition](https://www.oreilly.com/library/view/observability-engineering-2nd/9781098179915/) by Charity Majors, Liz Fong-Jones, and George Miranda. Newer edition with additional material on LLMs, performance, and open-source tooling.
- [Observability Engineering, 1st Edition](https://www.oreilly.com/library/view/observability-engineering/9781492076438/) for the original, shorter treatment.
- [Distributed Systems Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/) by Cindy Sridharan. Useful for instrumentation, tracing, and debugging distributed services.

---

# 3. Load, tail latency, and failure injection

**Roadmap weeks:** 11 to 14  
**Target output:** A reproducible failure-testing lab and Flagship Project 1.

## 3.1 Load testing and capacity limits

- [k6 documentation](https://grafana.com/docs/k6/latest/) - scenarios, arrival-rate executors, thresholds, and result analysis.
- [k6 open and closed models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/) - essential for realistic arrival-driven tests.
- [GuideLLM](https://github.com/vllm-project/guidellm) - LLM-specific request scheduling and performance testing.
- [NVIDIA GenAI-Perf](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/perf_benchmark/genai-perf-README.html) - token-aware performance benchmark tooling.
- [Locust](https://docs.locust.io/) - custom user and workload behavior.
- [oha](https://github.com/hatoo/oha) - command-line HTTP load generator.
- [wrk2](https://github.com/giltene/wrk2) - constant-throughput HTTP benchmarking.
- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram) - latency histograms with high dynamic range.
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) - understand why rare slow requests dominate large systems.

### Experiments

- Ramp request arrival rate until queue depth and latency become unstable.
- Run fixed-arrival-rate tests so the system cannot hide overload by slowing the client.
- Vary prompt length and output length independently.
- Compare short homogeneous requests with mixed-length traffic.
- Find the saturation knee and the maximum sustainable goodput under a latency SLO.
- Compare p50, p95, p99, and p99.9. Do not report only averages.

## 3.2 Kubernetes deployment and GPU scheduling

| Resource | Type | Use |
|---|---|---|
| [Kubernetes documentation](https://kubernetes.io/docs/home/) | Official docs | Core cluster, workload, networking, storage, and resource concepts. |
| [Kubernetes tasks](https://kubernetes.io/docs/tasks/) | Tutorials | Practical operational procedures. |
| [Configure Pods and Containers](https://kubernetes.io/docs/tasks/configure-pod-container/) | Guide | CPU/memory requests and limits, device assignment, probes, and security contexts. |
| [GPU scheduling](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/) | Guide | Understand GPU resource requests and device plugins. |
| [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) | Guide | Scale replicas based on resource or custom metrics. |
| [kind](https://kind.sigs.k8s.io/) | Local cluster | Run Kubernetes clusters using containers. |
| [Helm documentation](https://helm.sh/docs/) | Package manager | Package and configure repeatable Kubernetes deployments. |
| [Helm chart template guide](https://helm.sh/docs/chart_template_guide/) | Tutorial | Understand values, templates, and chart rendering. |
| [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/) | Operator | Deploy and manage GPU drivers, device plugins, and telemetry components in clusters. |
| [KServe](https://kserve.github.io/website/) | Model serving | Kubernetes-native model inference deployment and autoscaling. |
| [KEDA](https://keda.sh/docs/latest/) | Event-driven autoscaling | Scale workers from queue depth and external metrics. |
| [Ray Serve LLM](https://docs.ray.io/en/latest/serve/llm/index.html) | Serving framework | Understand distributed model replicas, routing, and multi-node deployments. |

## 3.3 Fault injection and chaos engineering

- [Chaos Mesh documentation](https://chaos-mesh.org/docs/) - inject pod, network, stress, I/O, and other faults in Kubernetes.
- [Chaos Mesh GitHub](https://github.com/chaos-mesh/chaos-mesh) - source, releases, and examples.
- [Toxiproxy](https://github.com/Shopify/toxiproxy) - simulate network conditions between services.
- [`tc-netem` manual](https://man7.org/linux/man-pages/man8/tc-netem.8.html) - Linux network delay, loss, duplication, and reordering.
- [LitmusChaos](https://litmuschaos.io/) - alternative Kubernetes chaos engineering platform.
- [Chaos Engineering: System Resiliency in Practice](https://www.oreilly.com/library/view/chaos-engineering/9781492043850/) by Casey Rosenthal and Nora Jones.
- [Principles of Chaos Engineering](https://principlesofchaos.org/) - principles and guardrails for responsible experiments.

### Failure scenarios to reproduce

| Failure | What to observe |
|---|---|
| KV-cache exhaustion / request preemption | Cache usage, preemption count, queue growth, TTFT, request failure rate. |
| GPU out-of-memory | Allocation failure, worker health, process restart behavior, request recovery. |
| Queue burst | Queue depth, admission control, queue wait, load shedding, recovery time. |
| Long request / head-of-line effects | Tail latency for short requests, scheduler fairness, per-request service time. |
| Pod killed mid-stream | Client-visible stream termination, retry behavior, duplicated work, time to recover. |
| Network delay and packet loss | Retries, timeouts, connection pool behavior, request tail latency. |
| Worker crash | In-flight request outcome, redelivery, worker replacement, capacity loss. |
| Node resource pressure | Eviction, throttling, readiness, rescheduling, GPU visibility. |

Only inject faults into systems you own or are explicitly authorized to test. Start with bounded blast radius, an abort condition, and a recovery procedure.

## 3.4 Flagship Project 1: expected reading and deliverables

Before packaging the project, use these references:

- [Google SRE postmortem guidance](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE Workbook: Postmortem Culture](https://sre.google/workbook/postmortem-culture/)
- [Google SRE Workbook: Managing Load](https://sre.google/workbook/managing-load/)
- [Google SRE Workbook: Identifying and Recovering from Overload](https://sre.google/workbook/overload/)
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
- [Mermaid documentation](https://mermaid.js.org/intro/) for architecture and sequence diagrams.
- [Excalidraw](https://excalidraw.com/) for architecture diagrams.
- [GitHub Actions](https://docs.github.com/actions) for automated tests and deployment checks.

**Project release checklist:**

- Reproducible deployment with pinned versions and explicit hardware requirements.
- Architecture diagram and request lifecycle explanation.
- Workload generator and documented workload profiles.
- Benchmark methodology, raw measurements, result tables, and charts.
- Prometheus scrape configuration and exported Grafana dashboards.
- SLI/SLO definitions and alert rules.
- At least four failure reports, each with symptoms, detection, timeline, root cause, mitigation, and follow-up actions.
- Runbook for common failures.
- Short demo and a long-form technical article.

---

# 4. GPU performance and kernel engineering

**Roadmap weeks:** 15 to 19  
**Target output:** A profiled and optimized CUDA/Triton kernel with reproducible benchmarks and a technical write-up.

## 4.1 GPU architecture and CUDA foundations

### Core

- [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) - execution model, thread hierarchy, memory hierarchy, synchronization, asynchronous execution, and multi-GPU programming.
- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/) - detailed CUDA C++ reference.
- [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) - memory coalescing, occupancy, transfers, and optimization methodology.
- [Programming Massively Parallel Processors](https://www.elsevier.com/books/programming-massively-parallel-processors/kirk/978-0-323-91231-0) by David Kirk, Wen-mei Hwu, and Izzat El Hajj. Use the first six chapters for the initial architecture and programming model.
- [Stanford CS149 Parallel Computing](https://gfxcourses.stanford.edu/cs149/fall25/lecture/) - lectures and readings on parallelism, locality, scheduling, GPU architecture, and DNN execution.
- [CMU 15-418/15-618 Parallel Computer Architecture and Programming](https://www.cs.cmu.edu/~418/) - parallel architecture, performance trade-offs, memory hierarchy, and programming assignments. The public course materials may vary by semester.

### Deep dive

- [NVIDIA Accelerated Computing Hub](https://developer.nvidia.com/accelerated-computing-hub) - curated GPU programming tutorials and learning resources.
- [NVIDIA Deep Learning Institute](https://www.nvidia.com/en-in/training/) - instructor-led and self-paced accelerated computing training. Some courses require payment or access to a lab.
- [CUDA Samples](https://github.com/NVIDIA/cuda-samples) - practical CUDA examples.
- [CUDA C++ Best Practices Guide contents](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/contents.html) - targeted reading for memory and execution optimization.

## 4.2 Profiling and debugging

| Resource | Use |
|---|---|
| [Nsight Systems](https://developer.nvidia.com/nsight-systems) | System-wide timeline: CPU, GPU, CUDA API, synchronization, and communication. |
| [Nsight Systems User Guide](https://docs.nvidia.com/nsight-systems/) | Detailed workflow and command-line reference. |
| [Nsight Compute](https://developer.nvidia.com/nsight-compute) | Kernel-level profiling and hardware performance counters. |
| [Nsight Compute User Guide](https://docs.nvidia.com/nsight-compute/NsightCompute/index.html) | Profiling reports, metrics, and analysis workflow. |
| [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) | Detect memory access errors, shared-memory hazards, uninitialized reads, and synchronization errors. |
| [PyTorch Profiler](https://docs.pytorch.org/tutorials/beginner/profiler.html) | Attribute CPU and CUDA time and memory to PyTorch operations. |
| [PyTorch profiler recipe](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html) | Hands-on profiling, traces, and memory analysis. |
| [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/index.html) | Quick GPU process, memory, utilization, and power inspection. |

**Profiling workflow:** establish a correct baseline, capture a system timeline, identify the expensive kernel or transfer, profile that kernel, form one hypothesis, change one variable, rerun correctness tests, and benchmark repeatedly. Do not optimize from utilization percentages alone.

## 4.3 Triton and custom kernels

### Core

- [Triton language documentation](https://triton-lang.org/main/index.html) - programming model and API.
- [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/) - vector addition, fused softmax, matrix multiplication, dropout, layer norm, and attention.
- [Triton GitHub repository](https://github.com/triton-lang/triton) - source, examples, and releases.
- [GPU MODE lecture materials](https://github.com/gpu-mode/lectures) - notebooks, slides, and exercises on CUDA, profiling, quantization, reductions, and kernels.
- [GPU MODE YouTube channel](https://www.youtube.com/@GPUMODE) - recorded lectures and technical walkthroughs.
- [GPU MODE community](https://github.com/gpu-mode) - kernel challenges, leaderboards, reference kernels, and resources.

### Advanced kernel libraries and papers

- [FlashAttention paper](https://arxiv.org/abs/2205.14135) - exact attention with IO-aware tiling.
- [FlashAttention GitHub](https://github.com/Dao-AILab/flash-attention) - implementation and benchmarks.
- [FlashAttention-2 paper](https://arxiv.org/abs/2307.08691) - work partitioning and improved parallelism.
- [FlashAttention-3 paper](https://arxiv.org/abs/2407.08608) - attention optimization for newer GPU architectures.
- [CUTLASS](https://github.com/NVIDIA/cutlass) - CUDA templates and abstractions for high-performance GEMM and related kernels.
- [CUTLASS documentation](https://docs.nvidia.com/cutlass/latest/) - programming guides, examples, and API references.
- [FlashInfer documentation](https://docs.flashinfer.ai/) - attention and KV-cache kernels used in LLM serving contexts.
- [Simon Boehm: How to Optimize a CUDA Matmul Kernel](https://siboehm.com/articles/22/CUDA-MMM) - practical optimization progression from a simple matmul.
- [Karpathy's llm.c](https://github.com/karpathy/llm.c) - minimal LLM training implementation in C/CUDA.

### Exercises

1. Implement vector add, reduction, softmax, and matrix multiplication.
2. Profile a naive softmax and compare it with a fused Triton version.
3. Measure memory throughput, occupancy, register pressure, and launch overhead.
4. Compare your custom kernel with PyTorch and explain the difference.
5. Re-run with multiple input sizes. Do not report only the single size where your kernel wins.

## 4.4 GPU memory and reliability

- [CUDA memory hierarchy](https://docs.nvidia.com/cuda/cuda-programming-guide/) - global, shared, local, constant, and register memory.
- [CUDA Best Practices: memory optimizations](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) - coalescing, shared memory, host/device transfers, and occupancy.
- [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) - correctness checks for memory and synchronization.
- [PyTorch CUDA semantics](https://docs.pytorch.org/docs/stable/notes/cuda.html) - streams, asynchronous execution, and CUDA behavior in PyTorch.
- [PyTorch CUDA memory management](https://docs.pytorch.org/docs/stable/notes/cuda.html#memory-management) - allocator and memory behavior.
- [PyTorch memory snapshot tools](https://docs.pytorch.org/docs/stable/torch_cuda_memory.html) - inspect allocations and memory snapshots.

Investigate separately: real capacity exhaustion, allocator fragmentation, retained references, memory leaks across requests, CPU-GPU transfer bottlenecks, and small-batch underutilization.

---

# 5. Distributed systems for AI workloads

**Roadmap weeks:** 20 to 24  
**Target output:** A queue-based inference gateway and worker system with retries, backpressure, idempotency, load shedding, and crash recovery.

## 5.1 Distributed systems foundations

### Core

- [MIT 6.5840 Distributed Systems](https://pdos.lcs.mit.edu/6.824/) - lectures, papers, and programming labs covering fault tolerance, replication, and consistency.
- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann - the primary book for storage, replication, partitioning, transactions, and stream processing.
- [Raft paper](https://raft.github.io/raft.pdf) - understand leader election, log replication, and safety.
- [Raft visualization](https://raft.github.io/) - interactive intuition for consensus.
- [Fly.io Gossip Glomers](https://fly.io/dist-sys/) - practical distributed systems challenges using message passing.
- [Jepsen](https://jepsen.io/) - real-world analyses of distributed databases and consistency claims.

### Supporting references

- [MIT 6.5840 labs](https://pdos.csail.mit.edu/6.824/labs/lab-mr.html) - MapReduce, Raft, and sharded storage exercises. Follow the semester's current lab index for the complete sequence.
- [Database Internals](https://www.oreilly.com/library/view/database-internals/9781492040330/) by Alex Petrov - storage engines, B-trees, LSM trees, and distributed systems internals.
- [The Raft consensus algorithm](https://raft.github.io/) - paper, reference implementations, and related materials.
- [Jepsen analyses](https://jepsen.io/analyses) - read how failure injection and histories reveal consistency bugs.
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) - connect distributed latency behavior to inference SLOs.

### Concepts to master

- Replication, quorum, leader election, consistency, and failure detectors.
- Idempotency keys and deduplication.
- At-most-once, at-least-once, and effectively-once processing.
- Why exactly-once claims require precise boundaries and assumptions.
- Backpressure, admission control, queue limits, and load shedding.
- Retry budgets, exponential backoff, jitter, deadlines, and retry storms.
- Poison messages, dead-letter queues, replay, and consumer lag.
- Split-brain, partial failure, cascading failure, and recovery.

## 5.2 Async Rust and networking

| Resource | Type | Use |
|---|---|---|
| [The Rust Programming Language](https://doc.rust-lang.org/book/) | Book | Core ownership, borrowing, types, concurrency, and error handling. |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | Tutorial | Short runnable examples. |
| [Rustlings](https://github.com/rust-lang/rustlings) | Exercises | Practice the language through small tasks. |
| [Rust Async Book](https://rust-lang.github.io/async-book/) | Book | Futures, async/await, executors, and async runtime concepts. |
| [Tokio tutorial](https://tokio.rs/tokio/tutorial) | Tutorial | Async tasks, TCP, framing, channels, shared state, and graceful shutdown. |
| [Tokio documentation](https://docs.rs/tokio/latest/tokio/) | Reference | Runtime, synchronization, networking, and task APIs. |
| [Axum documentation](https://docs.rs/axum/latest/axum/) | Reference | Build an HTTP gateway in Rust. |
| [Tonic](https://github.com/hyperium/tonic) | gRPC framework | Implement service-to-service RPC in Rust. |
| [Tracing](https://docs.rs/tracing/latest/tracing/) | Instrumentation | Structured spans and events for async services. |
| [Tracing subscriber](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/) | Instrumentation | Configure formatting, filtering, and output layers. |
| [Jon Gjengset YouTube](https://www.youtube.com/@jonhoo) | Video | Deep Rust explanations, async Rust, and systems programming. |
| [Rust for Rustaceans](https://rust-for-rustaceans.com/) | Book | Advanced Rust patterns and library design. |

## 5.3 Queues and messaging systems

Choose **one** queue first. Do not build the project around three brokers at once.

| System | Resources | What to study |
|---|---|---|
| **NATS JetStream** | [Documentation](https://docs.nats.io/), [JetStream concepts](https://docs.nats.io/concepts/jetstream), [JetStream deep dive](https://docs.nats.io/learn/jetstream/) | Streams, durable consumers, acknowledgments, redelivery, retention, and replication. Good starting choice for a compact project. |
| **Apache Kafka** | [Documentation](https://kafka.apache.org/documentation/), [Design](https://kafka.apache.org/documentation/#design) | Partitions, ordering, consumer groups, offsets, replication, idempotent producers, and delivery semantics. |
| **Redis Streams** | [Redis Streams documentation](https://redis.io/docs/latest/develop/data-types/streams/) | Consumer groups, pending entries, acknowledgments, claiming, and replay. |
| **RabbitMQ** | [Documentation](https://www.rabbitmq.com/docs) | Exchanges, queues, routing, acknowledgments, prefetch, dead lettering, and publisher confirms. |

### Related serving/orchestration systems

- [Ray Serve LLM](https://docs.ray.io/en/latest/serve/llm/index.html) - compare your own gateway with a production-oriented distributed serving abstraction.
- [Ray Serve LLM architecture](https://docs.ray.io/en/latest/serve/llm/architecture/overview.html) - study replicas, routing, parallelism, and disaggregated serving.
- [NVIDIA Dynamo](https://docs.nvidia.com/dynamo/latest/) - advanced distributed inference runtime with routing, KV-cache management, and disaggregated serving. Treat it as a system to study after your own gateway works.
- [llm-d project](https://github.com/llm-d/llm-d) and [vLLM integration guide](https://docs.vllm.ai/en/latest/deployment/integrations/llm-d/) - Kubernetes-native distributed inference, KV-aware routing, disaggregated serving, and autoscaling. Study this after you understand the single-server and gateway model.
- [LMCache](https://docs.lmcache.ai/) - KV-cache management and reuse across inference workloads.
- [Mooncake](https://kvcache-ai.github.io/Mooncake/) - KV-cache-centric disaggregated serving architecture and store.
- [vLLM disaggregated prefill](https://docs.vllm.ai/en/latest/features/disagg_prefill/) - study the KV transfer abstractions and prefill/decode separation. This area can be experimental and version-sensitive.
- [KServe](https://kserve.github.io/website/) - Kubernetes model-serving and deployment abstractions.

## 5.4 Rust performance and distributed systems crates

| Crate / tool | Link | Use |
|---|---|---|
| `tokio` | [docs.rs](https://docs.rs/tokio/latest/tokio/) | Async runtime and networking. |
| `axum` | [docs.rs](https://docs.rs/axum/latest/axum/) | HTTP gateway. |
| `tonic` | [GitHub](https://github.com/hyperium/tonic) | gRPC transport. |
| `tracing` | [docs.rs](https://docs.rs/tracing/latest/tracing/) | Structured instrumentation. |
| `hdrhistogram` | [docs.rs](https://docs.rs/hdrhistogram/latest/hdrhistogram/) | Latency histograms. |
| `criterion` | [docs.rs](https://docs.rs/criterion/latest/criterion/) | Statistical microbenchmarking. |
| `openraft` | [Documentation](https://docs.rs/openraft/latest/openraft/) | Raft implementation and API reference. |
| `tower` | [docs.rs](https://docs.rs/tower/latest/tower/) | Middleware, services, timeouts, rate limiting, and load shedding patterns. |
| `governor` | [docs.rs](https://docs.rs/governor/latest/governor/) | Rate limiting implementation reference. |
| `clap` | [docs.rs](https://docs.rs/clap/latest/clap/) | CLI for experiment tooling. |
| `serde` | [Website](https://serde.rs/) | Serialization and data model handling. |

---

# 6. Parallel track: Rust, Linux, and systems performance

**Roadmap allocation:** About 1.5 hours per week throughout the plan.

## 6.1 Rust learning path

- [The Rust Book](https://doc.rust-lang.org/book/) - primary language reference.
- [Rustlings](https://github.com/rust-lang/rustlings) - exercises for ownership, borrowing, enums, traits, and error handling.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - concise example-based reference.
- [Rust Async Book](https://rust-lang.github.io/async-book/) - asynchronous programming concepts.
- [Tokio tutorial](https://tokio.rs/tokio/tutorial) - applied async systems programming.
- [Jon Gjengset](https://www.youtube.com/@jonhoo) - advanced Rust walkthroughs.
- [Rust for Rustaceans](https://rust-for-rustaceans.com/) - advanced language and API design.

Use Rust 2024 edition for new projects where the toolchain supports it. Pin toolchain and dependency versions for reproducible benchmarks.

## 6.2 Linux performance and debugging

- [Brendan Gregg's Systems Performance site](https://www.brendangregg.com/) - Linux performance methodologies, tools, and case studies.
- [Systems Performance, 2nd Edition](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) - operating systems, CPU, memory, filesystems, networking, benchmarking, perf, ftrace, and BPF.
- [BPF Performance Tools](https://www.brendangregg.com/bpf-performance-tools-book.html) - advanced performance analysis with BPF tools.
- [Linux perf wiki](https://perf.wiki.kernel.org/index.php/Main_Page) - CPU profiling and performance counters.
- [bpftrace documentation](https://bpftrace.org/docs/) - high-level tracing language for Linux eBPF.
- [bpftrace tools](https://github.com/bpftrace/bpftrace) - examples and implementation.
- [BCC documentation](https://github.com/iovisor/bcc) - eBPF-based tracing tools and examples.
- [eBPF documentation](https://docs.ebpf.io/) - maps, programs, helpers, verifier, and ecosystem.
- [Linux kernel BPF documentation](https://docs.kernel.org/bpf/) - authoritative kernel-level BPF documentation.
- [Brendan Gregg Linux performance tools](https://www.brendangregg.com/linuxperf.html) - choose tools based on the performance question.
- [USE Method](https://www.brendangregg.com/usemethod.html) - systematically inspect utilization, saturation, and errors for every resource.

## 6.3 Storage and write-ahead log track

- [Database Internals](https://www.oreilly.com/library/view/database-internals/9781492040330/) - storage engines, log-structured storage, B-trees, and replication.
- [Designing Data-Intensive Applications](https://dataintensive.net/) - replication, consistency, partitioning, and data systems.
- [The Log-Structured Merge-Tree paper](https://www.cs.umb.edu/~poneil/lsmtree.pdf) - foundational LSM-tree design.
- [SQLite architecture documentation](https://www.sqlite.org/arch.html) - practical database internals and file-format behavior.
- [Rust `fsync` documentation](https://doc.rust-lang.org/std/fs/struct.File.html#method.sync_all) - understand the durability boundary exposed by the standard library.
- [Linux `fsync(2)` manual](https://man7.org/linux/man-pages/man2/fsync.2.html) - filesystem synchronization semantics.

### Experiments for the WAL engine

- Kill the process between append, flush, and metadata update.
- Test partial final records and corrupted checksums.
- Verify recovery after process crash and after machine-level crash assumptions.
- Compare buffered writes, `sync_data`, and `sync_all` behavior.
- Benchmark sequential writes, random reads, compaction, and recovery time.
- State precisely what durability guarantees your implementation does and does not provide.

---

# 7. Research paper reading list

Read the first six papers in the roadmap's sequence. The additional papers below extend the systems perspective. Prioritize understanding the problem, assumptions, architecture, scheduling policy, and evaluation methodology over memorizing every implementation detail.

## 7.1 Roadmap's core paper sequence

| Order | Paper | Why it matters |
|---:|---|---|
| 1 | [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) | Tail latency and large-scale service behavior. |
| 2 | [Orca](https://www.usenix.org/system/files/osdi22-yu.pdf) | Iteration-level scheduling and generative model serving. |
| 3 | [PagedAttention](https://arxiv.org/abs/2309.06180) | KV-cache memory management and high-throughput serving. |
| 4 | [FlashAttention](https://arxiv.org/abs/2205.14135) | IO-aware exact attention and GPU memory hierarchy. |
| 5 | [Raft](https://raft.github.io/raft.pdf) | Understandable consensus and replicated logs. |
| 6 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Transformer architecture foundation. |

## 7.2 Additional LLM serving papers

| Paper | Link | Topic |
|---|---|---|
| FastServe (NSDI 2026) | [USENIX paper page](https://www.usenix.org/conference/nsdi26/presentation/wu-bingyang) | Iteration-level preemptive scheduling, head-of-line blocking, and GPU/host memory state management. |
| Splitwise | [Microsoft Research](https://www.microsoft.com/en-us/research/publication/splitwise-efficient-generative-llm-inference-using-phase-splitting/) | Separate prefill and decode resources. |
| DistServe | [arXiv](https://arxiv.org/abs/2401.09670) | Disaggregated prefill/decode and goodput under SLOs. |
| Sarathi-Serve | [arXiv](https://arxiv.org/abs/2403.02310) | Chunked prefill and throughput/latency trade-offs. |
| Speculative Decoding | [PMLR](https://proceedings.mlr.press/v202/leviathan23a.html) | Exact acceleration by drafting and verification. |
| FlashAttention-2 | [arXiv](https://arxiv.org/abs/2307.08691) | Work partitioning and parallelism for attention. |
| FlashAttention-3 | [arXiv](https://arxiv.org/abs/2407.08608) | GPU-specific attention optimization. |
| FastServe (NSDI 2026) | [USENIX paper page](https://www.usenix.org/conference/nsdi26/presentation/wu-bingyang) | Iteration-level preemptive scheduling and GPU/host memory state management. |
| Llumnix (OSDI 2024) | [USENIX paper page](https://www.usenix.org/conference/osdi24/presentation/sun-biao) | Dynamic request rescheduling across LLM-serving instances. |
| InfiniGen (OSDI 2024) | [USENIX paper page](https://www.usenix.org/conference/osdi24/presentation/lee) | Dynamic KV-cache management and selective prefetching. |
| ServerlessLLM (OSDI 2024) | [USENIX paper page](https://www.usenix.org/conference/osdi24/presentation/fu) | Low-latency model loading, checkpoint locality, and live migration. |
| Efficient LLM Scheduling by Learning to Rank (NeurIPS 2024) | [NeurIPS paper page](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6c8985579293e0209bdaa4f21bb1d237-Abstract-Conference.html) | Output-length-aware request scheduling. |
| Efficient Memory Management with PagedAttention | [arXiv](https://arxiv.org/abs/2309.06180) | KV memory layout and serving throughput. |

## 7.3 Systems papers worth knowing

- [The Google File System](https://research.google/pubs/the-google-file-system/) - distributed storage and failure handling.
- [MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) - distributed data processing abstraction.
- [Bigtable: A Distributed Storage System for Structured Data](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/) - distributed storage design.
- [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) - availability, partitioning, and eventual consistency.
- [In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/raft.pdf) - replicated state machine consensus.
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) - latency amplification in distributed systems.

---

# 8. Bookshelf

Do not treat this as a book-completion checklist. Select chapters that match the phase you are currently executing.

| Priority | Book | Best use in this roadmap |
|---|---|---|
| Essential | [Designing Data-Intensive Applications](https://dataintensive.net/) - Martin Kleppmann | Distributed data systems, replication, consistency, partitioning, and streams. |
| Essential | [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) - Google | SLOs, monitoring, alerting, overload, incident response, and reliability practices. Free online. |
| Essential | [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) - Google | Practical SLOs, alerting, postmortems, and managing load. Free online. |
| Essential | [Systems Performance, 2nd Edition](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) - Brendan Gregg | Linux performance methodology, CPU, memory, I/O, networking, perf, and BPF. |
| High | [Observability Engineering, 2nd Edition](https://www.oreilly.com/library/view/observability-engineering-2nd/9781098179915/) - Majors, Fong-Jones, Miranda | Instrumentation, observability practice, SLOs, performance, and current tooling. |
| High | [Programming Massively Parallel Processors](https://www.elsevier.com/books/programming-massively-parallel-processors/kirk/978-0-323-91231-0) - Kirk, Hwu, El Hajj | GPU architecture and CUDA programming. |
| High | [Database Internals](https://www.oreilly.com/library/view/database-internals/9781492040330/) - Alex Petrov | WAL, storage engines, replication, and database internals. |
| High | [Chaos Engineering](https://www.oreilly.com/library/view/chaos-engineering/9781492043850/) - Rosenthal and Jones | Controlled fault injection and resilience experimentation. |
| Medium | [Implementing Service Level Objectives](https://www.oreilly.com/library/view/implementing-service-level/9781492076810/) - Alex Hidalgo | SLO design and implementation detail. |
| Medium | [Rust for Rustaceans](https://rust-for-rustaceans.com/) - Jon Gjengset | Advanced Rust and API design. |
| Medium | [BPF Performance Tools](https://www.brendangregg.com/bpf-performance-tools-book.html) - Brendan Gregg | eBPF-based performance analysis. |
| Medium | [Distributed Systems Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/) - Cindy Sridharan | Tracing and debugging distributed systems. |

---

# 9. Useful reference libraries and communities

Use these as discovery tools, not as substitutes for understanding the core stack.

- [GPU MODE](https://github.com/gpu-mode) - GPU kernel lectures, challenges, benchmarks, and community resources.
- [Awesome ML Systems](https://github.com/csarron/awesome-ml-systems) - curated ML systems resource list.
- [The Systems Readings](https://github.com/zer0n/awesome-systems) - systems research reading links.
- [Papers We Love](https://paperswelove.org/) - distributed systems and computer science paper discussions.
- [USENIX](https://www.usenix.org/publications) - OSDI, NSDI, ATC, and other systems conference papers.
- [ACM Digital Library](https://dl.acm.org/) - systems and architecture research papers.
- [arXiv](https://arxiv.org/) - current research preprints. Verify publication status and evaluate methodology critically.
- [Hugging Face Papers](https://huggingface.co/papers) - daily paper discovery for machine learning.
- [MLSys Conference](https://mlsys.org/) - machine learning systems research.
- [NVIDIA Developer Blog](https://developer.nvidia.com/blog/) - GPU, CUDA, inference, and systems engineering posts.
- [vLLM blog](https://blog.vllm.ai/) - serving engine changes and performance work.
- [SGLang blog](https://lmsys.org/blog/) - serving and language-model systems research from LMSYS.
- [Brendan Gregg's blog](https://www.brendangregg.com/blog/) - systems performance and Linux observability.
- [Tokio blog](https://tokio.rs/blog) - asynchronous Rust runtime updates and technical explanations.

---

# 10. Phase-by-phase resource selection

This section reduces the library to the resources to actually open during each phase.

## Phase 0: Weeks 1 to 2

1. [Karpathy: Intro to LLMs](https://www.youtube.com/watch?v=zjkBMFhNj_g)
2. [Docker Get Started](https://docs.docker.com/get-started/)
3. [kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)
4. [llama.cpp](https://github.com/ggml-org/llama.cpp) or [Ollama](https://ollama.com/)
5. [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/index.html)
6. [Transformer Inference Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
7. [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) as a backup when the architecture is unclear.

## Phase 1: Weeks 3 to 6

1. [Transformer Inference Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
2. [Lilian Weng: Inference Optimization](https://lilianweng.github.io/posts/2023-01-10-inference-optimization/)
3. [PagedAttention](https://arxiv.org/abs/2309.06180)
4. [Orca](https://www.usenix.org/system/files/osdi22-yu.pdf)
5. [vLLM docs](https://docs.vllm.ai/en/latest/)
6. [GuideLLM](https://github.com/vllm-project/guidellm)
7. [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
8. [SGLang docs](https://sgl-project.github.io/)
9. Optional comparison: [TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/) or [Triton Inference Server](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/).

## Phase 2: Weeks 7 to 10

1. [Prometheus getting started](https://prometheus.io/docs/prometheus/latest/getting_started/)
2. [Grafana docs](https://grafana.com/docs/grafana/latest/)
3. [vLLM production metrics](https://docs.vllm.ai/en/latest/usage/metrics/) and [Prometheus/Grafana example](https://docs.vllm.ai/en/latest/examples/observability/prometheus_grafana/)
4. [DCGM docs](https://docs.nvidia.com/datacenter/dcgm/latest/) and [DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter)
5. [OpenTelemetry docs](https://opentelemetry.io/docs/)
6. [Tempo](https://grafana.com/docs/tempo/latest/) and [Loki](https://grafana.com/docs/loki/latest/)
7. [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
8. [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
9. [Sloth](https://sloth.dev/) or [Pyrra](https://pyrra.dev/), choose one.

## Phase 3: Weeks 11 to 14

1. [k6](https://grafana.com/docs/k6/latest/) with open-model arrival rates.
2. [GuideLLM](https://vllm-project.github.io/guidellm/stable/)
3. [Kubernetes docs](https://kubernetes.io/docs/home/) and [Helm](https://helm.sh/docs/)
4. [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/)
5. [Toxiproxy](https://github.com/Shopify/toxiproxy) or [Chaos Mesh](https://chaos-mesh.org/docs/)
6. [`tc-netem`](https://man7.org/linux/man-pages/man8/tc-netem.8.html)
7. [Google SRE postmortem guidance](https://sre.google/sre-book/postmortem-culture/)

## Phase 4: Weeks 15 to 19

1. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)
2. [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
3. [GPU MODE lectures](https://github.com/gpu-mode/lectures)
4. [Nsight Systems](https://developer.nvidia.com/nsight-systems)
5. [Nsight Compute](https://developer.nvidia.com/nsight-compute)
6. [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/)
7. [FlashAttention](https://arxiv.org/abs/2205.14135)
8. [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html)
9. [PyTorch Profiler](https://docs.pytorch.org/tutorials/beginner/profiler.html)

## Phase 5: Weeks 20 to 24

1. [MIT 6.5840](https://pdos.csail.mit.edu/6.824/)
2. [Designing Data-Intensive Applications](https://dataintensive.net/)
3. [Raft paper](https://raft.github.io/raft.pdf)
4. [Fly.io Gossip Glomers](https://fly.io/dist-sys/)
5. [Jepsen analyses](https://jepsen.io/analyses)
6. [Tokio tutorial](https://tokio.rs/tokio/tutorial)
7. [Axum](https://docs.rs/axum/latest/axum/), [Tonic](https://github.com/hyperium/tonic), and [Tracing](https://docs.rs/tracing/latest/tracing/)
8. One queue: [NATS JetStream](https://docs.nats.io/learn/jetstream/), [Kafka](https://kafka.apache.org/documentation/), or [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/).
9. Compare your result with [Ray Serve LLM](https://docs.ray.io/en/latest/serve/llm/index.html) and optionally [NVIDIA Dynamo](https://docs.nvidia.com/dynamo/latest/).

## Phase 6: Weeks 25 to 26

1. [Google SRE postmortem guidance](https://sre.google/sre-book/postmortem-culture/)
2. [Mermaid](https://mermaid.js.org/intro/) or [Excalidraw](https://excalidraw.com/) for diagrams.
3. [GitHub Actions](https://docs.github.com/actions) for reproducibility checks.
4. Publish the benchmark methodology, failure investigations, runbook, architecture, and limitations alongside the code.

---

# 11. What not to study yet

The following topics may be relevant to AI infrastructure eventually, but they are not prerequisites for this 26-week plan. Add them only after the core serving project is complete or when a concrete experiment requires them.

- Model training at scale, distributed training, and training schedulers.
- Deep learning theory beyond what is required to understand inference execution.
- Fine-tuning, RLHF, reward models, and alignment pipelines.
- Full RAG application development and vector database selection.
- Agent frameworks and autonomous-agent orchestration.
- Every inference engine and every message broker.
- Advanced multi-node GPU collectives before single-node profiling is understood.
- Kubernetes service mesh, platform engineering, and broad cloud certification tracks.

Potential later extensions include multi-LoRA serving, speculative decoding, quantization, prefix/KV caching, prefill-decode disaggregation, model routing, and inference cost optimization. These are extensions, not reasons to delay the first deployed and observable inference service.

---

# 12. Rules for maintaining this resource library

1. **Build first.** Read only enough to unblock the current experiment.
2. **Do not collect bookmarks as a proxy for progress.** A working benchmark or diagnosed failure is evidence; an unread list is not.
3. **Record versions.** Pin engine, model, CUDA, driver, framework, and container versions in every experiment.
4. **Keep raw data.** Store benchmark outputs, Prometheus snapshots where practical, profiler traces, logs, and exact commands.
5. **Separate evidence from interpretation.** A metric is a measurement; your explanation of why it changed is a hypothesis until tested.
6. **Change one variable at a time.** Otherwise, you will not know what caused the result.
7. **Publish failures as well as wins.** Include mistakes, configuration errors, limitations, and negative results.
8. **Control GPU spending.** Set a cap, shut down rented instances, and do not leave GPU workers running unattended.
9. **Check compatibility.** A command from a tutorial may not work with a different engine, driver, CUDA, or Kubernetes version.
10. **Tie every topic to operations.** Ask: what can fail, how will I detect it, what is the user impact, and how does the system recover?

---

# 13. Original roadmap links retained

These links were already present in the source roadmap and are retained here for convenience:

- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Docker](https://docs.docker.com)
- [kind](https://kind.sigs.k8s.io)
- [vLLM](https://docs.vllm.ai)
- [GuideLLM](https://github.com/vllm-project/guidellm)
- [SGLang](https://github.com/sgl-project/sglang)
- [TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/)
- [Triton Inference Server](https://docs.nvidia.com/deeplearning/triton-inference-server/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)
- [DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter)
- [NVIDIA DCGM](https://docs.nvidia.com/datacenter/dcgm/latest/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [Grafana Tempo](https://grafana.com/docs/tempo/latest/)
- [Grafana Loki](https://grafana.com/docs/loki/latest/)
- [Langfuse](https://langfuse.com/docs)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [Sloth](https://github.com/slok/sloth)
- [Pyrra](https://github.com/pyrra-dev/pyrra)
- [k6](https://grafana.com/docs/k6/latest/)
- [oha](https://github.com/hatoo/oha)
- [Locust](https://docs.locust.io)
- [Kubernetes](https://kubernetes.io/docs/home/)
- [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/)
- [KServe](https://kserve.github.io/website/)
- [KEDA](https://keda.sh)
- [Chaos Mesh](https://chaos-mesh.org)
- [Toxiproxy](https://github.com/Shopify/toxiproxy)
- [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
- [Nsight Systems](https://developer.nvidia.com/nsight-systems)
- [Nsight Compute](https://developer.nvidia.com/nsight-compute)
- [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html)
- [CUTLASS](https://github.com/NVIDIA/cutlass)
- [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/)
- [MIT 6.5840](https://pdos.csail.mit.edu/6.824/)
- [Raft](https://raft.github.io/raft.pdf)
- [Fly.io Gossip Glomers](https://fly.io/dist-sys/)
- [Jepsen](https://jepsen.io)
- [Tokio](https://tokio.rs/tokio/tutorial)
- [Axum](https://docs.rs/axum)
- [Tonic](https://github.com/hyperium/tonic)
- [NATS](https://docs.nats.io)
- [Kafka](https://kafka.apache.org/documentation/)
- [Ray Serve](https://docs.ray.io/en/latest/serve/index.html)
- [Rust Book](https://doc.rust-lang.org/book/)
- [Brendan Gregg](https://www.brendangregg.com)
