## Kernel Inference

High-performance AI inference. Beyond conventional hardware limitations.

Kernel inference is a local AI inference engine designed to make large language models accessible on consumer and workstation hardware, without requiring expensive datacentre infrastructure or full model residency in GPU memory.

Built upon FreeToken, the project extends heterogeneous inference through intelligent memory management, predictive expert scheduling, asynchronous execution and hardware-aware optimisation.

Overview

Modern large language models, particularly Mixture-of-Experts (MoE) architectures, frequently exceed the memory capacity of consumer GPUs. Rather than treating GPU memory as a fixed limitation, this project utilises GPU memory, system memory, processors and high-speed storage as a coordinated inference platform.

The primary objective is to maximise inference performance while minimising hardware requirements, operational costs and unnecessary data movement.

Core Features

* Multi-tier memory architecture: Coordinate model weights across VRAM, system RAM and NVMe storage.
* Predictive expert caching: Anticipate expert activation to reduce cache misses and execution stalls.
* Intelligent expert eviction: Optimise cache replacement using observed and predicted expert utilisation.
* Asynchronous execution: Overlap computation, memory transfers and storage operations.
* Predictive expert prefetching: Stage expert weights before they are required.
* Heterogeneous execution: Distribute computational workloads across available hardware resources.
* Bandwidth-aware scheduling: Optimise execution according to memory and interconnect characteristics.
* Adaptive memory allocation: Balance available memory between model weights, expert caches and inference state.
* Consumer hardware optimisation: Reduce dependence on enterprise-grade accelerators.
* Performance instrumentation: Analyse inference latency, throughput, cache efficiency and hardware utilisation.
* Inference simulation: Evaluate scheduling algorithms, memory policies and theoretical performance limits.
* Automated experimentation: Systematically evaluate inference optimisations against reproducible baselines.

Project Objectives

* Enable practical inference of models exceeding available GPU memory.
* Improve prefill and generation throughput.
* Reduce inference latency and unnecessary data transfers.
* Minimise the hardware requirements for large-scale local AI.
* Improve support for heterogeneous GPU architectures.
* Preserve model accuracy and generation correctness.
* Develop reproducible, hardware-aware inference optimisation techniques.
* Make high-capability local AI more economically accessible.

Research and Development

The project investigates several areas of efficient inference:

* Mixture-of-Experts execution
* Temporal and contextual expert prediction
* Adaptive caching algorithms
* Hierarchical memory management
* Storage-backed model execution
* Quantised inference
* Compute and transfer overlap
* Hardware-aware runtime scheduling
* Memory bandwidth optimisation
* Speculative decoding
* Inference correctness and reproducibility

Experimental techniques are evaluated against baseline implementations to determine their impact on end-to-end inference performance, memory consumption and output correctness.

Project Status

This project is under active research and development.

Features, hardware compatibility and performance may vary between models, configurations and releases. Experimental optimisations should not be considered production-ready until validated.

Performance results should be accompanied by model configuration, quantisation format, hardware specifications, context length and benchmarking methodology.

Acknowledgements

This project is derived from FreeToken, developed by the FlashML team and its contributors.

FreeToken provides the foundational inference architecture upon which this project’s additional research and engineering are built.

Full credit is given to the original authors and contributors for their work on heterogeneous MoE inference, model serving, expert offloading and runtime optimisation.

Foundational Research

FreeToken: Efficient Edge-Native MoE Serving with Bandwidth-Adaptive Execution

Shuo Yang, Xiaoze Fan, Melissa Pan, Haocheng Xi, Zhe Wang, Shanlin Sun, Kurt Keutzer, Song Han, Matei Zaharia, Chenfeng Xu and Ion Stoica.

* Paper: https://arxiv.org/abs/2608.16157
* Repository: https://github.com/FlashML-org/FreeToken
* Website: https://www.flashml.ai

Upstream Projects

Recognition is also extended to the projects acknowledged by FreeToken for their research, architectural contributions and code:

* mini-sglang
* SGLang
* vLLM
* FlashInfer
* flash-linear-attention
* LightLLM
* llama.cpp

Additional third-party implementations, research papers and dependencies are attributed in the relevant source files and project documentation.

Independence

This project is independently maintained and developed. It is not an official FreeToken release and is not affiliated with or endorsed by FlashML or the original FreeToken authors.

Contributing

Contributions involving inference performance, hardware compatibility, research implementations, benchmarking, correctness testing and documentation are welcome.

Changes affecting inference behaviour should include reproducible tests and performance measurements where applicable.

Licence

The original FreeToken implementation is licensed under the Apache License 2.0.

Upstream copyright notices, licence terms and applicable third-party attributions are retained. Modified components and additional contributions are identified in accordance with applicable licensing requirements.

See the repository’s LICENSE and third-party notices for further information.

⸻

Making large-scale AI inference accessible on everyday hardware.
