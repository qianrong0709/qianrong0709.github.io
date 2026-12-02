---
layout: blog-post
title: "Peptide Notes 01: IL-24 and Short-Peptide Design"
date: 2026-12-02 08:00:00 +0800
permalink: /blog/il24-peptide-learning-01/
lang: en
translation_key: il24-peptide-learning-01
blog_category: paper
series: "Peptide Learning Notes"
excerpt: "Two papers explain IL-24 and Th17 feedback, clarifying what the experiments establish and what remains to be tested in short-peptide design."
tags: ["Peptides", "IL-24", "Paper notes", "Learning journal"]
minimal_meta: true
author_profile: true
read_time: false
comments: false
share: false
related: false
analytics: false
---

I want to explore whether a short peptide could retain a specific function of IL-24. These two papers cover IL-24 biology and its regulation of Th17 cells.

The effect I am interested in is **reducing IL-17F and GM-CSF while preserving cell viability.** The papers show effects of recombinant IL-24 in defined systems, but do not establish that a short peptide can reproduce them.

## 1. What does each paper contribute?

| Paper | Type and question | Why I am reading it |
| --- | --- | --- |
| Zhong, Zhang and Chong, 2022, *Interleukin-24 Immunobiology and Its Roles in Inflammatory Diseases* | A review of how IL-24 affects different cells and inflammatory diseases. | To understand the broader biology without reducing IL-24 to a single “anti-inflammatory molecule.” |
| Chong et al., 2020, *The Cytokine IL-17A Limits Th17 Pathogenicity via a Negative Feedback Loop Driven by Autocrine Induction of IL-24* | An experimental study asking whether IL-17A induces IL-24 to limit pathogenic Th17 responses. | To follow the causal evidence and identify a specific functional outcome that could guide further research. |

## 2. A few concepts to establish first

| Term | A useful starting point |
| --- | --- |
| Peptide and protein | Both consist of linked amino acid residues. Function depends on sequence, but also on folding, chemical modifications and the surrounding environment. There is no single length boundary between a short peptide and a protein that applies in every context. |
| Cytokine | A protein involved in communication between cells. IL-24 is a cytokine. |
| Receptor | Part of the cell's signal-receiving machinery. Binding of a signaling protein can initiate changes inside the cell. |
| Th17 cell | A type of helper T cell commonly characterized by IL-17A production. It can also produce molecules such as IL-17F and GM-CSF. Th17 refers to a cell type; IL-17A is a molecule. |
| Autocrine signaling | A signal produced by a cell feeds back onto that cell. Paracrine signaling primarily acts on nearby cells. |
| NF-κB | A family of transcription factors that regulate gene expression. The experimental paper examines how its p65 subunit helps induce IL-24 expression. |
| SOCS1 and SOCS3 | Regulatory proteins involved in limiting cytokine signaling. As a first approximation, think of them as parts of the cell's signaling brakes. |
| EAU and EAE | Experimental autoimmune uveitis and experimental autoimmune encephalomyelitis, respectively. These are animal disease models, not direct equivalents of human disease. |

Two common labels also help when reading the figures. **WT**, or wild type, is the reference genotype used here. **Il17a−/−** indicates deletion of the corresponding gene. **rIL-24** means recombinant IL-24 protein added in the experiment.

## 3. The review: what is IL-24, and why is “anti-inflammatory” not enough?

### 3.1 A signaling protein with a size and a shape

IL-24, also called MDA-7, belongs to the IL-10 family. The review describes a human precursor containing 206 amino acid residues. Removal of a 51-residue signal peptide leaves a mature form of 155 residues. The signal peptide helps direct the protein into the secretory pathway; it is not a short fragment that remains behind to perform all of the protein's functions. [Zhong et al., 2022, p.1]

An amino acid sequence is a chain that can fold. After folding, regions far apart in the sequence may sit next to each other and form a functional surface. **Shortening a protein can therefore change its shape and interactions as well as its length.**

### 3.2 Extracellular IL-24 signaling involves two receptor chains

The review describes two receptor combinations:

- **IL-20RA + IL-20RB**, the type I IL-20 receptor complex.
- **IL-22RA1 + IL-20RB**, the type II IL-20 receptor complex.

Other papers use the names IL-20R1, IL-20R2 and IL-22R1 for IL-20RA, IL-20RB and IL-22RA1, respectively. Both complexes include IL-20RB. [Zhong et al., 2022, pp.1–2, Fig.1]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/il24-original-figure1.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Figure 1 from the review: the two IL-24 receptor complexes and intracellular signaling"><img src="{{ '/images/blog/il24-peptide-learning-01/il24-original-figure1.png' | relative_url }}" alt="Figure 1 from the review: the two IL-24 receptor complexes and intracellular signaling" width="1015" height="521" loading="lazy" /></a>
  <figcaption>Figure 1: Zhong et al., 2022, Fig.1, CC BY 4.0. The two IL-24 receptor complexes and downstream signaling; surrounding text has been cropped.</figcaption>
</figure>

IL-24 must form a signaling-competent complex with its receptors. For peptide design, **binding one receptor chain does not establish activation of the receptor system.**

### 3.3 The same cytokine can have different effects in different settings

The review does not conclude that more IL-24 is always better. It describes a regulatory molecule whose effects depend on the cell type and disease environment.

| Setting | Findings discussed in the review | An important qualification |
| --- | --- | --- |
| Psoriasis and some forms of allergic skin inflammation | IL-24 can contribute to inflammatory responses in epithelial cells. | Increasing IL-24 signaling may be unhelpful in these settings. |
| Rheumatoid arthritis | Elevated expression in relevant patient tissues is associated with inflammatory cell recruitment. | Some animal studies block a shared receptor pathway; their effects cannot all be attributed specifically to IL-24. |
| Inflammatory bowel disease | The literature includes epithelial protection and mucus-related findings, as well as tissue remodeling and disease-promoting effects of shared receptor signaling. | This does not establish IL-24 as a treatment for bowel inflammation. |
| Th17-associated models of neurological and ocular inflammation | IL-24 can restrain some pathogenic Th17 responses. | Key evidence comes from cells and animals; this is the focus of the second paper. |
| Liver injury and fibrosis | Mouse studies support a protective effect. | This cannot be directly extended to human treatment or fibrosis in every organ. |
| Systemic lupus erythematosus | Studies of circulating IL-24 in patients give inconsistent associations. | The review cannot provide a single, settled conclusion. |

*Source: Zhong et al., 2022, Sections 3.1–3.8, pp.5–7.*

At the cellular level, the review also covers B-cell proliferation and differentiation, NK-cell regulation in a particular pregnancy setting, and macrophage states. These findings show that IL-24 has broad effects, but they do not add up to a general “boost to immunity.” For example, cooperation between IL-24 and IL-4 in promoting an M2 macrophage program is not necessarily beneficial: the cited pulmonary fibrosis study found that IL-24 deficiency protected mice. [Zhong et al., 2022, Sections 2.2–2.4; [S4, original study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027679/)]

## 4. The experimental paper: why did removing a proinflammatory molecule fail to clearly reduce disease?

Th17 cells produce IL-17A, which promotes inflammation in many settings. It seems reasonable to expect that removing it would reduce disease caused by these cells. Yet in particular mouse uveitis models, the authors found that **Th17 cells lacking IL-17A could still cause disease, while producing more IL-17F and GM-CSF.** [Chong et al., 2020, Figs.1–2, pp.385–388]

The authors proposed and progressively tested another relationship: alongside its effects on other tissues, IL-17A can act back on Th17 cells, induce IL-24, and limit part of their inflammatory program. Losing IL-17A may also remove this regulatory pathway.

This does not make IL-17A universally beneficial or negate its inflammatory actions in other diseases. The paper examines **a dual role in specific cells and models**.

## 5. Reading Figures 1–7 as a sequence of questions

### Step 1: establish the observation (Fig.1)

The authors compared mice and Th17 cells with and without IL-17A. In addition to examining spontaneous ocular inflammation, they transferred cultured cells into recipient mice and compared their ability to cause disease.

IL-17A deficiency did not clearly eliminate disease in this system, while outputs including IL-17F and GM-CSF increased. The absence of IL-17A was therefore not equivalent to the absence of pathogenic activity. [Chong et al., 2020, Fig.1, p.386]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure1.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Ocular inflammation and Th17 cytokines in IL-17A-deficient mice"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure1.webp' | relative_url }}" alt="Ocular inflammation and Th17 cytokines in IL-17A-deficient mice" width="1620" height="1920" loading="lazy" /></a>
  <figcaption>Figure 2: Chong et al., 2020, Fig.1A–D. Start with disease scores in A and B: these comparisons did not detect a significant reduction after IL-17A deletion. Then examine the cytokine changes in C and D; significance differs across comparisons.</figcaption>
</figure>

### Step 2: can the regulation occur within the T-cell population? (Fig.2)

The authors next isolated naive T cells and induced them to differentiate toward a Th17 state. Similar changes occurred even without other cell types in the culture.

They also detected the IL-17A receptor chains IL-17RA and IL-17RC. Receptor-blocking experiments, particularly the results for IL-17RA, together with addition of IL-17A to IL-17A-deficient cultures, supported feedback onto Th17 cells. [Chong et al., 2020, Fig.2, pp.387–388]

**These are IL-17A receptors, not IL-24 receptors.** Their similar names make this an easy distinction to miss.

### Step 3: identify IL-24 as a candidate mediator (Fig.3)

RNA sequencing compared gene expression in the two Th17 populations and led the authors to investigate IL-24 further. Normal Th17 cells could produce IL-24; its expression fell when IL-17A was absent or blocked. T cells recovered from ocular tissue supported the same relationship. [Chong et al., 2020, Fig.3, p.389]

At this stage, IL-24 was a promising candidate. Correlated changes did not yet establish a regulatory role, so the next experiments removed it and added it back.

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure3.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: RNA sequencing and validation of IL-24 expression"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure3.webp' | relative_url }}" alt="RNA sequencing and validation of IL-24 expression" width="1260" height="1675" loading="lazy" /></a>
  <figcaption>Figure 3: Chong et al., 2020, Fig.3A–E. A identifies IL-24 among expression differences; B–D follow up with RNA, protein and receptor-blocking experiments; E examines T cells from ocular tissue. IL-24 is a candidate mediator at this stage; subsequent experiments test its function.</figcaption>
</figure>

### Step 4: does IL-24 alter function? (Fig.4)

Adding recombinant IL-24 to IL-17A-deficient Th17 cultures suppressed the elevated IL-17F and GM-CSF response. Conversely, neutralizing IL-24, deleting its gene, or reducing its expression with siRNA increased these outputs. [Chong et al., 2020, Fig.4A–C and F, pp.388–391]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4a.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Figure 4A of the experimental paper: recombinant IL-24 reduces the proportions of IL-17F-positive and GM-CSF-positive cells"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4a.png' | relative_url }}" alt="Figure 4A of the experimental paper: recombinant IL-24 reduces the proportions of IL-17F-positive and GM-CSF-positive cells" width="367" height="294" loading="lazy" /></a>
  <figcaption>Figure 4: Chong et al., 2020, right-hand plots of Fig.4A. Groups are wild type, IL-17A-deficient, and deficient with added IL-24. The axes show cytokine-positive cell proportions; both decrease after IL-24 supplementation. Error bars show SEM.</figcaption>
</figure>

The authors then examined effects in animals. Reducing IL-24 in the transferred cells increased disease severity. Giving recombinant IL-24 to mice receiving IL-17A-deficient Th17 cells lowered disease scores. [Chong et al., 2020, Fig.4G–H]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4gh.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Figures 4G and 4H: animal experiments with reduced IL-24 expression in donor cells or supplementation with recombinant IL-24"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4gh.png' | relative_url }}" alt="Figures 4G and 4H: animal experiments with reduced IL-24 expression in donor cells or supplementation with recombinant IL-24" width="374" height="566" loading="lazy" /></a>
  <figcaption>Figure 5: Chong et al., 2020, Fig.4G–H. G: reducing IL-24 in transferred cells worsens disease. H: recombinant IL-24 lowers disease scores. These are separate experiments with at least seven mice per group; error bars show SEM.</figcaption>
</figure>

**The treatment was recombinant IL-24 protein, not a newly designed short peptide.** The methods also mention antigenic peptides such as IRBP and MOG, which were used to establish the models or stimulate cells. They were not short-peptide substitutes for IL-24. [Chong et al., 2020, STAR Methods, e1–e4]

These complementary removal and add-back experiments provide stronger evidence than expression correlations alone. They still do not identify a segment of IL-24 that is sufficient to retain the effect.

### Step 5: how does IL-17A induce IL-24? (Figs.5–6)

Figure 5 shows that IL-17A stimulation activates NF-κB signaling and drives p65 into the nucleus. Figure 6 goes further: the authors examine p65 binding to the Il24 promoter, then use reporter constructs and binding-site mutations to test the contribution of those sites to gene expression. [Chong et al., 2020, Figs.5–6, pp.391–393]

A promoter is a region that helps control a gene's expression. A reporter gene provides a measurable readout of that control region's activity. Together, these experiments move beyond the observation that IL-17A and IL-24 change together and support a testable regulatory route between them.

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure5.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: IL-17A induces NF-kappaB activation and p65 nuclear translocation"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure5.webp' | relative_url }}" alt="IL-17A induces NF-kappaB activation and p65 nuclear translocation" width="1615" height="2205" loading="lazy" /></a>
  <figcaption>Figure 6: Chong et al., 2020, Fig.5A–D. A compares IL-24 output after pathway inhibition; B–D examine p65 activation and entry into the nucleus. The upstream signal examined here is IL-17A.</figcaption>
</figure>

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure6.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: p65 binding to the Il24 promoter and reporter assays"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure6.webp' | relative_url }}" alt="p65 binding to the Il24 promoter and reporter assays" width="1555" height="1615" loading="lazy" /></a>
  <figcaption>Figure 7: Chong et al., 2020, Fig.6A–D. A marks predicted binding sites; B tests p65 binding to promoter regions; C and D measure promoter reporter activity. Nfkb1 and Nfkb2 label two sites here; changing the sites affects reporter activity.</figcaption>
</figure>

### Step 6: is a similar pattern present in human cells? (Fig.7)

The authors obtained naive CD4 T cells from healthy donors and induced Th17 differentiation in culture. Blocking IL-17A reduced IL-24 and increased IL-17F and GM-CSF. Adding recombinant IL-24 suppressed the increase in the latter two outputs. [Chong et al., 2020, Fig.7, pp.391 and 394]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure7.png' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Figure 7: the IL-17A–IL-24 regulatory response in cells from healthy human donors"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure7.png' | relative_url }}" alt="Figure 7: the IL-17A–IL-24 regulatory response in cells from healthy human donors" width="836" height="1200" loading="lazy" /></a>
  <figcaption>Figure 8: Chong et al., 2020, Fig.7A–F. C and D: blocking IL-17A raises inflammatory outputs and lowers IL-24. E: adding IL-24 reduces those outputs. F: IL-17A itself is not significantly reduced. Sample sizes vary: A/C, n=4; B/E, n=5; F, n=6; D protein and RNA measurements, n=6 and n=8.</figcaption>
</figure>

The human-cell results strengthen the relevance of this pathway to human biology. **An experiment in cultured cells from healthy donors is still not a treatment trial in patients.**

## 6. Connecting the evidence without erasing the open questions

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/th17-loop-en.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: A schematic of the IL-17A–IL-24 pathway regulating Th17 outputs, with its evidence limits"><img src="{{ '/images/blog/il24-peptide-learning-01/th17-loop-en.svg' | relative_url }}" alt="A schematic of the IL-17A–IL-24 pathway regulating Th17 outputs, with its evidence limits" width="1000" height="930" loading="lazy" /></a>
  <figcaption>Figure 9: Schematic based on Figs.2–6 of the experimental study. Arrows indicate regulatory direction; the dashed IL-24–SOCS connection represents functional evidence with intermediate mechanisms still unresolved.</figcaption>
</figure>

**First, the main suppressed outputs are IL-17F and GM-CSF; this should not be rewritten as “IL-24 suppresses IL-17A.”** IL-17A is the upstream inducing signal in this circuit. In human cells, Fig.7F did not show a significant reduction in IL-17A after IL-24 supplementation. Additional indirect influences can operate in vivo, so the culture result should not be generalized without limits. [Chong et al., 2020, pp.391 and 394]

**Second, the evidence for SOCS1 and SOCS3 is not identical.** Knockdown experiments support their involvement, but adding IL-24 restored Socs3 expression in Fig.4D without similarly restoring Socs1. The appropriate summary is that the suppressive effect involves SOCS1/SOCS3, rather than that every experiment shows IL-24 increasing the expression of both. [Chong et al., 2020, Fig.4D–E]

**Third, the extracellular receptor route is not fully resolved.** The discussion reports IL-20R1 and IL-20R2 expression in the studied Th17 cells, while IL-22R1, the alternative partner, was not detected. Receptor expression alone does not establish functional necessity: the paper did not directly demonstrate that the suppressive effect requires IL-20RA/IL-20RB by blocking or deleting those chains. The effects of externally added IL-24 support the relevance of an extracellular route, but the authors retain the possibility that part of the circuit operates intracellularly. The contribution of paracrine signaling also remains unresolved. [Chong et al., 2020, Discussion, pp.391 and 393]

The authors also report the lack of a T-cell-specific IL-17RA conditional knockout in the required genetic background, no further microbiome analysis, and incomplete IL-22 measurements. [Chong et al., 2020, p.395]

## 7. What do these papers tell us about an IL-24-like short peptide?

The review reminds me that IL-24 has multiple effects, not only the one I might want to reproduce. The experimental paper provides a specific function to investigate further: **limiting IL-17F and GM-CSF outputs under certain Th17 conditions.**

That is more precise than making a molecule “just like IL-24,” but it is also distinct from an antitumor effect. The second paper studies immune regulation. It does not establish antitumor activity for a candidate peptide. If cancer treatment is the intended goal, the supporting studies, cell models and outcome measures must be chosen accordingly.

### “The same function” can mean at least three things

| Meaning of “the same” | What would need to be shown? | What would not be sufficient? |
| --- | --- | --- |
| The same binding partner | Credible evidence that the candidate interacts with a relevant IL-24 receptor. | A favorable docking score or plausible predicted structure. |
| A similar signaling mechanism | The expected response in appropriate cells, with evidence for the relevant receptor dependence. | Binding to one receptor chain alone. |
| A similar final phenotype | Reproduction of the desired effect under defined conditions, such as lower IL-17F and GM-CSF. | A reduced readout without ruling out cell death or broad functional impairment. |

These levels can reinforce each other, but they are not interchangeable. A peptide producing a similar phenotype might act through another pathway. A peptide binding the same receptor might block signaling or have little functional effect.

### Why not simply cut out a piece of IL-24?

Imagine the intact protein as a component with several contact surfaces. A small fragment might preserve some contact residues while losing its original shape, another contact surface, or the ability to position receptors appropriately.

Structures of IL-24 bound to two receptor chains are available, including 6DF3, reported in 2018. However, this is the **type II IL-22RA1 + IL-20RB complex**, whereas the receptor-expression findings in the Th17 study point toward the type I combination. The structure is informative, but it cannot automatically be treated as the chosen target system for a Th17-directed design. [[S1, structural study](https://pmc.ncbi.nlm.nih.gov/articles/PMC6143405/); Chong et al., 2020, Discussion]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/receptor-context-en.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Type I and type II IL-24 receptors and their evidence context"><img src="{{ '/images/blog/il24-peptide-learning-01/receptor-context-en.svg' | relative_url }}" alt="Type I and type II IL-24 receptors and their evidence context" width="560" height="1140" loading="lazy" /></a>
  <figcaption>Figure 10: Receptor composition: both combinations share IL-20RB. The Th17 study detected type I subunits, whereas 6DF3 describes the type II complex. Shapes do not represent molecular geometry. Based on Zhong et al. (2022), Chong et al. (2020) and Lubkowski et al. (2018).</figcaption>
</figure>

## 8. Have shorter IL-24 fragments been studied?

Yes, but they do not yet complete the evidence chain above. The following additional studies help frame the design question; **their findings are separate from those established in the two main papers**.

| Fragment | What did the original study examine? | What does it mean for this question? |
| --- | --- | --- |
| M1: residues 76–105 of the human IL-24 precursor, 30 residues | Ma et al. chemically synthesized the peptide and studied viability changes and antibody-blocking effects in selected tumor cells. | It provides a reason to investigate short fragments. It does not demonstrate regulation of Th17 IL-17F/GM-CSF or establish receptor agonism. |
| M4: residues 104–206, 103 residues | Gupta et al., in 2006, studied an intracellularly expressed truncated construct involving the endoplasmic reticulum, BiP/GRP78 and tumor-cell effects. | Its length, delivery and mechanistic setting differ. The results do not show that an externally added short peptide can reproduce the extracellular actions of IL-24. |

*Sources: [S2, the M1 study](https://www.spandidos-publications.com/10.3892/or.2014.3589) and [S3, the M4 study](https://doi.org/10.1158/0008-5472.CAN-06-0577). Residue numbers refer to the human IL-24 precursor. Later work also examined M4 fusion proteins; this table describes the experimental context of the 2006 paper.*

These are useful reading leads, not ready-made positive controls for the immune-regulatory function we want. **Tumor-cell viability changes, IL-24 receptor agonism and Th17 regulation each require their own evidence.**

## 9. What should we establish next?

**Define the functional goal first.** Following the second paper, a provisional goal could be: “Find a smaller molecule that reduces IL-17F and GM-CSF in a selected Th17 system while preserving basic cell viability.” The disease application, human or mouse model, and intended scope of action still need to be specified.

**Establish a reference response.** Active recombinant IL-24 matched to the target species should produce a reproducible effect under the chosen conditions. If the reference protein itself does not give the expected response, a negative result for a candidate peptide will be difficult to interpret. A functional benchmark comes before the shortest possible sequence.

**Connect the receptor and structural evidence.** Determine which receptors the cells express and what supports their role in the desired effect. Then examine relevant complex structures, contact residues and reported fragments. If the effect requires a large interface or several contact surfaces, conformationally constrained peptides, larger peptides or small protein scaffolds may also be worth considering. Evidence should guide how far the molecule can be shortened.

**Then generate and evaluate candidates.** AI can help propose sequences and assess possible structures and physicochemical properties. Those predictions do not substitute for functional validation. Even if a candidate lowers a cytokine readout, genuine regulation must be distinguished from fewer cells or impaired viability, and the mechanism must be investigated further.

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/peptide-evidence-en.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="View full-size image: Peptide stability, receptor binding, activation, cellular effects and model outcomes"><img src="{{ '/images/blog/il24-peptide-learning-01/peptide-evidence-en.svg' | relative_url }}" alt="Peptide stability, receptor binding, activation, cellular effects and model outcomes" width="560" height="1440" loading="lazy" /></a>
  <figcaption>Figure 11: Exploring a receptor-mediated peptide requires separate evidence for stability, binding, activation and functional effects. Arrows indicate a sequence of checks; success at one step does not guarantee the next.</figcaption>
</figure>

## Papers and further reading

- **R: Review.** Zhong Y, Zhang X, Chong W. *Interleukin-24 Immunobiology and Its Roles in Inflammatory Diseases*. International Journal of Molecular Sciences. 2022;23:627. [DOI: 10.3390/ijms23020627](https://doi.org/10.3390/ijms23020627).
- **P: Experimental study.** Chong WP, et al. *The Cytokine IL-17A Limits Th17 Pathogenicity via a Negative Feedback Loop Driven by Autocrine Induction of IL-24*. Immunity. 2020;53:384–397.e5. [DOI: 10.1016/j.immuni.2020.06.022](https://doi.org/10.1016/j.immuni.2020.06.022).
- **S1: Structural context.** Lubkowski J, et al. *Crystal Structure of the Labile Complex of IL-24 with the Extracellular Domains of IL-22R1 and IL-20R2*. Journal of Immunology. 2018;201:2082–2093. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC6143405/); [structure 6DF3](https://www.rcsb.org/structure/6DF3).
- **S2: The M1 fragment.** Ma Q, et al. *A novel human interleukin-24 peptide created by computer-guided design contributes to suppression of proliferation in esophageal squamous cell carcinoma Eca-109 cells*. Oncology Reports. 2015;33:193–200. Published online in 2014. [Original study, DOI: 10.3892/or.2014.3589](https://www.spandidos-publications.com/10.3892/or.2014.3589).
- **S3: The M4 construct.** Gupta P, et al. *BiP/GRP78 Is an Intracellular Target for MDA-7/IL-24 Induction of Cancer-Specific Apoptosis*. Cancer Research. 2006;66:8182–8191. [DOI: 10.1158/0008-5472.CAN-06-0577](https://doi.org/10.1158/0008-5472.CAN-06-0577).
- **S4: Context dependence in pulmonary fibrosis.** Rao LZ, et al. *IL-24 deficiency protects mice against bleomycin-induced pulmonary fibrosis by repressing IL-4-induced M2 program in macrophages*. Cell Death & Differentiation. 2021;28:1270–1283. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027679/).
