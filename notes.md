### Papers
- Paper 1: [Improving de novo protein binder design with deep learning](https://www.nature.com/articles/s41467-023-38328-5)
- ProteinMPNN paper: [Robust deep learning based protein sequence design using ProteinMPNN](https://pmc.ncbi.nlm.nih.gov/articles/PMC9997061/)

### Possible useful links:
- [dl_binder_design repo](https://github.com/nrbennet/dl_binder_design), containing scripts described in paper 1.
    - There is a Nextflow workflow that could be better! [nf_binder_design](https://australian-protein-design-initiative.github.io/nf-binder-design/latest/), using BindCraft under the hood. [GitHub repo](https://github.com/Australian-Protein-Design-Initiative/nf-binder-design)
- [Protenix python package](https://github.com/bytedance/Protenix) and [Protenix web server](https://protenix-server.com) and also [PXDesign](https://github.com/bytedance/PXDesign)
- [RFdiffusion2](https://github.com/RosettaCommons/RFdiffusion2)
-   RFdiffusion [tutorial from meilerLab](https://meilerlab.org/wp-content/uploads/2023/12/RFDiffusion_tutorial.pdf)
- RFdiffusion [config options](https://sites.google.com/omsf.io/rfdiffusion/reference-docs/configuration-options)

### Possible current pipeline steps.
1. create a .pdb file describing the target
2. crop it using PyMOL (to save resources?)
2. define hotspot residues
2. Execute RDDifusion 
3. run protein_mpnn_run.py from the [ProteinMPNN github repo](https://github.com/dauparas/ProteinMPNN), for sequence assignment
4. AF-2 base filtering
3. Order gene constructs

### Suspected Lab Pipeline

| Stage | Tool | Compute | What happens | Input | Output | Links |
|:-----:|------|---------|--------------|-------|--------|-------|
| **1** | [PyMOL](https://pymol.org/) (manual) | CPU / human | Start from full `.pdb` of target protein. Truncate/crop around region of interest (runtime is O(N²) where N = total residues, so smaller = faster). Select 3-6 hotspot residues on target surface. | Full `.pdb` from [RCSB PDB](https://www.rcsb.org/) or lab data | Cropped `.pdb` + list of hotspot residue IDs | [README — Truncating your Target](https://github.com/RosettaCommons/RFdiffusion#truncating-your-target-protein), [README — Picking Hotspots](https://github.com/RosettaCommons/RFdiffusion#picking-hotspots) |
| **2** | [RFdiffusion](https://github.com/RosettaCommons/RFdiffusion) (**this repo**) | **GPU** | Generates 3D protein backbone candidates (binder + target complex). Each design is an independent diffusion run (embarrassingly parallel). Outputs have NO amino acid sequence — binder residues are all glycine. | Target `.pdb`, contig string, hotspot residues | Per design: `.pdb` (backbone), `.trb` (config + metadata pickle), `traj/` folder (denoising animation) | [README — Binder Design](https://github.com/RosettaCommons/RFdiffusion#binder-design), [Config options](https://sites.google.com/omsf.io/rfdiffusion/reference-docs/configuration-options), [Example: `design_ppi.sh`](https://github.com/RosettaCommons/RFdiffusion/blob/main/examples/design_ppi.sh) |
| **3** | [ProteinMPNN](https://github.com/dauparas/ProteinMPNN) via [dl_binder_design](https://github.com/nrbennet/dl_binder_design) | **GPU** (fast, ~1s/design) | Assigns amino acid sequences to the backbone-only `.pdb` files from Stage 2. Typically generates 2 sequences per backbone. Optionally includes FastRelax (Rosetta energy minimization). | `.pdb` backbone files from Stage 2 | `.pdb` files with full sequences | [ProteinMPNN paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9997061/), [dl_binder_design repo](https://github.com/nrbennet/dl_binder_design) |
| **4** | [AlphaFold2](https://github.com/google-deepmind/alphafold) via [dl_binder_design](https://github.com/nrbennet/dl_binder_design) | **GPU** | Validates designs by re-predicting structure from sequence. Filters using pAE_interaction < 10 (confidence that binder-target interface is correct). Designs that fail this filter are not worth testing experimentally. | Sequenced `.pdb` files from Stage 3 | Filtered set of passing designs | [dl_binder_design repo](https://github.com/nrbennet/dl_binder_design) |
| **5** | [PyMOL](https://pymol.org/) (manual) | CPU / human | Visual inspection of surviving candidates. Select smaller subset for wet-lab testing (gene synthesis, expression, binding assays). | Filtered `.pdb` files from Stage 4 | Final shortlist for experiments | — |

> **Scale reference** (from the [RFdiffusion paper](https://www.biorxiv.org/content/10.1101/2022.12.09.519842v1)): ~10,000 backbones (Stage 2) → ~20,000 sequences (Stage 3) → filter down to a few hundred (Stage 4) → order ~100 or fewer (Stage 5).

> **Alternative pipeline**: [nf-binder-design](https://australian-protein-design-initiative.github.io/nf-binder-design/latest/) (Nextflow workflow using BindCraft). [GitHub repo](https://github.com/Australian-Protein-Design-Initiative/nf-binder-design).

### RFdiffusion Versions

| | RFdiffusion 1 (this repo) | RFdiffusion 2 | RFdiffusion 3 |
|---|---|---|---|
| **Level of detail** | Backbone atoms only (N, Cα, C) | Backbone + side-chain aware | Full atom-level (14 atoms/residue) |
| **Best for** | Protein binder design, monomers | Enzyme active site scaffolding | Ligand binding, DNA/RNA, enzymes |
| **Speed** | Baseline | Slower | ~10x faster than v2 |
| **Codebase** | [RFdiffusion](https://github.com/RosettaCommons/RFdiffusion) | [RFdiffusion2](https://github.com/RosettaCommons/RFdiffusion2) (separate repo) | Completely new codebase via [Foundry](https://rosettacommons.github.io/foundry/models/rfd3/index.html) |
| **Released** | 2023 | Sept 2025 | Dec 2025 |
| **Team** | [RosettaCommons](https://rosettacommons.org/) / Baker Lab | Same | Same |

> **Important**: Checkpoints are NOT interchangeable across versions. Each version has its own architecture and code.

### RF diffusion: Things you might want to play with at inference time: 
- inference.final_step: This is when we stop the trajectory. We have seen that you can stop early, and the model is already making a good prediction of the final structure. This speeds up inference.
-denoiser.noise_scale_ca and denoiser.noise_scale_frame: These can be used to reduce the noise used during sampling (as discussed for PPI above). The default is 1 (the same noise added at training), but this can be reduced to e.g. 0.5, or even 0. This actually improves the quality of models coming out of diffusion, but at the expense of diversity. If you're not getting any good outputs, or if your problem is very constrained, you could try reducing the noise. While these parameters can be changed independently (for translations and rotations), we recommend keeping them tied.

---

## Benchmark Project: Numerical Precision Ranking Stability

**Source**: Document shared by researchers (protein-design_numerical-precision_ranking-stability_benchmark)

### Core Question
> Does lowering inference precision (FP32 → BF16 → INT8 → INT4) change **which protein variants end up in the top-k**, or does the ranking stay stable enough that cheaper inference is practically useful?

### Scope
- **Monomeric proteins only** (single-chain, not complexes)
- **Two models**: [ESMFold](https://github.com/facebookresearch/esm) and [OpenFold](https://github.com/aqlaboratory/openfold)
- **Not a biology task** — the researcher will decide the biological scoring; we build the infrastructure

### What We Need from the Researchers (inputs)
- [ ] A **FASTA file** with the fixed set of protein sequence variants to evaluate
- [ ] Approximate number of variants (tens? hundreds? thousands?)
- [ ] Available GPU hardware (model name, VRAM)
- [ ] Existing installations of ESMFold / OpenFold (or do we set up from scratch?)
- [ ] Which structural confidence score to use for ranking (default: mean pLDDT)

### Deliverables (extracted from the document)

1. **Reproducible benchmark runner**: script(s) that run both ESMFold and OpenFold over the same variant set at each precision level (FP32 reference, BF16, INT8, optionally INT4)
2. **Per-variant results table**: for each variant × model × precision, store:
   - Structural confidence score (e.g., mean pLDDT)
   - Per-residue pLDDT (for diagnosing whether differences are spread out or localized)
   - Inference wall-clock time
   - Peak GPU memory usage
3. **Ranking comparison analysis**: for each reduced precision vs. reference:
   - Spearman rank correlation (rho)
   - Kendall tau
   - Top-k overlap (top 1%, 5%, 10%) — **this is the key metric they care about**
   - Scatter plots of scores: reference vs. reduced precision
4. **Practical conclusion per model**: e.g., "BF16 preserves top-5% overlap at 97% while being 1.5x faster" or "INT8 degrades top-1% overlap to 80%, not recommended"

### Precision Levels to Test

| Precision | Bits | Priority | ESMFold support | OpenFold support |
|-----------|------|----------|-----------------|------------------|
| FP32 | 32 | **Reference** (baseline) | Default | Default |
| BF16 | 16 | **Required** | `torch.autocast` / `.to(torch.bfloat16)` | Native: `--precision bf16` |
| INT8 | 8 | **Required** (if feasible) | Needs `bitsandbytes` or `torch.quantization` | Needs custom quantization |
| INT4 | 4 | Optional exploration | Needs `bitsandbytes` | Needs custom quantization |

### Key Insight from the Researchers
> *"No me interesa tanto si el valor absoluto de un puntaje cambia un poco, sino si cambia la decisión práctica."*
>
> Translation: "I don't care if the absolute score changes a little — I care if the **practical decision** changes." This is a **ranking stability** benchmark, not an accuracy benchmark.
