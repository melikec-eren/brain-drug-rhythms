# Drug targets and drug transporters in the human brain are not rhythmic as a group

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25866545.svg)](https://doi.org/10.5281/zenodo.25866545)

Chronopharmacology rests on the claim that the time at which a drug is given matters because its targets and its transporters vary across the day. This repository tests that claim directly in post-mortem human prefrontal cortex, where the hour of death is recorded, and the pre-specified answer is no. Neither the efflux transporters that govern how much of a drug reaches the brain, nor the solute carriers, nor the human targets of approved drugs are more rhythmic than random gene sets of the same size. The clock genes in the same samples are strongly rhythmic, so this is a result, not a failed measurement.

![Results](brain_drug_rhythms.png)

## What was tested, and what came out

The pre-specification was written before any data were loaded and is the first cell of the notebook. Three sets were named in advance. Set A, the seven ABC efflux transporters. Set B, the human targets of approved drugs. Set C, every solute carrier measured on the array. Each set was scored by cosinor regression on time of death with a 24 hour period and region as a covariate, and each threshold was set against a null built from two thousand random gene sets of the same size, never against zero.

Set A: one of seven genes rhythmic at p < 0.05, against a null whose ninety-fifth percentile is three, empirical p = 0.76. Set B: 558 of 3078 rhythmic, null ninety-fifth percentile 567, p = 0.14. Set C: 57 of 384 rhythmic, null ninety-fifth percentile 79, p = 0.92. Two of the three sets are less rhythmic than chance. The positive control is unambiguous in the same samples: CIART F = 147, PER2 F = 52, ARNTL F = 35, all at p below 1e-12, with acrophases spread across the night and morning as they should be.

## The one thing that did survive, and how far it should be trusted

Although the number of rhythmic genes is at chance, the peak times of the genes in Set B are not uniformly distributed. Weighting each gene by its amplitude, so that genes with no detectable rhythm contribute little, the resultant vector length is 0.125 against a null ninety-fifth percentile of 0.072, empirical p = 0.0005, and it holds at the same value when the twenty-one canonical clock and clock-output genes are removed from the set. Set C clears the same test more narrowly. Set A does not: its unweighted clustering looked significant, but six of its seven genes have no detectable rhythm, and once the genes are weighted by amplitude the clustering falls below its own null. That reversal is the reason the weighted test was run at all, and the unweighted Set A result should be read as a small-number artefact.

This amplitude-weighted test was not in the pre-specification. It is reported here as exploratory, and a confirmatory test of it belongs in a different dataset rather than in this one.

## The table

[rhythmic_drug_targets.csv](rhythmic_drug_targets.csv) lists the 218 approved-drug target genes that survive Benjamini-Hochberg correction at q < 0.10, with amplitude, acrophase, F and q. Among them are CSF1R, IFNGR1, ALOX5AP, CHRM4, GRIK2, THRA and ADRA1B. A gene in this table is rhythmic; the point of the analysis above is that no more of them are rhythmic than one would expect from any 3078 genes drawn from this tissue.

## What this does not show

The samples are bulk tissue, so a rhythm confined to one cell type, or running in opposite phase in two cell types, would be invisible here. Time of death is recorded to the hour and carries its own error. A gene that is not rhythmic in transcript may still be rhythmic in protein or in activity, and transporter function at the blood-brain barrier is regulated post-translationally as well as transcriptionally. The analysis therefore bears on transcript-level rhythmicity in cortex and not on whether dosing time matters in the clinic.

## Data

Expression and time of death: [GSE71620](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE71620), 420 samples, 292 with a recorded hour of death, platform GPL11532, two cortical regions. Drug target annotation: the Drug-Gene Interaction Database, interaction claims flagged as approved. The pre-specification named the IUPHAR/BPS Guide to PHARMACOLOGY, whose download endpoint returned a login page rather than the data; the substitution is recorded in the notebook at the point where it happened. The notebook downloads every file it uses, so nothing here is a private copy.

## Code

The scoring, the nulls and the power calculations come from [mitoscore](https://github.com/melikec-eren/mitoscore), a small tested package pulled out of this work.
