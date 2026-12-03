# AMD Life Science 26.11 release notes

AMD Life Science 26.11 adds minimap2 2.31, DeepVariant 1.10.0, genomics-toolkit 26.11, and NVFlare 2.8.1. The release brings GPU-accelerated genomics to AMD Instinct™—long-read and short-read alignment, deep-learning variant calling, an end-to-end FASTQ-to-VCF pipeline—plus privacy-preserving federated learning for regulated healthcare workloads.

## AMD Life Science release highlights

The following are notable new features and improvements in AMD Life Science 26.11 since the release of 26.10. For detailed changes to individual components, see [detailed component changes](#detailed-component-changes).

- **minimap2 2.31:** This is the first AMD Life Science release of minimap2. minimap2 is the standard open-source pairwise aligner for long reads and assemblies (Oxford Nanopore and PacBio HiFi/CLR). It stays fully compatible with upstream minimap2 2.31, with the same command-line interface and identical output, and adds opt-in GPU acceleration: the `--gpu-chain` and `--gpu-align` options enable the chaining and base-level alignment stages, respectively, to run on AMD Instinct GPUs via ROCm/HIP, while indexing and seeding remain on the CPU.

- **DeepVariant 1.10.0:** This is the first AMD Life Science release of DeepVariant, in early access. DeepVariant is Google's deep-learning germline variant caller that transforms aligned reads (BAM/CRAM) into high-accuracy VCF output using a convolutional neural network. The ROCm port is framework-transparent—no model weights, C++ kernels, or inference logic are modified; only the build scripts move to TensorFlow on ROCm 2.19.1. GPU acceleration applies to the `call_variants` stage only.

- **genomics-toolkit 26.11:** This is the first AMD Life Science release of genomics-toolkit, in early access. genomics-toolkit is AMD's open, GPU-accelerated end-to-end genomics pipeline: raw reads (FASTQ) in, called variants (VCF) out, delivered as a single self-contained container. It supports both a long-read lane (minimap2 → Clair3) and a short-read lane (minimap2 → DeepVariant), with an optional joint-genotyping step via GLnexus.

- **NVFlare 2.8.1:** This is the first AMD Life Science release of NVFlare, in early access. NVFlare is a fork of NVIDIA FLARE™, an open-source federated learning SDK enabling multiple sites to train a shared model without sharing data, a data privacy pattern often required by healthcare regulations. The AMD enablement is framework-transparent: a single additive shim routes GPU discovery through `rocm-smi` when `nvidia-smi` is absent. No GPU kernels are added, and the public API is unchanged.

## AMD Life Science components

The following table lists the versions of AMD Life Science components for AMD Life Science 26.11. Click the GitHub icon to go to the component's source code.

<div class="pst-scrollable-table-container">
    <table id="rocm-rn-components" class="table">
        <thead>
            <tr>
                <th>Category</th>
                <th>Component name</th>
                <th>Version</th>
                <th>Source code</th>
            </tr>
        </thead>
        <colgroup>
            <col span="1">
            <col span="1">
        </colgroup>
        <tbody class="rocm-components-libs rocm-components-ml">
            <tr>
                <td>Genomics</td>
                <td><a href="https://rocm.docs.amd.com/projects/minimap2/en/docs-26.11/">minimap2</a></td>
                <td><a href="#minimap2-2-31">2.31</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/minimap2"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>Genomics</td>
                <td><a href="https://rocm.docs.amd.com/projects/deepvariant/en/docs-26.11/">DeepVariant</a></td>
                <td><a href="#deepvariant-1-10-0">1.10.0</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/google-deepvariant"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>Genomics</td>
                <td><a href="https://rocm.docs.amd.com/projects/genomics-toolkit/en/docs-26.11/">genomics-toolkit</a></td>
                <td><a href="#genomics-toolkit-26-11">26.11</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/genomics-toolkit"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>Federated Learning</td>
                <td><a href="https://rocm.docs.amd.com/projects/nvflare/en/docs-26.11/">NVFlare</a></td>
                <td><a href="#nvflare-2-8-1">2.8.1</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/nvflare"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
        </tbody>
    </table>
</div>

> **Note:** hipCIM, MONAI on ROCm, MONAI Model Zoo, and MONAILabel have been available since the [AMD Life Science 26.08](https://rocm.docs.amd.com/projects/lifescience/en/docs-26.08/) release, and geometric-nn-ops has been available since the [AMD Life Science 26.10](https://rocm.docs.amd.com/projects/lifescience/en/docs-26.10/) release. There are no changes to those components in the current release.

## Detailed component changes

The following sections describe changes to the AMD Life Science components.

### minimap2 (2.31)

This release is the first AMD Life Science release of minimap2.

#### Added

- **GPU chaining:** The `--gpu-chain` flag offloads the chaining stage to AMD Instinct GPUs via ROCm/HIP, delivering up to 2.34× speedup over upstream on map-pb workloads on MI355X with 16 threads.
- **GPU alignment:** The `--gpu-align` flag offloads base-level alignment to the GPU. GPU alignment kernels are bit-identical to the upstream CPU SSE kernels.
- **Broad OS support:** Native packages (`.deb`, `.rpm`) validated on Ubuntu 24.04, Ubuntu 26.04, RHEL 9, and SLES 15.7.

---

### DeepVariant (1.10.0)

This release is the first AMD Life Science release of DeepVariant.

#### Added

- **GPU-accelerated variant calling:** The `call_variants` CNN inference stage runs on AMD Instinct GPUs via TensorFlow on ROCm 2.19.1. A whole HG003 Illumina genome completes end to end in 23.2 minutes on one MI355X.
- **Drop-in compatibility:** The same Docker-based workflow, command-line flags, and model checkpoints used with upstream DeepVariant work without modification.
- **All model types included:** WGS, WES, PACBIO, ONT_R104, HYBRID_PACBIO_ILLUMINA, MASSEQ, and RNASEQ checkpoints are included in the image.

---

### genomics-toolkit (26.11)

This release is the first AMD Life Science release of genomics-toolkit.

#### Added

- **End-to-end genomics pipeline:** A single container covering FASTQ to VCF for both long-read (minimap2 → Clair3) and short-read (minimap2 → DeepVariant) lanes, with joint genotyping via GLnexus.
- **Unified image:** All components run standalone or as an integrated pipeline from the same image.
- **Validated accuracy:** GIAB HG003 long-read SNP F1 0.99876, INDEL F1 0.83019; short-read SNP F1 0.99719, INDEL F1 0.99675.

---

### NVFlare (2.8.1)

This release is the first AMD Life Science release of NVFlare.

#### Added

- **AMD Instinct support:** A single additive shim enables GPU discovery via `rocm-smi` when `nvidia-smi` is absent. The NVIDIA® path is untouched and no GPU kernels are added.
- **Full API compatibility:** The public NVFlare API is unchanged. Existing workflows run without code modifications.
- **MONAI integration:** Supports privacy-preserving federated learning for medical imaging workloads that use MONAI.




