# AMD Life Science 26.11 release notes

AMD Life Science 26.11 adds minimap2 2.31, DeepVariant 1.10.0, genomics-toolkit 26.11, and NVFlare 2.8.1. The release brings GPU-accelerated genomics to AMD Instinct — covering long-read and short-read alignment, deep-learning variant calling, an end-to-end FASTQ-to-VCF pipeline, and privacy-preserving federated learning.

## AMD Life Science release highlights

The following are notable new features and improvements in AMD Life Science 26.11 since the release of 26.10. For detailed changes to individual components, see [detailed component changes](#detailed-component-changes).

- **minimap2 2.31:** This is the first AMD Life Science release of minimap2. minimap2 is the standard open-source pairwise aligner for long reads and assemblies (Oxford Nanopore and PacBio HiFi/CLR). The GPU-accelerated chaining (`--gpu-chain`) and base-level alignment (`--gpu-align`) stages run on AMD Instinct GPUs via ROCm/HIP, while indexing and seeding remain on the CPU. Without the GPU options the binary is compatible with upstream minimap2 2.31 and produces identical output. All 632 tests pass on MI300X, MI325X, and MI355X across Ubuntu 24.04, Ubuntu 26.04, RHEL 9, and SLES 15.7.

- **DeepVariant 1.10.0 (EA):** This is the first AMD Life Science release of DeepVariant. DeepVariant is Google's deep-learning germline variant caller that transforms aligned reads (BAM/CRAM) into high-accuracy VCF variant calls using a convolutional neural network. The ROCm port is framework-transparent — no model weights, C++ kernels, or inference logic are modified; only the build scripts move to TensorFlow-ROCm 2.19.1. GPU acceleration applies to the `call_variants` stage only. Accuracy on HG003 whole-genome is SNP F1 0.996136 and INDEL F1 0.995980, identical to the upstream image.

- **genomics-toolkit 26.11 (EA):** This is the first AMD Life Science release of genomics-toolkit. genomics-toolkit is AMD's open, GPU-accelerated end-to-end genomics pipeline — raw reads (FASTQ) in, called variants (VCF) out — delivered as a single self-contained container. It supports both a long-read lane (minimap2 → Clair3) and a short-read lane (minimap2 → DeepVariant), with an optional joint-genotyping step via GLnexus. All nine pipeline gates pass on MI300X, MI325X, and MI355X, including GIAB HG003 accuracy scoring with hap.py.

- **NVFlare 2.8.1:** This is the first AMD Life Science release of NVFlare. NVFlare is NVIDIA's open-source federated learning SDK, enabling multiple sites to train a shared model without sharing data — the pattern regulated healthcare requires. The AMD enablement is framework-transparent: a single additive shim routes GPU discovery through `rocm-smi` when `nvidia-smi` is absent; no GPU kernels are written and the public API is unchanged. All 34 tests pass on MI300X and MI355X across Ubuntu 24.04 and Ubuntu 26.04.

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
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/geometric-nn-ops/en/docs-26.10/">geometric-nn-ops</a></td>
                <td><a href="#geometric-nn-ops-1-0-0">1.0.0</a></td>
                <td><a href="https://github.com/ROCm/geometric-nn-ops"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>Imaging</td>
                <td><a href="https://rocm.docs.amd.com/projects/hipCIM/en/docs-26.08/">hipCIM</a></td>
                <td><a href="#hipcim-26-06-00">26.06.00</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/hipCIM"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monai/en/docs-26.08/">MONAI on ROCm</a></td>
                <td><a href="#monai-on-rocm-1-6-0">1.6.0</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/monai"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monai-model-zoo/en/docs-26.08/">MONAI Model Zoo</a></td>
                <td><a href="#monai-model-zoo-26-08">26.08</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/monai-model-zoo"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monailabel/en/docs-26.08/">MONAILabel</a></td>
                <td><a href="#monailabel-0-8-5">0.8.5</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/monailabel"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
        </tbody>
    </table>
</div>

```{note}

hipCIM, MONAI on ROCm, MONAI Model Zoo, MONAILabel, and geometric-nn-ops have been available since earlier AMD Life Science releases. There are no changes to those components in the current release.

```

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

- **GPU-accelerated variant calling:** The `call_variants` CNN inference stage runs on AMD Instinct GPUs via TensorFlow-ROCm 2.19.1. A whole HG003 Illumina genome completes end to end in 23.2 minutes on one MI355X.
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

- **AMD Instinct support:** A single additive shim enables GPU discovery via `rocm-smi` when `nvidia-smi` is absent; the NVIDIA path is untouched and no GPU kernels are added.
- **Full API compatibility:** The public NVFlare API is unchanged. Existing workflows run without code modifications.
- **MONAI integration:** Supports privacy-preserving federated learning for medical imaging workloads that use MONAI.

---

# AMD Life Science 26.10 release notes

AMD Life Science 26.10 adds geometric-nn-ops 1.0.0. The release adds fused triangle attention, the triangle multiplicative update, attention with pair bias, and a `hipequivariance-ops-torch` compatibility package for protein structure prediction models such as OpenFold3.

## AMD Life Science release highlights

The following are notable new features and improvements in AMD Life Science 26.10 since the release of 26.08. For detailed changes to individual components, see [detailed component changes](#detailed-component-changes).

- geometric-nn-ops 1.0.0: This is the first release of geometric-nn-ops. geometric-nn-ops is a library of Triton GPU kernels for protein structure prediction models such as OpenFold3. The same kernel source runs on AMD GPUs with ROCm. The release adds fused triangle attention, the triangle multiplicative update, attention with pair bias, fp32 precision control, and a `hipequivariance-ops-torch` compatibility package.

## AMD Life Science components

The following table lists the versions of AMD Life Science components for AMD Life Science 26.10. Click the GitHub icon to go to the component's source code.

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
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/geometric-nn-ops/en/docs-26.10/">geometric-nn-ops</a></td>
                <td><a href="#geometric-nn-ops-1-0-0">1.0.0</a></td>
                <td><a href="https://github.com/ROCm/geometric-nn-ops"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>Imaging</td>
                <td><a href="https://rocm.docs.amd.com/projects/hipCIM/en/docs-26.08/">hipCIM</a></td>
                <td><a href="#hipcim-26-06-00">26.06.00</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/hipCIM"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monai/en/docs-26.08/">MONAI on ROCm</a></td>
                <td><a href="#monai-on-rocm-1-6-0">1.6.0</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/monai"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monai-model-zoo/en/docs-26.08/">MONAI Model Zoo</a></td>
                <td><a href="#monai-model-zoo-26-08">26.08</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/monai-model-zoo"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monailabel/en/docs-26.08/">MONAILabel</a></td>
                <td><a href="#monailabel-0-8-5">0.8.5</a></td>
                <td><a href="https://github.com/AMD-Ecosystem/monailabel"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
        </tbody>
    </table>
</div>

```{note}

hipCIM, MONAI on ROCm, MONAI Model Zoo, and MONAILabel have been available since the [AMD Life Science 26.08](https://rocm.docs.amd.com/projects/lifescience/en/docs-26.08/) release. There are no changes to those components in the current release.

```


## Detailed component changes

The following sections describe changes to the AMD Life Science components.

### geometric-nn-ops (1.0.0)

This release is the first release of geometric-nn-ops and includes the following enhancements:

#### Added

- **Fused triangle attention:** `triangle_attention` has native Triton forward and backward passes. It supports an optional pair bias and a boolean key mask. It runs bf16, fp16, and fp32. `dynamic=True` avoids recompiling for each sequence length. `use_exp2=True` selects a base-2 exponential softmax.

- **Triangle multiplicative update:** `triangle_multiplicative_update` has a fused Triton forward pass and a `cuequivariance`-compatible signature. When gradients are needed, it switches to a differentiable PyTorch implementation.

- **Attention with pair bias:** `attention_pair_bias` implements Algorithm 24 from the AlphaFold 3 paper in PyTorch. The interface matches `cuequivariance` 0.9, and it can cache the projected pair bias.

- **fp32 precision control:** The Triton kernels follow `torch.backends.cuda.matmul.fp32_precision`. With `"tf32"`, they use a matmul that is at least TF32-accurate, for example XF32 MFMA on AMD CDNA3.

- **Removed bias arguments:** `attention_pair_bias` no longer accepts `ln_z_bias` or `proj_z_bias`. The softmax cancels these parameters, so they can't affect the output.

- **Drop-in replacement for `cuequivariance_ops_torch`:** The `hipequivariance-ops-torch` package lets unmodified `cuequivariance_torch` 0.9.1 code run on AMD GPUs. The shim translates tensor layouts and output ranks to match `cuequivariance`.

- **Installation guards:** Importing the shim raises an error if `cuequivariance-ops-torch` wheels are also installed. It warns if the installed `cuequivariance-torch` version isn't 0.9.1.

#### Resolved issues

These changes are in the triangle attention kernel originally contributed to OpenFold3.

- Fixed NaN output in fp16 when a whole tile of keys was masked.

- Fixed incorrect gradients for fully masked rows in the backward pass.
