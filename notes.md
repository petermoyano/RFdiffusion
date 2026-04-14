### Papers
- Paper 1: [Improving de novo protein binder design with deep learning](https://www.nature.com/articles/s41467-023-38328-5)
- ProteinMPNN paper: [Robust deep learning based protein sequence design using ProteinMPNN](https://pmc.ncbi.nlm.nih.gov/articles/PMC9997061/)

### Possible useful links:
- [dl_binder_design repo](https://github.com/nrbennet/dl_binder_design), containing scripts described in paper 1.
    - There is a Nextflow workflow that could be better! [nf_binder_design](https://australian-protein-design-initiative.github.io/nf-binder-design/latest/), using BindCraft under the hood. [GitHub repo](https://github.com/Australian-Protein-Design-Initiative/nf-binder-design)
- [Protenix python package](https://github.com/bytedance/Protenix) and [Protenix web server](https://protenix-server.com) and also [PXDesign](https://github.com/bytedance/PXDesign)
- [RFdiffusion2](https://github.com/RosettaCommons/RFdiffusion2)

### Possible current pipeline steps.
1. create a .pdb file describing the target
2. crop it using PyMOL (to save resources?)
2. define hotspot residues
2. Execute RDDifusion 
3. run protein_mpnn_run.py from the [ProteinMPNN github repo](https://github.com/dauparas/ProteinMPNN), for sequence assignment
4. AF-2 base filtering
3. Order gene constructs

