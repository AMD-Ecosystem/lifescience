.. meta::
  :description: AMD Life Science toolkit is a collection of open-source software for high-performance data science applications built on the core ROCm platform.
  :keywords: AMD Life Science, life sciences

*********************************
AMD Life Science documentation
*********************************

The AMD Life Science toolkit is an open-source, GPU-accelerated library suite for life science and healthcare applications built on the core ROCm™ platform and optimized for use on AMD GPUs. 

AMD Life Science can be used to accelerate new and existing life science workloads on AMD devices. The suite targets compute-intensive applications that process larger datasets so that you can build pre-processing and post-processing applications for AI models and accelerate existing life science pipelines.

The AMD Life Science libraries provide the following tools for life science acceleration on AMD GPUs:

- **hipCIM**: A GPU imaging library that accelerates and scales image processing on AMD Instinct™ GPUs.
- **MONAI on ROCm**: An open-source framework that brings deep learning for medical imaging to AMD GPU platforms.
- **MONAI Model Zoo**: A collection of MONAI Bundle models with AMD ROCm inference overlays for validated segmentation workloads on AMD Instinct™ GPUs.
- **MONAILabel**: An interactive medical image labeling framework with Early Access AMD GPU support on ROCm.
- **geometric-nn-ops**: A GPU kernel library for geometry-aware neural networks, including triangle operations for protein structure prediction.
- **minimap2**: A GPU-accelerated pairwise sequence aligner for long reads and assemblies, supporting Oxford Nanopore and PacBio reads against large reference genomes on AMD Instinct GPUs.
- **DeepVariant**: Google's deep-learning germline variant caller, enabled on AMD Instinct GPUs via TensorFlow on ROCm, with accuracy identical to the upstream release.
- **genomics-toolkit**: AMD's open, GPU-accelerated genomics stack for end-to-end secondary analysis — raw reads (FASTQ) to called variants (VCF) — on AMD Instinct GPUs.
- **NVFlare**: A framework-transparent enablement of the upstream NVIDIA FLARE™ privacy-preserving federated learning SDK on AMD Instinct GPUs via PyTorch on ROCm, with no code changes required.

These components can run independently or be combined into end-to-end workflows, covering imaging, genomics, and federated learning for life science and healthcare on AMD GPUs.

.. grid:: 2
  :gutter: 3

  .. grid-item-card:: Components

    - `hipCIM <https://rocm.docs.amd.com/projects/hipCIM/en/docs-26.08/>`_
    - `MONAI on ROCm <https://rocm.docs.amd.com/projects/monai/en/docs-26.08/>`_
    - `MONAI Model Zoo on ROCm <https://rocm.docs.amd.com/projects/monai-model-zoo/en/docs-26.08/>`_
    - `MONAILabel <https://rocm.docs.amd.com/projects/monailabel/en/docs-26.08/>`_
    - `geometric-nn-ops <https://rocm.docs.amd.com/projects/geometric-nn-ops/en/docs-26.10/>`_
    - `minimap2 <https://rocm.docs.amd.com/projects/minimap2/en/docs-26.11/>`_
    - `DeepVariant <https://rocm.docs.amd.com/projects/deepvariant/en/docs-26.11/>`_
    - `genomics-toolkit <https://rocm.docs.amd.com/projects/genomics-toolkit/en/docs-26.11/>`_
    - `NVFlare <https://rocm.docs.amd.com/projects/nvflare/en/docs-26.11/>`_

  .. grid-item-card:: Related content

    - :doc:`contribute/contribution`

For ready-to-run code samples that demonstrate AMD Life Science capabilities on the AMD ROCm platform, see the `AMD Life Science examples <https://github.com/AMD-Ecosystem/lifescience-examples>`_.
