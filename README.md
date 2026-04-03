# DeepCDR Audit

Automated audit of [DeepCDR](https://github.com/kimmo1019/DeepCDR) cancer drug response prediction data, uncovering a threshold mapping bug that produces contradictory training labels for 15 drugs, and a Cisplatin PubChem ID error pointing to the wrong molecule.

**Read the full report: [https://shabtai.github.io/deepcdr-audit/](https://shabtai.github.io/deepcdr-audit/)**

## Key Findings

1. **Threshold mapping bug**: 1,808 contradictory labels across 15 drugs (including Afatinib, Olaparib, Selumetinib) due to GDSC1/GDSC2 screening campaign mixing
2. **Wrong Cisplatin CID**: PubChem 84691 = Transplatin (inactive isomer), not Cisplatin
3. **25 total factual errors** in drug reference data (wrong CIDs, invalid SMILES, wrong targets)

## Method

Audit performed using [semantic-enricher](https://github.com/rantene/semantic-enricher) — automated semantic enrichment, code audit, and fact-checking.
