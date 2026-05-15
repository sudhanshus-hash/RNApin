# RNApin: Identification of Protein-Interacting Nucleotides in an RNA Sequence Using Composition Profile of Tri-Nucleotides

RNApin is a computational web server developed for predicting protein-interacting nucleotides in RNA sequences.

RNA-protein interactions play important roles in translation, gene expression, gene regulation, RNA stability, and many cellular processes. RNApin helps identify nucleotide positions in RNA that are likely to interact with proteins using machine learning-based prediction models.

Web Server: https://webs.iiitd.edu.in/raghava/rnapin

## Citation

Panwar, B., and Raghava, G. P. S. Identification of protein-interacting nucleotides in a RNA sequence using composition profile of tri-nucleotides. Genomics, 105(4), 197-203, 2015.

https://doi.org/10.1016/j.ygeno.2015.01.005

This tool and dataset is also available on Zenodo at https://doi.org/10.5281/zenodo.20199364


## About the Research

RNA-protein interactions are essential for several biological processes, including protein translation, gene expression, RNA processing, and gene regulation. RNA-binding proteins interact with specific nucleotide regions in RNA molecules, and these interactions are important for normal cellular function.

Failure or disruption of RNA-protein interactions is associated with several human genetic diseases, including fragile X syndrome, spinal muscular atrophy, myotonic dystrophy, paraneoplastic neurologic syndromes, and fragile X tremor ataxia syndrome.

Although many methods exist for predicting RNA-interacting residues in proteins, limited methods were available for identifying protein-interacting nucleotides in RNA sequences. RNApin was developed to address this gap.

Data Compilation: Protein-interacting RNA chains were collected from the PRIDB database. A total of 1546 protein-interacting RNA chains were retrieved, and a 25% non-redundant dataset of 208 RNA chains was created using BLASTCLUST. Using a 5 Å distance cutoff, 10,198 protein-interacting nucleotides and 36,384 non-interacting nucleotides were identified.

Methodology: RNApin uses sliding window-based patterns and machine learning models to classify nucleotides as protein-interacting or non-interacting. Different feature approaches were tested, including binary profile of patterns, mono-nucleotide composition, di-nucleotide composition, and tri-nucleotide composition.



## Key Features

### 1. Protein-Interacting Nucleotide Prediction

Predictive Modeling: Allows users to submit RNA sequences and predict nucleotide positions that are likely to interact with proteins.

Residue-Level Prediction: RNApin predicts interaction status for individual nucleotides rather than classifying the whole RNA sequence.

Probability Score: The web server provides a probability score for each nucleotide, ranging from 0 to 9.

Default Classification: Scores from 0 to 4 indicate non-protein-interacting nucleotides, while scores from 5 to 9 indicate protein-interacting nucleotides.



### 2. Tri-Nucleotide Composition-Based Machine Learning

Binary Profile Model: The binary profile of patterns model achieved 56.35% accuracy with MCC 0.13.

Mono-Nucleotide Composition Model: The mono-nucleotide composition model achieved 52.76% accuracy with MCC 0.05.

Di-Nucleotide Composition Model: The di-nucleotide composition model achieved 76.31% accuracy with MCC 0.45.

Tri-Nucleotide Composition Model: The best tri-nucleotide composition profile model achieved 84.62% accuracy with MCC 0.62 and AUC 0.889.

Best Model: The SVMlight model using tri-nucleotide composition profile of patterns with a window length of 19 performed best.



### 3. Sequence Pattern Analysis

Amino Acid Interaction Preference: The study found that arginine, lysine, and glycine were the most preferred amino acids interacting with RNA nucleotides.

Nucleotide Composition: No major difference was observed in simple nucleotide composition between protein-interacting and non-interacting nucleotides.

Preferred Di-Nucleotides: AC, CA, GA, and UU were more preferred in protein-interacting patterns.

Preferred Tri-Nucleotides: ACA, ACC, AGA, CAC, CCA, GAG, UGA, and UUU were preferred in protein-interacting patterns.

Non-Preferred Tri-Nucleotides: AAG, AGG, CCG, CGC, GCG, GGC, GGG, GGU, UAA, UGG, and UUC were more common in non-interacting patterns.



## Applications

RNA-Protein Interaction Studies: RNApin can help identify nucleotide positions involved in RNA-protein binding.

RNA Functional Annotation: The tool can assist in annotating functional regions of RNA molecules.

Disease Biology: Since altered RNA-protein interactions are linked to several genetic diseases, RNApin can support disease-related RNA studies.

Structural Biology Support: RNApin can guide experimental studies by identifying probable protein-interacting nucleotide regions.

Transcriptomics Research: The tool can help analyze RNA sequences for potential protein-binding regions.

RNA Biology: RNApin provides a computational framework for studying sequence-level features associated with RNA-protein recognition.



## Contact and Authors

Prof. Gajendra P. S. Raghava  
Corresponding Author  

Email: raghava@imtech.res.in  

Bioinformatics Centre  
CSIR-Institute of Microbial Technology  
Sector 39A, Chandigarh, India  



## Support

This work was supported by the Council of Scientific and Industrial Research through the OSDD and GENESIS BSC0121 projects.

The work was also supported by the Department of Biotechnology, Government of India, through the BTISNET project.

This work has Institute of Microbial Technology communication number 026/2013.
