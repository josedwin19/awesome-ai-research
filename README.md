# Awesome AI for Scientific Research

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-047857.svg)](https://creativecommons.org/licenses/by/4.0/)
[![GitHub stars](https://img.shields.io/github/stars/josedwin19/awesome-ai-research?style=flat&color=047857)](https://github.com/josedwin19/awesome-ai-research/stargazers)

> A curated list of AI tools and resources for scientific research — with a focus on structural biology, cryo-EM, and computational methods.

## 📖 Table of Contents

- [Structural Biology & Protein Folding](#-structural-biology--protein-folding)
- [Cryo-EM & Image Analysis](#-cryo-em--image-analysis)
- [Molecular Dynamics & Simulation](#-molecular-dynamics--simulation)
- [Chemoinformatics & Drug Discovery](#-chemoinformatics--drug-discovery)
- [General Scientific ML](#-general-scientific-ml)
- [Datasets & Benchmarks](#-datasets--benchmarks)
- [Tutorials & Courses](#-tutorials--courses)
- [Papers & Reviews](#-papers--reviews)
- [Contributing](#contributing)

---

## 🧬 Structural Biology & Protein Folding

| Tool | Description | Link |
|---|---|---|
| **AlphaFold 2/3** | Protein structure prediction from amino acid sequence | [Google DeepMind](https://alphafold.com) |
| **AlphaFold Colab** | Cloud-based AlphaFold inference (no GPU required) | [ColabFold](https://github.com/sokrypton/ColabFold) |
| **ESMFold** | Fast protein structure prediction from Meta AI | [Hugging Face](https://huggingface.co/facebook/esmfold) |
| **RoseTTAFold** | 3-track network for protein structure prediction | [Baker Lab](https://github.com/RosettaCommons/RoseTTAFold) |
| **OmegaFold** | Single-sequence protein structure prediction | [Wu Lab](https://github.com/HeliXonProtein/OmegaFold) |
| **ProteinMPNN** | Inverse protein folding with message passing neural networks | [Dauparas et al.](https://github.com/dauparas/ProteinMPNN) |

## 🔬 Cryo-EM & Image Analysis

| Tool | Description | Link |
|---|---|---|
| **cryoSPARC** | State-of-the-art cryo-EM processing suite | [StructuraBiotech](https://cryosparc.com/) |
| **RELION** | Heavy-duty cryo-EM 3D reconstruction | [RELION](https://github.com/3dem/relion) |
| **Topaz** | Neural network-based particle picking | [topaz-em](https://github.com/tbepler/topaz) |
| **cryoDRGN** | Deep generative models for cryo-EM heterogeneity analysis | [zhanges](https://github.com/zhagnes/cryoDRGN) |
| **CryoAI** | Ab initio reconstruction with amortized inference | [gitHUB](https://github.com/lixiejing/cryoAI) |
| **EMAN2** | Image processing suite for cryo-EM with ML modules | [EMAN2](https://github.com/cryoem/eman2) |
| **SPIRE-JW** | GMM-based heterogeneity discovery | [SPcrypto](https://spire.embl-hamburg.de/) |

## 🧮 Molecular Dynamics & Simulation

| Tool | Description | Link |
|---|---|---|
| **AlphaFold-Multimer** | Complex structure prediction | [DeepMind](https://github.com/google-deepmind/alphafold) |
| **OpenMM** | High-performance toolkit for molecular simulation | [openmm.org](https://openmm.org/) |
| **MDAnalysis** | Python toolkit for molecular dynamics analysis | [mdanalysis.org](https://www.mdanalysis.org/) |
| **DiffMD** | Differentiable molecular dynamics | [Research](https://github.com/rotkupfer/DiffMD) |

## 🧪 Chemoinformatics & Drug Discovery

| Tool | Description | Link |
|---|---|---|
| **RDKit** | Open-source chemoinformatics toolkit | [rdkit.org](https://www.rdkit.org/) |
| **DeepChem** | Python library for deep learning in chemistry | [deepchem.io](https://github.com/deepchem/deepchem) |
| **DiffDock** | Diffusion model for protein-ligand docking | [MIT](https://github.com/gcorso/DiffDock) |
| **AlphaFold-Ligand** | Ligand binding site prediction post-AF | [Various] |

## 📊 General Scientific ML

| Tool | Description | Link |
|---|---|---|
| **PyTorch** | Deep learning framework | [pytorch.org](https://pytorch.org/) |
| **TensorFlow** | ML framework | [tensorflow.org](https://www.tensorflow.org/) |
| **JAX** | Differentiable numerical computing | [jax.readthedocs.io](https://jax.readthedocs.io/) |
| **scikit-learn** | Classical ML for scientific data | [scikit-learn.org](https://scikit-learn.org/) |
| **PyTorch Lightning** | Lightweight PyTorch wrapper | [PyTorch Lightning](https://lightning.ai/) |

## 📦 Datasets & Benchmarks

| Dataset | Description | Link |
|---|---|---|
| **PDB** | Protein Data Bank — 3D structures experimentally determined | [rcsb.org](https://www.rcsb.org/) |
| **EMDB** | Electron Microscopy Data Bank — cryo-EM density maps | [EBI](https://www.ebi.ac.uk/emdb/) |
| **AlphaFold DB** | Predicted structures for 200M+ proteins | [alphafold.ebi.ac.uk](https://alphafold.ebi.ac.uk/) |
| **CAMEO** | Continuous evaluated protein prediction benchmark | [cameo3d.org](https://www.cameo3d.org/) |
| **ProteinNet** | Protein sequence/structure dataset | [ProteinNet](https://github.com/aqlaboratory/proteinnet) |

## 📚 Tutorials & Courses

| Resource | Description | Link |
|---|---|---|
| **Deep Learning for Structural Biology** | Protein Structure Prediction course (Stanford CS279) | [Stanford](https://cs279.stanford.edu/) |
| **Cryo-EM 101** | Interactive cryo-EM tutorial | [cryoem101.org](https://cryoem101.org/) |
| **MIT 7.71** | Computational Biology of Biomedical Data | [MIT OCW](https://ocw.mit.edu/) |
| **EMPIAR Tutorials** | Tutorials on cryo-EM data processing | [EMPIAR](https://www.empiar.org/) |

## 📄 Papers & Reviews

| Paper | Year | Description |
|---|---|---|
| Jumper et al., *"AlphaFold: highly accurate protein structure prediction"*, Nature | 2021 | [DOI](https://doi.org/10.1038/s41586-021-03819-2) |
| Baek et al., *"RoseTTAFold: Accurate prediction..."*, Science | 2021 | [DOI](https://doi.org/10.1126/science.abj8754) |
| Zhong et al., *"cryoDRGN: reconstruction of heterogeneous cryo-EM"*, Nature Methods | 2021 | [DOI](https://doi.org/10.1038/s41592-020-01049-0) |
| Dauparas et al., *"Robust deep learning–based protein sequence design"*, Science | 2022 | [DOI](https://doi.org/10.1126/science.add2187) |
| Watson et al., *"De novo design of protein structure and function"*, Nature | 2023 | [DOI](https://doi.org/10.1038/s41586-023-06415-8) |

---

## Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) file for guidelines on how to submit new tools or papers.

---

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).