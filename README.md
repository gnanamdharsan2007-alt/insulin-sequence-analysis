# 🧬 Comparative Bioinformatics Analysis of Human and Chimpanzee Insulin Precursors

## 📌 Project Overview

This project explores the comparative bioinformatics analysis of human and chimpanzee insulin precursor protein sequences.

Using publicly available protein sequence databases and computational tools, the study investigates sequence similarity, evolutionary conservation and amino acid variations between the two organisms.

## 🎯 Objectives

- Retrieve human and chimpanzee insulin precursor protein sequences.
- Perform protein sequence similarity searching using BLASTp.
- Compare sequences through Multiple Sequence Alignment (MSA).
- Identify conserved regions and amino acid substitutions.
- Understand the application of bioinformatics in comparative molecular biology.

## 🛠️ Tools and Resources

| Tool / Database | Application |
|---|---|
| NCBI | Protein sequence retrieval |
| UniProt | Human insulin reference sequence |
| BLASTp | Protein sequence similarity analysis |
| Clustal Omega | Multiple sequence alignment |
| GitHub | Project documentation and version control |

## 🔬 Methodology

1. Retrieved human insulin precursor and chimpanzee insulin precursor sequences in FASTA format.
2. Used the human insulin precursor as the query sequence for BLASTp.
3. Examined the similarity results, including percentage identity, query coverage and E-value.
4. Performed multiple sequence alignment using Clustal Omega.
5. Identified conserved amino acid positions and sequence variations.
6. Documented the observations and computational results.

## 📊 Key Results and Observations

### BLASTp Analysis

The first displayed BLASTp hit was the chimpanzee insulin preproprotein.

- **Query coverage:** 100%
- **Sequence identity:** 98.18%
- **E-value:** 1.13 × 10⁻⁷²
- **Alignment length:** 110 amino acids
- **Subject accession:** NP_001008996.1

### Multiple Sequence Alignment

The comparison of human and chimpanzee insulin precursor sequences revealed two amino acid substitutions:

| Position | Human | Chimpanzee |
|---|---|---|
| 12 | Alanine (A) | Valine (V) |
| 23 | Alanine (A) | Serine (S) |

The remaining aligned positions were identical.

Both substitutions are located within the 24-amino-acid signal peptide region of preproinsulin. During insulin biosynthesis, this signal peptide is removed before proinsulin is formed into mature insulin through further processing.

Therefore, the observed substitutions do not directly alter the primary amino acid sequences of mature insulin. However, their possible effects on precursor processing or intracellular transport cannot be determined from sequence analysis alone.

These findings demonstrate a high degree of sequence conservation between the two insulin precursor proteins.

## 📁 Repository Structure

```text
insulin-sequence-analysis/
│
├── README.md
├── research_notes.md
├── human_insulin.fasta
├── chimpanzee_insulin.fasta
│
└── results/
    ├── README.md
    ├── human_insulin_blast_results.txt
    └── human_chimpanzee_alignment.aln
```

## 📝 Detailed Research Notes

For detailed methodology, observations, interpretations and study limitations, refer to [research_notes.md](research_notes.md).

## 📚 References and Resources

- [NCBI Protein Database](https://www.ncbi.nlm.nih.gov/protein/)
- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi)
- [UniProt](https://www.uniprot.org/)
- [Clustal Omega](https://www.ebi.ac.uk/jdispatcher/msa/clustalo)

## 👨‍🔬 Project Status

**Status:** Initial comparative sequence analysis completed.

This project is intended as a learning exercise in protein sequence analysis and computational bioinformatics.
