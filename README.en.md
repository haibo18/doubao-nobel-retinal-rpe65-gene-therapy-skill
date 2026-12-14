# In-vivo AAV Gene Replacement for Biallelic RPE65 Leber Congenital Amaurosis: Luxturna (voretigene neparvovec) and the Bennett–High–Maguire Clinical Translation

> **Date:** 2026-12-14 12:08 (Asia/Shanghai)
> **Field:** Physiology or Medicine
> **Status:** Open — formal statement, NOT proved
> **Repository:** haibo18/doubao-nobel-retinal-rpe65-gene-therapy-skill

This repository is a **Nobel-track survey archive** for a candidate topic described as promising for a future Nobel Prize. It records public literature and the development history; it reports no original research and makes no prize prediction.

---

## 1. Background

**Leber congenital amaurosis (LCA)** is a group of autosomal recessive, childhood-onset inherited retinal dystrophies causing severe visual impairment at birth or in early childhood that progresses toward total blindness. It is caused by mutations in at least 19 genes; the **LCA2 subtype** results from **biallelic mutations in the RPE65 gene**.

**RPE65** (retinal pigment epithelium-specific 65 kDa protein) is the key isomerohydrolase of the retinoid (visual) cycle. When light strikes photoreceptors, 11-cis-retinal changes shape and triggers an electrical signal; it is then shuttled to retinal pigment epithelium (RPE) cells, where RPE65 converts it back to the 11-cis form before it is returned to the photoreceptors so the cycle can continue. Biallelic RPE65 mutations produce a malfunctioning or absent protein, the visual cycle cannot be sustained, and night blindness followed by progressive vision loss ensues.

**The gene-replacement approach:** a harmless recombinant adeno-associated virus (AAV; serotype 2, rAAV2) serves as the vector and, delivered by subretinal injection, carries one working copy of the human RPE65 gene into still-viable retinal cells to supplement the defective protein once, rather than editing the patient's own mutated gene.

**The three founders:** molecular biologist **Jean Bennett** (Emeritus Professor of Ophthalmology, Perelman School of Medicine, University of Pennsylvania; F. M. Kirby Center for Molecular Ophthalmology) and her husband, ophthalmic surgeon **Albert M. Maguire** (Emeritus Professor of Ophthalmology, UPenn), invented and developed the therapy from first conception through effective animal models. **Katherine A. High** (Emeritus Professor of Pediatrics, UPenn; founding director of the Raymond G. Perelman Center for Cellular and Molecular Therapeutics at Children's Hospital of Philadelphia, CHOP) invited Bennett and Maguire to collaborate on a human trial in 2005; her clinical gene-therapy expertise, regulatory experience and high-quality viral-vector production and characterization were crucial to the approved drug. The three co-designed the pivotal trial and developed and validated a novel clinical endpoint to measure efficacy.

In 2026, Bennett, High and Maguire shared the **Breakthrough Prize in Life Sciences 2026** (announced 2026-04-20; presented at the Twelfth Ceremony in May 2026), cited for developing a therapy for inherited retinal degeneration that became the first FDA-approved gene therapy for a genetic disease.

## 2. Open Question

The open question recorded here is:

> Can subretinal AAV2-delivered RPE65 restore and durably sustain visual function across age, retinal-cell viability and disease stage in patients with biallelic RPE65-associated retinal dystrophy, with a predictable vector dose, safety profile and duration that generalize beyond the narrow LCA2 indication to broader inherited retinal degeneration?

In `Topic.lean`, `candidateStatement` is only a placeholder `True`, and `sorry` marks an open goal; **this is not a completed proof**.

## 3. Expected Contribution

- Timeline of the animal-model foundation: a naturally night-blind Swedish Briard carrying an RPE65 mutation (Aguirre–Acland–Narfström 1998, Mol. Vis. 4:23, founder effect); Bennicelli, Wright, High, Maguire, Bennett et al. 2008, Molecular Therapy 16:458–465 (optimized AAV2-mediated gene transfer reversing blindness in LCA animal models), restoring sight to several Briard dogs (later adopted by the team).
- The three contemporaneous independent Phase I human trials of 2008: Bainbridge et al. (London/UCL, N. Engl. J. Med. 2008;358:2231–2239), Maguire AM et al. (UPenn/CHOP, N. Engl. J. Med. 2008), and Hauswirth et al. (Florida; subretinal AAV injection for RPE65-mutant LCA, short-term Phase I results), all reporting safety and preliminary visual improvement.
- Clinical-translation milestone: Spark Therapeutics' pivotal Phase III trial used multi-luminance mobility testing (MLMT) as the primary endpoint at a dose of 1.5×10^11 vector genomes; on **2017-12-19 the US FDA approved voretigene neparvovec-rzyl (LUXTURNA)**, the first FDA-approved gene therapy for a genetic disease, the first AAV-vector gene therapy approved in the US, and the first injectable gene drug; the indication is confirmed biallelic RPE65 mutation-associated retinal dystrophy in patients with viable retinal cells.
- Context: this topic focuses on the RPE65/LCA2 clinical-translation milestone and is distinguished from the separate general entry on the AAV vector and in-vivo gene-replacement platform (rAAV capsids, delivery); it also records the commercialization thread of Novartis licensing ex-US rights on 2018-01-24.

## 4. Limitations and Risks

- **Promising for a prize is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research.** The RPE65/Luxturna direction has not yet received the Nobel Prize in Physiology or Medicine; the Swedish and Norwegian committees keep nominations confidential and no verifiable formal nomination is claimed here.
- Efficacy depends on age and retinal degeneration: NEJM 2015 (Maguire et al., 10.1056/NEJMoa1412965) reported that the visual improvement after gene therapy for childhood blindness can decline over time; patients who have already lost many photoreceptors benefit little, which is why viable retinal cells are required.
- Narrow indication: only biallelic RPE65 mutation with viable retinal cells; it does not treat other LCA gene subtypes or late-stage total blindness; the one-time price is high (about US$425,000 per eye, about US$850,000 bilateral), limiting access.
- Subretinal injection is an ocular surgery with risks of endophthalmitis, permanent decline in visual acuity, retinal abnormalities, elevated intraocular pressure and expansion of intraocular air bubbles; long-term (multi-year) safety and durability still need more follow-up data.
- The three (Bennett/High/Maguire) share one group; Nobel attribution and possible splitting are uncertain; retinal gene therapy, the AAV platform and other ocular and systemic gene therapies run in parallel.
- **The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed, and `sorry` does not mean a proof has been completed.**

## 5. References

- 2026 Breakthrough Prize official announcement (Bennett, High, Maguire; first FDA-approved gene therapy for a genetic disease; Swedish Briard; High inviting collaboration in 2005; pivotal trial and MLMT endpoint): https://breakthroughprize.org/News/98
- 2026 Breakthrough Prize official laureate page (citation: For developing a therapy for inherited retinal degeneration that became the first FDA-approved gene therapy for a genetic disease): https://breakthroughprize.org/laureates-2026/8
- Penn Center for Innovation, 2026-05-05 (Bennett/Maguire Emeritus Ophthalmology at UPenn; High Emeritus Pediatrics, founding director of the CHOP Perelman Center; Luxturna): https://pci.upenn.edu/penn-and-chop-scientists-win-2026-breakthrough-prize-for-developing-gene-therapy-for-inherited-blindness/
- Science, 2026-05-05 (visual cycle 11-cis-retinal, RPE65 isomerase, AAV replacement of the defective gene, animal models first): https://www.science.org/content/article/science-stars-walk-red-carpet-announcing-winners-2026-breakthrough-prize
- FDA orphan-drug approval record (voretigene neparvovec-rzyl / LUXTURNA, Marketing Approval Date 12/19/2017, biallelic RPE65 mutation-associated retinal dystrophy, Sponsor Spark Therapeutics): https://www.accessdata.fda.gov/scripts/opdlisting/oopd/detailedIndex.cfm?cfgridkey=466414
- Spark Therapeutics 2017-12-19 SEC 8-K (first FDA-approved gene therapy for a genetic disease; first US AAV-vector gene therapy; indication and warnings): https://www.sec.gov/Archives/edgar/data/1609351/000160935117000127/luxturnaapproval8-k.htm
- Review of voretigene neparvovec clinical evidence (Phase III, MLMT primary endpoint, 1.5×10^11 vg, FDA approval 2017-12-19), Clin. Ophthalmol. 2020 (PMC7671481): https://pmc.ncbi.nlm.nih.gov/articles/PMC7671481/
- NEJM 2015, Improvement and Decline in Vision with Gene Therapy in Childhood Blindness (10.1056/NEJMoa1412965; 2008 trials Bainbridge NEJM 2008;358:2231-9, Maguire AM, Hauswirth; decline-over-time limitation): https://www.nejm.org/doi/pdf/10.1056/NEJMoa1412965
- Bennicelli, Wright, High, Maguire, Bennett et al. 2008, Mol. Ther. 16:458–465 (optimized AAV2 reversing blindness in LCA animal models, PMC2842085): https://pmc.ncbi.nlm.nih.gov/articles/PMC2842085/
- Novartis press release 2018-01-24 (exclusive ex-US license; RPE65 mutation blocks the visual cycle): https://www.novartis.com/news/media-releases/novartis-exclusively-licenses-first-ophthalmology-gene-therapy-all-markets-outside-us-milestone-patients-rare-inherited-vision-loss
- Nobel Foundation Physiology or Medicine laureates list (to check awarded prizes and avoid duplication): https://www.nobelprize.org/prizes/medicine/

## 6. Repository Structure

```
doubao-nobel-retinal-rpe65-gene-therapy-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md       # English abstract, aligned section by section
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry, NOT proved)
├── lakefile.toml     # Lean project config (lean_lib NobelDaily)
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json, /.lakebuild
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 7. License

This repository content is provided under the **Apache-2.0** license, for public-information compilation and Nobel-track research records only.

---

### Honesty Note

Promising for a prize is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research. The cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed, and sorry does not mean a proof has been completed.
