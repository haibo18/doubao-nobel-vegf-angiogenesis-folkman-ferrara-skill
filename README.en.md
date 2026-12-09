# VEGF and Tumor Angiogenesis: The Angiogenesis Hypothesis, Vascular Endothelial Growth Factor and Anti-Angiogenic Therapy (Folkman–Ferrara)

- Date: 2026-12-09 08:09 (Asia/Shanghai)
- Field: Physiology or Medicine (tumor vascular biology / molecular angiogenesis)
- Status: Open — formal statement, NOT proved

## Background

This topic follows the angiogenesis and vascular endothelial growth factor (VEGF) line: a solid tumor cannot grow beyond millimeter scale without recruiting new capillaries to supply oxygen and nutrients and remove metabolic waste; tumors secrete pro-angiogenic factors (early termed tumor angiogenesis factor, TAF) that induce host endothelial-cell proliferation and sprouting. In 1971 Judah Folkman proposed the "tumor growth depends on angiogenesis" hypothesis and first framed blocking angiogenesis as an anticancer strategy. VEGF was later purified, cloned and identified as an endothelial-specific mitogen; antibodies, fusion proteins and small-molecule inhibitors targeting the VEGF pathway have become a class of standard therapy for solid tumors and ocular neovascular disease.

A distinction is needed: this topic focuses on the regulation of angiogenesis and VEGF-pathway targeted therapy, and it is not an already-recognized line. The 2018 Physiology or Medicine Prize honored immune-checkpoint molecules (PD-1/CTLA-4), the 2017 Chemistry Prize was cryo-electron microscopy, and the 2020 Chemistry Prize was CRISPR gene editing; the 2025 Physiology or Medicine Prize was awarded for peripheral immune tolerance (regulatory T cells), and the 2026 Prize for optogenetics. This topic avoids all of those.

**Key figures (as of this survey, none has yet received the Nobel Prize in Physiology or Medicine):**

- **Judah Folkman** (1933-02-24 – 2008-01-14): American pediatric surgeon and biologist at Harvard Medical School / Boston Children's Hospital. In 1971, in the New England Journal of Medicine, he proposed the hypothesis that tumor growth depends on new blood vessels, observing that non-vascularized tumors remain dormant below millimeter scale, and introduced anti-angiogenesis as a novel anticancer strategy; he subsequently laid the experimental foundation of tumor angiogenesis in corneal implantation, in vivo angiogenesis assays and the isolation of pro- and anti-angiogenic factors.
- **Napoleone Ferrara**: worked at Genentech for about 25 years (from 1988), and since 2013 has been a professor at the University of California, San Diego (UCSD). At Genentech he purified and identified an endothelial-specific mitogen from bovine pituitary follicular-cell conditioned medium, naming it vascular endothelial growth factor (VEGF), and cloned its cDNA; he led the translation of an anti-VEGF antibody into the clinic, producing the first approved anti-angiogenic drug. He received the 2010 Lasker–DeBakey Clinical Medical Research Award.

Representative milestone papers and facts:

- **Folkman, J.** (1971). *Tumor angiogenesis: therapeutic implications.* New England Journal of Medicine 285: 1182–1186. The hypothesis that tumor growth depends on angiogenesis and that blocking angiogenesis can restrain tumor dormancy and metastasis; the starting document of the tumor-angiogenesis field.
- **Ferrara, N., & Henzel, W. J.** (1989). *Pituitary follicular cells secrete a novel heparin-binding growth factor specific for vascular endothelial cells.* Biochemical and Biophysical Research Communications 161: 851–858. Purification from bovine pituitary follicular-cell conditioned medium of an endothelial-specific heparin-binding growth factor, i.e. VEGF.
- **Leung, D. W., Cachianes, G., Kuang, W.-J., Goeddel, D. V., & Ferrara, N.** (1989). *Vascular endothelial growth factor is a secreted angiogenic mitogen.* Science 246(4935): 1306–1309, DOI 10.1126/science.2479986. Cloning of the VEGF cDNA; the predicted amino-acid sequence is homologous to the PDGF family, establishing it as a secreted angiogenic mitogen.
- **Senger, D. R., Galli, S. J., Dvorak, A. M., Perruzzi, C. A., Harvey, V. S., & Dvorak, H. F.** (1983). *Tumor cells secrete a vascular permeability factor that promotes accumulation of ascites fluid.* Science 219: 983–985, DOI 10.1126/science.6823562. Independent identification of the tumor-derived vascular permeability factor (VPF), later shown to be the same molecule as VEGF; Keck et al. 1989 also independently cloned VPF in Science 246: 1309–1312.
- **Clinical translation**: bevacizumab (brand Avastin) is a recombinant humanized anti-VEGF monoclonal antibody; in February 2004 it was approved by the US FDA for first-line metastatic colorectal cancer (mCRC) in combination with 5-fluorouracil-based chemotherapy, the first approved anti-angiogenic drug; indications later expanded to non-small-cell lung cancer, renal cell carcinoma, glioblastoma and cervical cancer. The ocular homologous drug ranibizumab (Lucentis) is used for wet age-related macular degeneration; VEGF-pathway drugs also include VEGF-trap fusion proteins (e.g. aflibercept) and VEGFR tyrosine-kinase small-molecule inhibitors.

The research line moved from observing tumor vascular phenomena to the VEGF–VEGFR (especially VEGFR-2/KDR/Flk-1) signaling axis, hypoxia-induced HIF-1α regulation of VEGF expression (Shweiki et al. 1992, Nature 359: 843–845), and endothelial sprouting and pericyte recruitment; it extends to physiological and pathological angiogenesis in development, wound healing, the female reproductive cycle, retinopathy, rheumatoid arthritis and psoriasis.

## Proposition

The open goal recorded here is not to restate established clinical conclusions, but to organize the formalizable relations in angiogenesis regulation and the VEGF pathway as propositions to be checked later:

1. **Pro-angiogenic signal–endothelial response conditions**: under a given hypoxia, growth-factor and cytokine background, how are the conditional relations among VEGF ligand level, receptor (VEGFR-2) activation and endothelial proliferation, migration and sprouting defined; in which parameter ranges is the endothelial phenotype response reproducible.
2. **Pathway blockade and efficacy boundary**: how anti-VEGF antibodies, fusion proteins or VEGFR inhibitors affect tumor vessel density, perfusion and drug delivery; under which tumor types, stages and combination regimens measurable clinical benefit can arise; how resistance and vascular remodeling are incorporated into the model.
3. The Topic.lean file in this repository records these propositions only as a stub; the proof goal is marked with sorry and is not a completed proof.

## Expected Contribution

- Theory: provides an analyzable mechanistic framework for angiogenesis regulation and the VEGF signaling axis, supporting comparative judgments on the boundaries of pro/anti-angiogenic factors, receptors and downstream pathways in tumor and non-tumor settings.
- Applications: anti-angiogenic strategies are used in solid tumors combined with chemotherapy, targeted therapy and immunotherapy; in ophthalmology for wet age-related macular degeneration, diabetic retinopathy and neovascular glaucoma; pathway targets span antibodies, fusion proteins and small-molecule TKIs.
- Production and translation background: recombinant humanized antibodies are typically produced through CHO-cell expression, cell culture, protein-A affinity purification, viral inactivation/removal and formulation filling; this repository records only the drug class and translation background and does not claim any specific production process has been verified in this environment.
- Formalization: if the signal–response conditional relations or the blockade–efficacy boundary are later stated and proved rigorously in Lean 4 / Mathlib, this can serve as a demonstrative case for formalizing tumor vascular biology propositions.

## Limitations and Risks

- Selection nature: "likely to be awarded" is a judgment based on public visibility, citation impact and established milestones (long-term high citations, Lasker Clinical Award, broad adoption of methods and drugs); it is not a prize prediction and does not claim original research.
- Evidence boundary: benefit from anti-angiogenic therapy depends on tumor type, stage, biomarkers and combination regimen; extrapolating single-agent or early clinical results to all solid tumors and multi-center settings has limits. The VEGF pathway also has physiological functions in normal development, reproduction and healing; long-term blockade carries known adverse effects such as hypertension, proteinuria and bleeding/perforation risk. This topic records a research line and open propositions, not an empirical judgment on the performance of any specific drug or clinical regimen.
- Method disputes: angiogenesis versus vessel co-option, vascular remodeling, hypoxia and perfusion heterogeneity continue to evolve in the literature; drug classes (antibodies, fusion proteins, TKIs) differ in target coverage, pharmacokinetics and eligible populations; this repository does not present any scheme as the proved optimal strategy.
- Overlap and avoidance: the 2018 immune checkpoints, 2017 cryo-EM, 2020 CRISPR, 2025 peripheral immune tolerance (Treg) and 2026 optogenetics are already-recognized lines and are avoided; this topic focuses on angiogenesis and the VEGF pathway and is distinct in problem setting from the catalogued GLP-1, PCSK9, CAR-T, ferroptosis, inflammasome/pyroptosis and cGAS-STING repositories.
- Toolchain boundary: the cloud runtime has no Lean toolchain or Mathlib cache; lake build passing is not guaranteed, and sorry does not mean a completed proof.

## References

1. Folkman, J. (1971). *Tumor angiogenesis: therapeutic implications.* New England Journal of Medicine 285: 1182–1186; background review in PNAS. — https://www.pnas.org/doi/pdf/10.1073/pnas.0806582105
2. Leung, D. W., Cachianes, G., Kuang, W.-J., Goeddel, D. V., & Ferrara, N. (1989). *Vascular endothelial growth factor is a secreted angiogenic mitogen.* Science 246: 1306–1309 (DOI 10.1126/science.2479986; PubMed 2479986). — https://pubmed.ncbi.nlm.nih.gov/2479986/
3. Ferrara, N., & Henzel, W. J. (1989). *Pituitary follicular cells secrete a novel heparin-binding growth factor specific for vascular endothelial cells.* Biochemical and Biophysical Research Communications 161: 851–858; review in Science Translational Medicine. — https://www.science.org/doi/10.1126/scitranslmed.3003149
4. Senger, D. R., Galli, S. J., Dvorak, A. M., Perruzzi, C. A., Harvey, V. S., & Dvorak, H. F. (1983). *Tumor cells secrete a vascular permeability factor...* Science 219: 983–985 (DOI 10.1126/science.6823562). — https://pubmed.ncbi.nlm.nih.gov/31600937/
5. *Napoleone Ferrara receives the 2010 Lasker–DeBakey Clinical Award for breakthroughs in angiogenesis research.* Journal of Clinical Investigation (2010 Lasker–DeBakey Clinical Medical Research Award account). — http://content-assets.jci.org/manuscripts/45000/45092/JCI45092.v1.pdf
6. *A conversation with Napoleone Ferrara.* Journal of Clinical Investigation / PMC (2004 Avastin approval, colorectal trial and VEGF-pathway development history). — https://pmc.ncbi.nlm.nih.gov/articles/PMC4109558/
7. Genentech: *The Endurance Race* (Avastin/bevacizumab 2004 FDA approval, first-line metastatic colorectal cancer background). — https://www.gene.com/stories/the-endurance-race
8. FDA label: *AVASTIN (bevacizumab) injection*, Initial U.S. Approval 2004 (indications and approval record). — https://nctr-crs.fda.gov/fdalabel/services/spl/set-ids/939b5d1f-9fb2-4499-80ef-0607aa6b114e/spl-doc
9. *Ten years of anti-vascular endothelial growth factor therapy.* Nature Reviews Drug Discovery (ten-year review of anti-VEGF therapy in oncology and ophthalmology). — https://www.nature.com/articles/nrd.2015.17
10. Judah Folkman biography and dates (1933–2008, tumor angiogenesis research). — http://www.shturl.cc/ff37ebbbd99a1683f5a7378f09e3730d

## Repository Structure

- README.md: Chinese summary (this file).
- README.en.md: English summary, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily; candidateStatement and theorem candidate, sorry marks the open goal).
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib named NobelDaily.
- lean-toolchain: pinned toolchain leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores the .lake build directory, olean/ilean intermediate files and lake-manifest.json.
- CHANGELOG.md: version changelog (bilingual).

## License

The code and documentation in this repository are licensed under Apache-2.0; copyright of the papers and works listed in References belongs to their original authors and publishers.
