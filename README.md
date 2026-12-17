# CD28-CD7-T-ALL
CD28 expression in paediatric T-ALL tracks with T-lineage maturity: a reanalysis of TARGET and single-cell bone marrow data
# CD28 and CD7 expression in paediatric T-ALL

Reanalysis of public transcriptomic data, asking whether the T-ALL cases least
likely to carry CD28 can be identified in advance.

**Summary.** Across 300 paediatric T-ALL bone marrow cases in TARGET, CD28
expression varies far more between patients than CD7, and it tracks with
T-lineage maturity: cases expressing neither antigen above background carry a
markedly weaker overall T-cell programme. If that holds at the protein level, the
patients least likely to carry CD28 would be those with the most immature
disease. In single-cell data, CD28 transcript sits close to the capture limit,
which suggests transcript abundance is a poor proxy for CD28 status.

![CD28 and CD7 expression across paediatric T-ALL](Bose_CD28_TALL_TARGET.png)

*TARGET paediatric T-ALL, 300 primary bone marrow cases. (a) CD28 spans a far
wider range than CD7. (b) The two antigens are only weakly related across
patients (Spearman 0.17); orange marks cases at background for both.
(c) T-lineage marker score falls monotonically as CD28 is lost
(median 8.63 → 5.94, p = 4×10⁻¹²).*

| | T-ALL cases |
|---|---|
| At CD28 background | 97 / 300 (32%) |
| At CD7 background (control) | 50 / 300 (17%) |
| At background for both | 27 / 300 (9%) |

---

## Background

[Willier et al., *Nature Communications* 2026](https://doi.org/10.1038/s41467-026-78312-3)
established CD28 as a CAR target in T-lineage acute lymphoblastic leukaemia.
Anti-CD28 CAR T cells matched anti-CD7 constructs for anti-leukaemic activity
while causing markedly less lymphodepletion, and the authors propose CD28 as an
option for patients relapsing CD7-negative after anti-CD7 therapy.

Two observations in that paper motivated this analysis:

1. CD28 surface expression fell under selective pressure in one xenograft model
   but not in two others, so which blasts can lose CD28 is unresolved.
2. CD28 is described as overexpressed in *the majority* of paediatric T-ALL —
   leaving a minority unaccounted for, with no way to identify them in advance.

## Data

| Dataset | Content | Used for |
|---|---|---|
| [TARGET ALL (GDC)](https://portal.gdc.cancer.gov/) | 661 STAR-Counts samples, 573 cases, projects ALL-P1/P2/P3 | Between-patient variation |
| [GSE132509](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132509) | Paediatric bone marrow 10x 3' scRNA-seq; 2 T-ALL, 6 B-ALL, 3 healthy | Within-marrow structure |

Cell-type annotations for GSE132509 are the original authors'
([Caron et al., *Scientific Reports* 2020](https://doi.org/10.1038/s41598-020-64929-x)),
not assigned here.

## Approach

**Lineage assignment.** GDC records no T- versus B-lineage label for TARGET ALL —
all 661 lymphoid samples carry the generic morphology code 9835/3. Lineage was
therefore assigned from expression, scoring CD3D, CD3E, CD2, TRBC2 and LCK
against CD19, MS4A1, CD79A, CD79B and VPREB1. **CD7 and CD28 were deliberately
excluded from the classifier**, so that selecting cases could not bias the
quantity being measured. The resulting split is cleanly bimodal.

**Defining "low".** No clinical transcript threshold for CAR eligibility exists.
Rather than choose one, B-ALL marrows from the same cohort are used as an
empirical background: B-lineage blasts should not express CD28, so CD28 there
reflects normal T-cell infiltrate. CD7 run through the identical test serves as a
control.

**Controlling sequencing depth (single-cell).** Detection probability rises
steeply with per-cell UMI count, which creates a spurious association between any
two genes. Comparisons are therefore stratified by depth decile and summarised
with a Mantel–Haenszel common odds ratio rather than a pooled 2×2 test.

## Findings

**Between patients (TARGET, n = 300 primary bone marrow T-ALL)**

- CD28 is far more variable than CD7: SD 2.15 vs 1.31 on log2 TPM.
- 32% of cases fall within the CD28 background range, against 17% for CD7 by the
  identical test. The control is not zero, so the comparison between the two
  matters more than either figure alone.
- CD28 and CD7 are weakly related across patients (Spearman 0.17).
- Cases at background for both antigens have a markedly weaker T-lineage
  programme (median marker score 5.94 vs 8.63; Mann–Whitney p = 4×10⁻¹²), and
  the gradient is monotonic across all four groups.

**Within marrows (GSE132509, 4,845 T-ALL blasts)**

- Among the most deeply sequenced blasts, CD7 is detected in 95% and CD28 in 34%
  of the same cells. CD7 saturates with depth; CD28 does not.
- Co-detection of CD28 and CD7 is independent once depth is controlled
  (Mantel–Haenszel OR 1.02; crude OR 1.46, p = 0.0006).

## Interpretation

CD28 availability appears to track T-cell differentiation state, consistent with
an immature, ETP-like phenotype in the cases lacking both antigens — the group
with the poorest outcomes. Separately, CD28 transcript sitting near the capture
limit suggests RNA-seq cannot substitute for protein when screening patients for
CD28 positivity.

Both are hypotheses generated from public data, not validated findings.

## Limitations

- **Blast purity is unmeasured.** Normal marrow T cells are mature and
  CD28-positive, so a sample with fewer blasts would look both more mature and
  more CD28-high, producing the same gradient without any biology. B-marker
  scores are flat across the groups, which argues against gross contamination
  differences, but does not resolve it.
- **Immaturity is inferred, not annotated.** GDC carries no ETP label; the
  phenotype is read off marker scores.
- **Transcript is not surface protein**, and the single-cell result suggests this
  gap is larger for CD28 than for CD7.
- **The single-cell cohort is two patients.** Treat it as descriptive; the unit
  of replication is the patient, not the cell.
- **Background definition is relative.** "At background" means indistinguishable
  from B-ALL marrows in this cohort, not clinically antigen-negative.

## Reproducing

Both notebooks download their own data and run top to bottom on a free Colab
instance. The TARGET download takes about fifteen minutes and caches as it goes.

- `TARGET_CD28_bulk_analysis.ipynb` — between-patient analysis
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bosemeghna2001-afk/CD28-CD7-TALL/blob/main/TARGET_CD28_bulk_analysis.ipynb)
- `CD28_CD7_TALL_analysis.ipynb` — single-cell analysis
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bosemeghna2001-afk/CD28-CD7-TALL/blob/main/CD28_CD7_TALL_analysis.ipynb)

## References

- Willier S. et al. Targeting CD28 on T lineage malignancies with chimeric
  antigen receptor T cells. *Nature Communications* (2026).
  https://doi.org/10.1038/s41467-026-78312-3
- Caron M. et al. Single-cell analysis of childhood leukemia reveals a link
  between developmental states and ribosomal protein expression as a source of
  intra-individual heterogeneity. *Scientific Reports* (2020).
  https://doi.org/10.1038/s41598-020-64929-x
