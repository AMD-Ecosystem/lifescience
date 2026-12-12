# AMD Life Science 26.11 release notes

AMD Life Science 26.11 brings GPU-accelerated genomics to AMD Instinct™ GPUs, including long-read and short-read alignment, deep-learning variant calling, and an end-to-end FASTQ-to-VCF pipeline. It also adds privacy-preserving federated learning for regulated healthcare workloads.

## AMD Life Science release highlights

```{note}
AMD Life Science 26.11 introduces four new components (minimap2, DeepVariant, genomics-toolkit, and NVFlare); other components remain unchanged (hipCIM, MONAI on ROCm, MONAI Model Zoo, and MONAILabel since [AMD Life Science 26.08](https://rocm.docs.amd.com/projects/lifescience/en/docs-26.08/), and geometric-nn-ops since [AMD Life Science 26.10](https://rocm.docs.amd.com/projects/lifescience/en/docs-26.10/)).
```

The following are notable new features and improvements in AMD Life Science 26.11 since the release of 26.10. For detailed changes to individual components, see [detailed component changes](#detailed-component-changes).

- **minimap2 2.31:** minimap2 is the standard open-source pairwise aligner for long reads and assemblies from Oxford Nanopore and PacBio HiFi/CLR. It produces output identical to upstream minimap2 2.31, with the same command-line interface and identical output when the GPU options are not used. It adds optional GPU acceleration for the chaining and base-level alignment stages. Indexing and seeding stay on the CPU.

- **DeepVariant 1.10.0 (early access):** DeepVariant is Google's deep-learning germline variant caller, which turns aligned reads (BAM/CRAM) into high-accuracy VCF output. The ROCm port changes only the build scripts, which target TensorFlow 2.19.1 on ROCm. Model weights, C++ kernels, and inference logic are unchanged. GPU acceleration applies to the `call_variants` stage only.

- **genomics-toolkit 26.11 (early access):** genomics-toolkit is AMD's open, GPU-accelerated genomics pipeline. It takes raw reads (FASTQ) to called variants (VCF) from a single container, with long-read and short-read lanes and optional joint genotyping for short-read samples.

- **NVFlare 2.8.1 (early access):** NVFlare is a fork of NVFLARE, an open-source federated learning SDK that lets multiple sites train a shared model without sharing data, a privacy pattern often required in healthcare. This release adds AMD Instinct GPU support without changing the public API.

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
                <td>Imaging</td>
                <td><a href="https://rocm.docs.amd.com/projects/hipCIM/en/docs-26.08/">hipCIM</a></td>
                <td>26.06.00</td>
                <td><a href="https://github.com/AMD-Ecosystem/hipCIM"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monai/en/docs-26.08/">MONAI on ROCm</a></td>
                <td>1.6.0</td>
                <td><a href="https://github.com/AMD-Ecosystem/monai"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monai-model-zoo/en/docs-26.08/">MONAI Model Zoo</a></td>
                <td>26.08</td>
                <td><a href="https://github.com/AMD-Ecosystem/monai-model-zoo"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/monailabel/en/docs-26.08/">MONAILabel</a></td>
                <td>0.8.5</td>
                <td><a href="https://github.com/AMD-Ecosystem/monailabel"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
            <tr>
                <td>AI/ML</td>
                <td><a href="https://rocm.docs.amd.com/projects/geometric-nn-ops/en/docs-26.10/">geometric-nn-ops</a></td>
                <td>1.0.0</td>
                <td><a href="https://github.com/ROCm/geometric-nn-ops"><i class="fab fa-github fa-lg"></i></a></td>
            </tr>
        </tbody>
    </table>
</div>

## Detailed component changes

The following sections describe changes to the AMD Life Science components.

### minimap2 (2.31)

This release is the first AMD Life Science release of minimap2.

#### Added

- **GPU chaining:** The `--gpu-chain` flag offloads the chaining stage to AMD Instinct GPUs via ROCm/HIP. It is slower than CPU chaining in this release. Use `--gpu-chain-exact` when output identical to the CPU is required.
- **GPU alignment:** The `--gpu-align` flag offloads base-level alignment to the GPU, delivering 2.34× on `map-pb`, 1.08× on `map-ont` and 0.99× on `map-hifi`, measured on MI355X at 16 threads relative to upstream minimap2 2.31 on the same host. On large data sets a small share of reads (below 1%) can get a different CIGAR representing an equally good alignment, because ties are broken differently from the CPU kernel.
- **Broad OS support:** Native packages (`.deb`, `.rpm`) validated on Ubuntu 24.04, Ubuntu 26.04, RHEL 9.8, and SLES 15.7.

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

- **End-to-end genomics pipeline:** A single container covering FASTQ to VCF for both long-read (minimap2 → Clair3) and short-read (minimap2 → DeepVariant) lanes, with joint genotyping via GLnexus for short-read samples. Joint genotyping of long-read samples is not supported in this release: the long-read pipeline does not emit gVCFs.
- **Unified image:** All components run standalone or as an integrated pipeline from the same image.
- **Validated accuracy:** GIAB HG003 long-read SNP F1 0.99876, INDEL F1 0.83019; short-read SNP F1 0.99719, INDEL F1 0.99675.

---

### NVFlare (2.8.1)

This release is the first AMD Life Science release of NVFlare.

#### Added

- **AMD Instinct support:** A single additive shim enables GPU discovery via `rocm-smi` when `nvidia-smi` is absent. The CUDA path is untouched and no GPU kernels are added.
- **Full API compatibility:** The public NVFlare API is unchanged. Existing workflows run without code modifications.
- **MONAI integration:** Supports privacy-preserving federated learning for medical imaging workloads that use MONAI.




