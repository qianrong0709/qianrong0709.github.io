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

I started learning about peptide design with a specific question: **could a short peptide do some of the work that IL-24 does?**

Before asking which sequence to generate, I need to understand what IL-24 is, how it affects cells, and what it would mean for another molecule to have the “same function.”

The two papers I read today fit together well. One surveys the biology of IL-24; the other investigates how it limits an inflammatory response in a particular immune cell population. Together, they helped me turn my initial idea into a more precise question:

> Could a molecule smaller than IL-24 retain one of its effects on Th17 cells under defined conditions, such as reducing IL-17F and GM-CSF? If so, would it act through the same receptors and mechanism?

This is a research question worth exploring. **The papers provide a biological reason to investigate it, but neither demonstrates that a short peptide can already achieve it.**

## 1. What does each paper contribute?

| Paper | Type and question | Why I am reading it |
| --- | --- | --- |
| Zhong, Zhang and Chong, 2022, *Interleukin-24 Immunobiology and Its Roles in Inflammatory Diseases* | A review of how IL-24 affects different cells and inflammatory diseases. | To understand the broader biology without reducing IL-24 to a single “anti-inflammatory molecule.” |
| Chong et al., 2020, *The Cytokine IL-17A Limits Th17 Pathogenicity via a Negative Feedback Loop Driven by Autocrine Induction of IL-24* | An experimental study asking whether IL-17A induces IL-24 to limit pathogenic Th17 responses. | To follow the causal evidence and identify a specific functional outcome that could guide further research. |

The review cites the experimental study. They therefore offer **a broad view of the field and a closer examination of one mechanism**, rather than two independent experimental confirmations of the same finding. [R, Sections 2.1 and 3.5; P]

I use **R** for the review and **P** for the experimental paper. Page references follow the printed journal pagination. In P, the graphical abstract precedes the article, so printed page 384 is PDF page 2. Links to both papers are included below.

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

IL-24, also called MDA-7, belongs to the IL-10 family. The review describes a human precursor containing 206 amino acid residues. Removal of a 51-residue signal peptide leaves a mature form of 155 residues. The signal peptide helps direct the protein into the secretory pathway; it is not a short fragment that remains behind to perform all of the protein's functions. [R, p.1]

An amino acid sequence is a chain that can fold. After folding, regions far apart in the sequence may sit next to each other and form a functional surface. **Shortening a protein can therefore change its shape and interactions as well as its length.**

### 3.2 Extracellular IL-24 signaling involves two receptor chains

The review describes two receptor combinations:

- **IL-20RA + IL-20RB**, the type I IL-20 receptor complex.
- **IL-22RA1 + IL-20RB**, the type II IL-20 receptor complex.

Other papers use the names IL-20R1, IL-20R2 and IL-22R1 for IL-20RA, IL-20RB and IL-22RA1, respectively. Both complexes include IL-20RB. [R, pp.1–2, Fig.1]

![Figure 1 from the review: the two IL-24 receptor complexes and intracellular signaling]({{ '/images/blog/il24-peptide-learning-01/il24-original-figure1.png' | relative_url }})

*Figure 1 | From Zhong et al., 2022, Fig.1, PDF page 2; surrounding text has been cropped. This is a signaling schematic, not a molecular structure. The source article is licensed under CC BY 4.0. Both receptor combinations transmit extracellular signals into the cell, affecting gene expression through processes including JAK–STAT signaling.*

The receptors can be pictured as a receiving device with two components. When IL-24 forms an appropriate complex with them, signaling can proceed inside the cell. This analogy suggests a design challenge: **a peptide that contacts one component may still fail to produce the required response from the complete receptor system.** That is a design inference to test experimentally.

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

*Source: R, Sections 3.1–3.8, pp.5–7. This table condenses the review's discussion; it is not an update on current clinical practice.*

At the cellular level, the review also covers B-cell proliferation and differentiation, NK-cell regulation in a particular pregnancy setting, and macrophage states. These findings show that IL-24 has broad effects, but they do not add up to a general “boost to immunity.” For example, cooperation between IL-24 and IL-4 in promoting an M2 macrophage program is not necessarily beneficial: the cited pulmonary fibrosis study found that IL-24 deficiency protected mice. [R, Sections 2.2–2.4; [S4, original study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027679/)]

**The design objective should be to preserve a desired effect, rather than reproduce every action of IL-24 indiscriminately.**

## 4. The experimental paper: why did removing a proinflammatory molecule fail to clearly reduce disease?

The second paper begins with an apparently unexpected observation.

Th17 cells produce IL-17A, which promotes inflammation in many settings. It seems reasonable to expect that removing it would reduce disease caused by these cells. Yet in particular mouse uveitis models, the authors found that **Th17 cells lacking IL-17A could still cause disease, while producing more IL-17F and GM-CSF.** [P, Figs.1–2, pp.385–388]

Had the initial expectation focused on one output while overlooking the cell's ability to adjust its other outputs?

The authors proposed and progressively tested another relationship: alongside its effects on other tissues, IL-17A can act back on Th17 cells, induce IL-24, and limit part of their inflammatory program. Losing IL-17A may also remove this regulatory pathway.

This does not make IL-17A universally beneficial or negate its inflammatory actions in other diseases. The paper examines **a dual role in specific cells and models**.

## 5. Reading Figures 1–7 as a sequence of questions

On a first reading, memorizing every antibody and gene is less useful than asking what each figure establishes, what alternative explanation it addresses, and why the next experiment is needed.

### Step 1: establish the observation (Fig.1)

The authors compared mice and Th17 cells with and without IL-17A. In addition to examining spontaneous ocular inflammation, they transferred cultured cells into recipient mice and compared their ability to cause disease.

IL-17A deficiency did not clearly eliminate disease in this system, while outputs including IL-17F and GM-CSF increased. The absence of IL-17A was therefore not equivalent to the absence of pathogenic activity. [P, Fig.1, p.386]

### Step 2: can the regulation occur within the T-cell population? (Fig.2)

The authors next isolated naive T cells and induced them to differentiate toward a Th17 state. Similar changes occurred even without other cell types in the culture.

They also detected the IL-17A receptor chains IL-17RA and IL-17RC. Receptor-blocking experiments, particularly the results for IL-17RA, together with addition of IL-17A to IL-17A-deficient cultures, supported feedback onto Th17 cells. [P, Fig.2, pp.387–388]

**These are IL-17A receptors, not IL-24 receptors.** Their similar names make this an easy distinction to miss.

### Step 3: identify IL-24 as a candidate mediator (Fig.3)

RNA sequencing compared gene expression in the two Th17 populations and led the authors to investigate IL-24 further. Normal Th17 cells could produce IL-24; its expression fell when IL-17A was absent or blocked. T cells recovered from ocular tissue supported the same relationship. [P, Fig.3, p.389]

At this stage, IL-24 was a promising candidate. Correlated changes did not yet establish a regulatory role, so the next experiments removed it and added it back.

### Step 4: does IL-24 alter function? (Fig.4)

This set of experiments comes closest to the biological effect behind my design question.

Adding recombinant IL-24 to IL-17A-deficient Th17 cultures suppressed the elevated IL-17F and GM-CSF response. Conversely, neutralizing IL-24, deleting its gene, or reducing its expression with siRNA increased these outputs. [P, Fig.4A–C and F, pp.388–391]

![Figure 4A of the experimental paper: recombinant IL-24 reduces the proportions of IL-17F-positive and GM-CSF-positive cells]({{ '/images/blog/il24-peptide-learning-01/immunity-figure4a.png' | relative_url }})

*Figure 2 | Summary plots from the right side of Chong et al., 2020, Fig.4A, printed p.390 / PDF page 8. The groups are wild type, IL-17A-deficient, and IL-17A-deficient with added IL-24. The vertical axes show the proportions of cells positive for each cytokine, not tumor inhibition or disease cure rates. The original figure reports mean ± SEM; the in vitro results in this figure set come from at least three independent experiments. See the original legend for statistical details.*

The authors then examined effects in animals. Reducing IL-24 in the transferred cells increased disease severity. Giving recombinant IL-24 to mice receiving IL-17A-deficient Th17 cells lowered disease scores. [P, Fig.4G–H]

![Figures 4G and 4H: animal experiments with reduced IL-24 expression in donor cells or supplementation with recombinant IL-24]({{ '/images/blog/il24-peptide-learning-01/immunity-figure4gh.png' | relative_url }})

*Figure 3 | Chong et al., 2020, Fig.4G–H, printed p.390 / PDF page 8. G and H are separate experiments with different observation times; they should not be read as one continuous timeline. Results combine two experiments with at least seven mice per group. Error bars represent SEM, and the original analysis used two-way ANOVA with Dunnett's correction for multiple-group comparisons. The lower scores in H indicate improvement in this model, not a cure.*

**The treatment was recombinant IL-24 protein, not a newly designed short peptide.** The methods also mention antigenic peptides such as IRBP and MOG, which were used to establish the models or stimulate cells. They were not short-peptide substitutes for IL-24. [P, STAR Methods, e1–e4]

These complementary removal and add-back experiments provide stronger evidence than expression correlations alone. They still do not identify a segment of IL-24 that is sufficient to retain the effect.

### Step 5: how does IL-17A induce IL-24? (Figs.5–6)

Figure 5 shows that IL-17A stimulation activates NF-κB signaling and drives p65 into the nucleus. Figure 6 goes further: the authors examine p65 binding to the Il24 promoter, then use reporter constructs and binding-site mutations to test the contribution of those sites to gene expression. [P, Figs.5–6, pp.391–393]

A promoter is a region that helps control a gene's expression. A reporter gene provides a measurable readout of that control region's activity. Together, these experiments move beyond the observation that IL-17A and IL-24 change together and support a testable regulatory route between them.

### Step 6: is a similar pattern present in human cells? (Fig.7)

The authors obtained naive CD4 T cells from healthy donors and induced Th17 differentiation in culture. Blocking IL-17A reduced IL-24 and increased IL-17F and GM-CSF. Adding recombinant IL-24 suppressed the increase in the latter two outputs. [P, Fig.7, pp.391 and 394]

![Figure 7: the IL-17A–IL-24 regulatory response in cells from healthy human donors]({{ '/images/blog/il24-peptide-learning-01/immunity-figure7.png' | relative_url }})

*Figure 4 | Chong et al., 2020, Fig.7A–F, printed p.394 / PDF page 12. Start with C and D: blocking IL-17A increases downstream inflammatory outputs and reduces IL-24. Then E shows the reduction in outputs after IL-24 is added. Finally, F shows no significant suppression of IL-17A itself in this experiment. The methods describe 14 healthy donors in total, but sample sizes differ across panels: A/C, n=4; B/E, n=5; F, n=6; and the protein and RNA measurements in D, n=6 and n=8, respectively. The legend reports paired t tests or one-way ANOVA; F is not significant.*

The human-cell results strengthen the relevance of this pathway to human biology. **An experiment in cultured cells from healthy donors is still not a treatment trial in patients.**

## 6. Connecting the evidence without erasing the open questions

![A schematic of the IL-17A–IL-24 pathway regulating Th17 outputs, with its evidence limits]({{ '/images/blog/il24-peptide-learning-01/th17-loop-en.svg' | relative_url }})

*Figure 5 | A reading schematic based on Figs.2–6 of the experimental paper. Arrows indicate regulatory direction, not necessarily direct molecular contact. The dashed connection from IL-24 toward SOCS denotes functional evidence while leaving intermediate mechanisms to be resolved.*

There are three particularly easy mistakes to make when drawing this pathway.

**First, the main suppressed outputs are IL-17F and GM-CSF; this should not be rewritten as “IL-24 suppresses IL-17A.”** IL-17A is the upstream inducing signal in this circuit. In human cells, Fig.7F did not show a significant reduction in IL-17A after IL-24 supplementation. Additional indirect influences can operate in vivo, so the culture result should not be generalized without limits. [P, pp.391 and 394]

**Second, the evidence for SOCS1 and SOCS3 is not identical.** Knockdown experiments support their involvement, but adding IL-24 restored Socs3 expression in Fig.4D without similarly restoring Socs1. The appropriate summary is that the suppressive effect involves SOCS1/SOCS3, rather than that every experiment shows IL-24 increasing the expression of both. [P, Fig.4D–E]

**Third, the extracellular receptor route is not fully resolved.** The discussion reports IL-20R1 and IL-20R2 expression in the studied Th17 cells, while IL-22R1, the alternative partner, was not detected. Receptor expression alone does not establish functional necessity: the paper did not directly demonstrate that the suppressive effect requires IL-20RA/IL-20RB by blocking or deleting those chains. The effects of externally added IL-24 support the relevance of an extracellular route, but the authors retain the possibility that part of the circuit operates intracellularly. The contribution of paracrine signaling also remains unresolved. [P, Discussion, pp.391 and 393]

The authors additionally acknowledge the lack of a T-cell-specific IL-17RA conditional knockout in the required genetic background, the absence of further microbiome analysis, and incomplete IL-22 measurements. These limitations do not invalidate the study. They do distinguish a model supported by several kinds of evidence from a mechanism whose every detail has been established. [P, Limitations of Study, p.395]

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

For now, I would describe the aim as **exploring short peptides that retain a particular IL-24 function**. Calling a candidate a complete IL-24 replacement would require evidence about both its mechanism and the range of its effects.

### Why not simply cut out a piece of IL-24?

Imagine the intact protein as a component with several contact surfaces. A small fragment might preserve some contact residues while losing its original shape, another contact surface, or the ability to position receptors appropriately.

Structures of IL-24 bound to two receptor chains are available, including 6DF3, reported in 2018. However, this is the **type II IL-22RA1 + IL-20RB complex**, whereas the receptor-expression findings in the Th17 study point toward the type I combination. The structure is informative, but it cannot automatically be treated as the chosen target system for a Th17-directed design. [[S1, structural study](https://pmc.ncbi.nlm.nih.gov/articles/PMC6143405/); P, Discussion]

**The target cells, desired function and receptor evidence should be matched before selecting a structure for design.** This is an inference from reading the papers, not a short-peptide design already completed by their authors.

## 8. Have shorter IL-24 fragments been studied?

Yes, but they do not yet complete the evidence chain above. The following additional studies help frame the design question; **their findings are separate from those established in the two main papers**.

| Fragment | What did the original study examine? | What does it mean for this question? |
| --- | --- | --- |
| M1: residues 76–105 of the human IL-24 precursor, 30 residues | Ma et al. chemically synthesized the peptide and studied viability changes and antibody-blocking effects in selected tumor cells. | It provides a reason to investigate short fragments. It does not demonstrate regulation of Th17 IL-17F/GM-CSF or establish receptor agonism. |
| M4: residues 104–206, 103 residues | Gupta et al., in 2006, studied an intracellularly expressed truncated construct involving the endoplasmic reticulum, BiP/GRP78 and tumor-cell effects. | Its length, delivery and mechanistic setting differ. The results do not show that an externally added short peptide can reproduce the extracellular actions of IL-24. |

*Sources: [S2, the M1 study](https://www.spandidos-publications.com/10.3892/or.2014.3589) and [S3, the M4 study](https://doi.org/10.1158/0008-5472.CAN-06-0577). Residue numbers refer to the human IL-24 precursor. Later work also examined M4 fusion proteins; this table describes the experimental context of the 2006 paper.*

These are useful reading leads, not ready-made positive controls for the immune-regulatory function we want. **Tumor-cell viability changes, IL-24 receptor agonism and Th17 regulation each require their own evidence.**

## 9. What should we establish next?

The following is a research outline prompted by the reading, not a set of results from the two papers.

**Define the functional goal first.** Following the second paper, a provisional goal could be: “Find a smaller molecule that reduces IL-17F and GM-CSF in a selected Th17 system while preserving basic cell viability.” The disease application, human or mouse model, and intended scope of action still need to be specified.

**Establish a reference response.** Active recombinant IL-24 matched to the target species should produce a reproducible effect under the chosen conditions. If the reference protein itself does not give the expected response, a negative result for a candidate peptide will be difficult to interpret. A functional benchmark comes before the shortest possible sequence.

**Connect the receptor and structural evidence.** Determine which receptors the cells express and what supports their role in the desired effect. Then examine relevant complex structures, contact residues and reported fragments. If the effect requires a large interface or several contact surfaces, conformationally constrained peptides, larger peptides or small protein scaffolds may also be worth considering. Evidence should guide how far the molecule can be shortened.

**Then generate and evaluate candidates.** AI can help propose sequences and assess possible structures and physicochemical properties. Those predictions do not substitute for functional validation. Even if a candidate lowers a cytokine readout, genuine regulation must be distinguished from fewer cells or impaired viability, and the mechanism must be investigated further.

This order makes the subject feel more approachable. At this stage, progress means turning a broad idea into questions that can be tested.

## 10. Four things I want to remember

1. **IL-24 is multifunctional.** Its effects depend on the cells and tissue environment; it is neither universally anti-inflammatory nor universally proinflammatory.
2. **The experimental paper establishes a specific regulatory relationship.** In the studied Th17 systems, IL-17A induces IL-24, which limits outputs including IL-17F and GM-CSF.
3. **Activity of the recombinant protein does not establish activity of a short peptide.** Neither paper identifies a minimal peptide that reproduces this function or validates such a candidate.
4. **The immediate goal is to define the function worth preserving.** Immune regulation and antitumor activity lead to different choices of receptors, models and evaluation criteria.

For the next entry, I want to ask: **if Th17 regulation is the goal, how does IL-24 interact with its type I receptor, and what evidence could tell us whether a smaller molecule might retain the relevant function?**

## Papers and further reading

- **R | Review.** Zhong Y, Zhang X, Chong W. *Interleukin-24 Immunobiology and Its Roles in Inflammatory Diseases*. International Journal of Molecular Sciences. 2022;23:627. [DOI: 10.3390/ijms23020627](https://doi.org/10.3390/ijms23020627). Main text, pp.1–7; references, pp.7–10.
- **P | Experimental study.** Chong WP, et al. *The Cytokine IL-17A Limits Th17 Pathogenicity via a Negative Feedback Loop Driven by Autocrine Induction of IL-24*. Immunity. 2020;53:384–397.e5. [DOI: 10.1016/j.immuni.2020.06.022](https://doi.org/10.1016/j.immuni.2020.06.022). This discussion covers the main text, Figures 1–7 and STAR Methods; results involving supplementary figures are described as reported in the main text.
- **S1 | Structural context.** Lubkowski J, et al. *Crystal Structure of the Labile Complex of IL-24 with the Extracellular Domains of IL-22R1 and IL-20R2*. Journal of Immunology. 2018;201:2082–2093. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC6143405/); [structure 6DF3](https://www.rcsb.org/structure/6DF3).
- **S2 | The M1 fragment.** Ma Q, et al. *A novel human interleukin-24 peptide created by computer-guided design contributes to suppression of proliferation in esophageal squamous cell carcinoma Eca-109 cells*. Oncology Reports. 2015;33:193–200. Published online in 2014. [Original study, DOI: 10.3892/or.2014.3589](https://www.spandidos-publications.com/10.3892/or.2014.3589).
- **S3 | The M4 construct.** Gupta P, et al. *BiP/GRP78 Is an Intracellular Target for MDA-7/IL-24 Induction of Cancer-Specific Apoptosis*. Cancer Research. 2006;66:8182–8191. [DOI: 10.1158/0008-5472.CAN-06-0577](https://doi.org/10.1158/0008-5472.CAN-06-0577).
- **S4 | Context dependence in pulmonary fibrosis.** Rao LZ, et al. *IL-24 deficiency protects mice against bleomycin-induced pulmonary fibrosis by repressing IL-4-induced M2 program in macrophages*. Cell Death & Differentiation. 2021;28:1270–1283. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027679/).

*These are reading notes on two papers, not a comprehensive systematic review. Experimental findings, additional literature and design ideas are identified separately.*
