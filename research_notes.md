# Human Insulin Protein Sequence Analysis

## 1. Project Overview

This project focuses on the comparative bioinformatics analysis of human and chimpanzee insulin precursor protein sequences.

Insulin is a peptide hormone involved in the regulation of blood glucose levels. Studying its protein sequence across different organisms helps us understand sequence conservation, evolutionary relationships and amino acid variations.

In this project, publicly available protein sequences were retrieved and analysed using BLASTp and Clustal Omega.

## 2. Objectives

- To retrieve human and chimpanzee insulin precursor protein sequences from biological databases.
- To perform protein sequence similarity analysis using BLASTp.
- To compare the selected protein sequences using multiple sequence alignment.
- To identify conserved regions and amino acid substitutions.
- To understand the applications of bioinformatics in comparative molecular biology.

## 3. Tools and Resources Used

| Tool / Database | Purpose |
|---|---|
| NCBI | Retrieval of biological sequence information |
| UniProt | Reference information for human insulin |
| NCBI BLASTp | Protein sequence similarity searching |
| Clustal Omega | Multiple sequence alignment |
| Notepad | Recording research observations |
| GitHub | Project documentation and version control |

---

## 4. Experiment 1: Protein Sequence Retrieval

### 4.1 Human Insulin Precursor

**Protein:** Human insulin precursor

**Accession number:** P01308.1

**Protein identifier:** INS_HUMAN

**Database:** UniProtKB/Swiss-Prot

The human insulin precursor protein sequence was retrieved in FASTA format.

### 4.2 Chimpanzee Insulin Precursor

**Protein:** Insulin preproprotein

**Organism:** *Pan troglodytes* (chimpanzee)

**Accession number:** NP_001008996.1

**Database:** NCBI Protein

The chimpanzee insulin precursor protein sequence was also retrieved in FASTA format.

### 4.3 Sequence Information

Both retrieved protein sequences contained 110 amino acids.

The sequences were saved in FASTA format for subsequent computational analysis.

---

## 5. Experiment 2: BLASTp Analysis

### 5.1 Aim

To identify proteins similar to the human insulin precursor sequence using the BLASTp tool.

### 5.2 Methodology

1. The human insulin precursor sequence was selected as the query sequence.
2. The sequence was submitted to the NCBI BLASTp tool.
3. The ClusteredNR (clustered_nr) database was selected.
4. No specific organism filter was applied.
5. The BLASTp search was performed.
6. The resulting protein hits were examined based on sequence identity, query coverage, E-value and alignment score.
7. The BLAST results were downloaded and saved for further reference.

### 5.3 BLASTp Search Parameters

**Query protein:** Human insulin precursor

**Accession:** P01308.1

**Database:** ClusteredNR (clustered_nr)

**Algorithm:** BLASTp

**Organism filter:** None (all organisms)

**Date of analysis:** 29 December 2026

### 5.4 First Displayed BLAST Hit

The first displayed result was identified as an insulin preproprotein from chimpanzee.

**Organism:** *Pan troglodytes*

**Protein:** Insulin preproprotein

**Subject accession:** NP_001008996.1

**Query cover:** 100%

**Percentage identity:** 98.18%

**E-value:** 1.13 × 10⁻⁷²

**Maximum score:** 221

### 5.5 Observations

The BLASTp search identified highly similar insulin-related protein sequences in several organisms.

The chimpanzee insulin precursor showed 98.18% sequence identity with the human query sequence, with complete query coverage.

The very low E-value indicates that this sequence similarity is highly unlikely to have occurred by chance under the BLAST statistical model.

### 5.6 Scientific Rationale

Comparing human and chimpanzee insulin precursor sequences helps investigate evolutionary conservation and amino acid variation between closely related species.

Identifying amino acid substitutions can provide insights into molecular evolution and generate questions about protein structure, function and biological significance.

Such comparative studies also provide foundational knowledge for understanding species-specific molecular differences that may be relevant to biomedical research.

---

## 6. Experiment 3: Multiple Sequence Alignment

### 6.1 Aim

To compare the human and chimpanzee insulin precursor sequences and identify conserved positions and amino acid substitutions.

### 6.2 Tool Used

**Tool:** Clustal Omega

**Version:** 1.2.4

**Alignment type:** Multiple Sequence Alignment (MSA)

**Sequences compared:** Human and chimpanzee insulin precursors

**Length of each sequence:** 110 amino acids

### 6.3 Methodology

1. The human and chimpanzee insulin precursor FASTA sequences were selected.
2. Both sequences were combined into a single FASTA file.
3. The combined sequence file was submitted to Clustal Omega.
4. Multiple sequence alignment was performed.
5. The resulting alignment was examined to identify identical and variable amino acid positions.
6. The alignment output was saved in Clustal format for documentation and further analysis.

### 6.4 Observations

The alignment revealed two amino acid substitutions between the human and chimpanzee insulin precursor sequences.

**Substitution 1: Position 12**

- Human: Alanine (A)
- Chimpanzee: Valine (V)

**Substitution 2: Position 23**

- Human: Alanine (A)
- Chimpanzee: Serine (S)

The remaining aligned positions were identical.

### 6.5 Interpretation

The alignment indicates a high degree of sequence conservation between human and chimpanzee insulin precursor proteins.

Only two amino acid substitutions were observed across the 110-amino-acid sequences, at positions 12 and 23.

Both substitutions are located within the 24-amino-acid signal peptide region of preproinsulin. This signal peptide is removed during insulin biosynthesis before the formation of mature insulin.

Therefore, the observed substitutions do not directly alter the primary amino acid sequences of the mature insulin A and B chains.

However, their possible effects on precursor processing or intracellular transport cannot be established from sequence alignment alone. Further experimental studies would be required to investigate their biological significance.

---

## 7. Overall Results and Discussion

The comparative analysis of human and chimpanzee insulin precursor sequences demonstrated a high degree of sequence similarity.

The BLASTp analysis identified the chimpanzee insulin preproprotein as a highly similar sequence, showing 98.18% identity and 100% query coverage.

Multiple sequence alignment using Clustal Omega further revealed two amino acid substitutions at positions 12 and 23.

The remaining amino acid positions were identical between the two sequences.

Together, these findings demonstrate the conservation of insulin precursor sequences between humans and chimpanzees and provide an example of how computational bioinformatics tools can be used to investigate molecular similarities and differences across species.

---

## 8. Files and Project Organisation

The following files were maintained during the analysis:

### Input Sequences

- `human_insulin.fasta`
- `chimpanzee_insulin.fasta`

### Research Documentation

- `research_notes.md`

### Computational Results

- `human_insulin_blast_results.txt`
- `human_chimpanzee_alignment.aln`

The original sequence files, research notes and computational outputs were organised separately to maintain clarity and facilitate reproducibility.

---

## 9. References and Resources

1. National Center for Biotechnology Information (NCBI) – Protein Database: https://www.ncbi.nlm.nih.gov/protein/
2. NCBI BLAST – Basic Local Alignment Search Tool: https://blast.ncbi.nlm.nih.gov/Blast.cgi
3. UniProt – Universal Protein Resource: https://www.uniprot.org/
4. Clustal Omega – Multiple Sequence Alignment Tool: https://www.ebi.ac.uk/jdispatcher/msa/clustalo

