# Activity
# Virtual Design and Specificity Testing of GAPDH PCR Primers

##  Activity Overview
This repository documents the **in-silico design and specificity testing of PCR primers** for the **human GAPDH gene** using NCBI databases and Primer-BLAST.  
The activity focuses on primer design principles, quality evaluation, and genome-wide specificity analysis.

---

##  Learning Objectives
- Retrieve a gene sequence using NCBI Gene and Nucleotide databases  
- Design specific PCR primers using NCBI Primer-BLAST  
- Evaluate primer quality based on Tm, GC content, and secondary structures  
- Perform *in-silico* specificity testing against the human genome  

---

## Step 1: Retrieval of Target Sequence

- **Database:** NCBI Gene  
- **Gene Name:** GAPDH (Glyceraldehyde-3-phosphate dehydrogenase)  
- **Gene ID:** 2597  
- **Reference Transcript:** NM_002046.7  
- **Organism:** *Homo sapiens*  
- **Chromosomal Location:** Chromosome 12  

**Procedure:**
1. Searched *Human GAPDH* in the NCBI Gene database  
2. Selected the RefSeq mRNA accession **NM_002046.7**  
3. Retrieved the FASTA sequence of the transcript  

---

##  Step 2: Primer Design Using Primer-BLAST

- **Tool Used:** NCBI Primer-BLAST  
- **Template:** GAPDH mRNA (NM_002046.7)  

### Primer Design Parameters
- **PCR Product Size:** 70–200 bp  
- **Melting Temperature (Tm):**
  - Minimum: 57 °C  
  - Optimum: 60 °C  
  - Maximum: 63 °C  
- **Exon–Exon Junction:** Enabled (to prevent genomic DNA amplification)  

Primer-BLAST generated multiple primer pairs, and the best-ranked pair was selected based on optimal parameters.

---

##  Final Primer Sequences

### Forward Primer (5′ → 3′)
GAAGGTGAAGGTCGGAGTCA

shell
Copy code

### Reverse Primer (5′ → 3′)
GGAAGATGGTGATGGGATTTC

yaml
Copy code

---

##  Primer Characteristics

| Parameter | Forward Primer | Reverse Primer |
|--------|--------------|---------------|
| Length | 20 bp | 21 bp |
| Melting Temperature (Tm) | ~60.1 °C | ~59.8 °C |
| GC Content | 50% | 47.6% |
| GC Clamp | Present | Present |
| Self-Complementarity | Low | Low |

All values fall within recommended ranges for qPCR primer design.

---

## Expected PCR Product Size
**~121 bp**

This size is optimal for quantitative PCR applications.

---

##  Step 3: Specificity Testing Against the Human Genome

- **Specificity Database:** Genome (reference assembly)  
- **Organism Selected:** *Homo sapiens* (taxid: 9606)  

Primer-BLAST was used to align the primer pair against the entire human genome.

---

##  Step 4: Specificity and Off-Target Analysis

### On-Target Binding
- Primer pair shows **100% identity** with the GAPDH gene  
- Correct amplification from **Chromosome 12**

### Off-Target Binding
- No significant off-target amplification detected  
- No unintended primer binding within 2,000 bp on other chromosomes  
- Minimal risk of pseudogene amplification  

---

##  Primer Quality Evaluation

- **GC Content:** Within optimal range (40–60%)  
- **GC Clamp:** Present at the 3′ ends, ensuring stable binding  
- **Secondary Structures:** Low risk of primer-dimers and hairpins  
- **Specificity:** High specificity for GAPDH  

---

##  Final Specificity Statement

> **The primer pair is specific to GAPDH on Chromosome 12 and does not show significant off-target amplification in the human genome.**

---
