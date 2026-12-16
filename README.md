# 3Dpfi
# Data for "Unavailability of experimental 3D structural data on protein folding dynamics and necessity for a new generation of structure prediction methods in this context"

**Aydin Wells¹**, **Khalique Newaz²**, **Jennifer Morones¹**, **Jianlin Cheng³**, **Tijana Milenković¹\***

¹ Department of Computer Science and Engineering, University of Notre Dame, USA  
² Institute for Computational Systems Biology, University of Hamburg, Germany  
³ Department of Electrical Engineering and Computer Science, University of Missouri, Columbia, USA  
\* Corresponding author: tmilenko@nd.edu

**This paper has been published in Bioinformatics:**  
Aydin Wells, Khalique Newaz, Jennifer Morones, Jianlin Cheng, and Tijana Milenković. Unavailability of experimental 3D structural data on protein folding dynamics and necessity for a new generation of structure prediction methods in this context. *Bioinformatics*, volume 42, issue 2, article btag020, 2026. DOI: [10.1093/bioinformatics/btag020](https://doi.org/10.1093/bioinformatics/btag020)

> **⚠️ Warning:** This resource contains corrected data from the corrected version of the above paper; we are currently (as of December 2026) in the process of communicating about and handling the (mostly minor) correction with the journal. If you downloaded the data prior to December 2026, please discard that data and use the latest/corrected data. We apologize for any inconvenience.

---

## 1. The existing studies with experimentally determined 3D structures of protein folding intermediates

This section lists the studies that our literature search has identified which report 3D structures of experimentally identified post-translational or co-translational folding intermediates. We provide direct links to the published studies and the PDB entries for the structures of intermediates used in our analyses.

Note that, in the "3D_structural_data" folder (Section 4 below), we also provide *trimmed* experimentally determined structures, AlphaFold2-predicted structures, and "proxy" structures; by trimmed, we mean that each .pdb file that we provide contains only the specific structure (model or chain) of the intermediate (the portion of the full PDB entry) that we actually consider, and of that structure, only its modeled reference sequence (i.e. reference structure) — see the last column of Fig. 3 in the main paper.

### Post-translational intermediates (*Section 2.1 in the main paper*)

- **[Neudecker et al. (2012)](https://www.science.org/doi/full/10.1126/science.1214203)** — Fyn SH3 domain
  - PDB IDs: [2L2P](https://www.rcsb.org/structure/2L2P) (intermediate 1), [2LP5](https://www.rcsb.org/structure/2LP5) (intermediate 2)

- **[Zhou et al. (2008)](https://www.sciencedirect.com/science/article/pii/S002228360801190X)** — RNase H
  - PDB IDs: [2RPI](https://www.rcsb.org/structure/2RPI) (intermediate 1), [1RIL](https://www.rcsb.org/structure/1RIL) (intermediate 2)

### Co-translational intermediates (*Section 2.2 in the main paper*)

- **[Agirrezabala et al. (2022)](https://pubmed.ncbi.nlm.nih.gov/34994471/)** — Cold shock protein A (CspA)
  - PDB IDs: [7NWW](https://www.rcsb.org/structure/7NWW) (intermediate 1a), [7OIF](https://www.rcsb.org/structure/7OIF) (intermediate 1b), [7OIG](https://www.rcsb.org/structure/7OIG) (intermediate 1c), [7OT5](https://www.rcsb.org/structure/7OT5) (intermediate 2a), [7OII](https://www.rcsb.org/structure/7OII) (intermediate 2b; excluded from the analyses in Section 3.2 and later in the main paper), [1MJC](https://www.rcsb.org/structure/1MJC) (intermediate 2c)

- **[Hanazono et al. (2018)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6070647/)** — Lambda repressor
  - PDB IDs: [5ZCA](https://www.rcsb.org/structure/5ZCA) (intermediate 1), [3WOA](https://www.rcsb.org/structure/3WOA) (intermediate 2), [1LMB](https://www.rcsb.org/structure/1LMB) (intermediate 3)

- **[Hanazono et al. (2016)](https://www.nature.com/articles/srep34654)** — WW-domain
  - PDB IDs: [5B3X](https://www.rcsb.org/structure/5B3X) (intermediate 1a), [5B3W](https://www.rcsb.org/structure/5B3W) (intermediates 1b and 1c), [5BMY](https://www.rcsb.org/structure/5BMY) (intermediate 2), [5B3Y](https://www.rcsb.org/structure/5B3Y) (intermediate 3; excluded from the analyses in Section 3.2 and later in the main paper), [5B3Z](https://www.rcsb.org/structure/5B3Z) (intermediate 4)

- **[Cabrita et al. (2016)](https://pubmed.ncbi.nlm.nih.gov/26926436/)** — FLN5+FLN6
  - PDB IDs: [1QFH](https://www.rcsb.org/structure/1QFH) (intermediate 1), [2N62](https://www.rcsb.org/structure/2N62) (intermediates 2a, 2b, and 2c)

---

## 2. The existing studies on computational prediction of 3D structures of protein folding intermediates

Here we highlight the computational studies on 3D structural prediction/analysis of intermediates that we discuss in our paper.

- [Outeiral et al. (2022)](https://academic.oup.com/bioinformatics/article/38/7/1881/6517779#394300307) *(Section 3.1 in the main paper)*
- [Huang et al. (2023)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10513300/) *(Section 3.1 in the main paper)*
- [Wang et al. (2025)](https://doi.org/10.1126/sciadv.ady2211) *(Section 4 in the main paper)*

---

## 3. The existing software that we use in our paper

This section links to the external software tools and resources used in our analyses.

- [TM-score (downloadable C++ version)](https://zhanggroup.org/TM-score/) *(Section 2 and later in the main paper)*
- [AlphaFold2 (ColabFold)](https://github.com/sokrypton/ColabFold) *(Section 3.2.1 in the main paper)*
- ["Proxy" intermediates (DynamicPSN)](https://github.com/KhaliqueN/DynamicPSN) *(Section 3.2.2 in the main paper)*
  - The original paper on "proxy" intermediates: [Newaz et al. (2022)](https://pubmed.ncbi.nlm.nih.gov/35441395/)

---

## 4. Download for 3D structures of intermediates used in our paper

You can download the 3D structural data of co-translational intermediates used in our paper: the trimmed experimentally determined structures, the trimmed AlphaFold2-predicted structures, and the "proxy" intermediates of the non-native intermediates (see the READ_ME.txt file in the .zip file for details).

**Download:** [3D_structural_data.zip](3D_structural_data.zip)
