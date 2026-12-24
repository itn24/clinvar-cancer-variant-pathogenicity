# ClinVar Cancer Variant Pathogenicity, Gene Split

Can shallow variant-level features predict ClinVar pathogenicity across 30
hereditary-cancer genes when test genes are completely unseen during training?

## Approach

- Downloads NCBI ClinVar `variant_summary.txt.gz` (GRCh38, ~440 MB) directly
  from the primary source; no dataset file needs to be attached. Internet
  required, GPU not needed. Loading is chunked and memory-safe.
- 100,621 labeled variants (43.1% pathogenic) after excluding VUS,
  conflicting and risk-factor records.
- Leakage-free pipelines; 5-fold GroupKFold by gene plus one gene-disjoint
  hold-out (8 unseen test genes); metadata and HGVS-consequence ablations;
  leaky random-split contrast.

## Key result

GroupKFold ROC-AUC: shallow biology-only 0.822, plus curation metadata 0.866,
plus HGVS consequence flags 0.992. The consequence jump is largely ACMG-rule
circularity (loss-of-function consequence helps assign the label), reported
separately rather than as the headline. Gene-disjoint hold-out HGB ROC-AUC
0.864 vs 0.868 for a leaky random split. See the executed notebook for exact
numbers, per-gene breakdown and limitations.

## References

Landrum et al., Nucleic Acids Res. 2018 (doi:10.1093/nar/gkx1153);
Richards et al., Genet. Med. 2015 (doi:10.1038/gim.2015.30).
Research benchmark only; not for clinical variant interpretation.
