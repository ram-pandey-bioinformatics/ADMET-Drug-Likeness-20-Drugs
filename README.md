# ADMET + Drug Likeness - 20 Cancer Drugs Analysis

## Objective
To evaluate drug-likeness and ADMET properties of 20 cancer drugs and identify which drugs are suitable as drug candidates.

## Methodology
1. Prepared list of 20 cancer drugs - From Erlotinib to Imatinib.
2. Collected SMILES for each drug from PubChem.
3. Submitted each drug to SwissADME.
4. Analyzed ADMET parameters - GI absorption, BBB, Lipinski, Bioavailability.
5. Captured screenshot for all 20 drugs.
6. Created summary table - ADMET_results.csv.

## Final Results

| Parameter | Result |
|-----------|--------|
| Total Drugs | 20 |
| Passed | 20 (All Passed) |
| Failed | 0 |
| GI High | 14 drugs - Good oral absorption |
| GI Low | 6 drugs - Low oral absorption |
| BBB Yes | 5 drugs - Cross blood-brain barrier |
| Lipinski 0 violation | 13 drugs |
| Lipinski 1 violation | 7 drugs |
| Bioavailability | 0.55 for all drugs |

## Best Drugs
**Erlotinib, Gefitinib, Axitinib, Icotinib** - These 4 are best.
- Molecular weight around 400 - Light drugs
- GI High - Good absorption
- Lipinski 0 violation - Perfect drug-likeness

**Lapatinib, Neratinib, Brigatinib, Cabozantinib, Nilotinib** - These are slightly heavy.
- Molecular weight above 500
- Lipinski 1 violation
- Still Pass, because 1 violation is acceptable.

## Conclusion
All 20 cancer drugs passed drug-likeness criteria. This means all 20 drugs are suitable as drug candidates. No drug failed.

## Tools Used
- PubChem - For SMILES
- SwissADME - For ADMET analysis

## Files
- `20_drugs.txt` - List of 20 drugs
- `Results/ADMET_results.csv` - Result table for all 20 drugs
- `Screenshots/` - Screenshots for all 20 drugs

## Author
Ram Pandey - M.Sc Bioinformatics
GitHub: ram-pandey-bioinformatics
