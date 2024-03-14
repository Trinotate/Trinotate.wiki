
>Please note, Trinotate is no longer under active development or support as of March, 2024. Please continue to use it as long as it fits your needs, and feel free to fork the codebase and extend to your liking.


# Trinotate: Transcriptome Functional Annotation and Analysis
<img src="https://raw.githubusercontent.com/wiki/Trinotate/Trinotate/images/TrinotateLogo.png" />

## Background

Trinotate is a comprehensive annotation suite designed for automatic functional annotation of transcriptomes, particularly de novo assembled transcriptomes, from model or non-model organisms. Trinotate makes use of a number of different well referenced methods for functional annotation including homology search to known sequence data (BLAST+/SwissProt), protein domain identification (HMMER/PFAM), protein signal peptide and transmembrane domain prediction (signalP/tmHMM), and leveraging various annotation databases (eggNOG/GO/Kegg databases). All functional annotation data derived from the analysis of transcripts is integrated into a SQLite database which allows fast efficient searching for terms with specific qualities related to a desired scientific hypothesis or a means to create a whole annotation report for a transcriptome.

Trinotate includes [TrinotateWeb](TrinotateWeb), which provides a locally-driven web-based graphical interface for navigating transcriptome annotations and analyzing transcript expression and differential expression using the Trinity/RSEM/Bioconductor analysis framework.

<img src="https://raw.githubusercontent.com/wiki/Trinotate/Trinotate/images/trinityWebLogo.png" height=300 />

Visit the outline on the upper right side of this page for documentation on installing and running Trinotate.   

## Short video on functional annotation with Trinotate


<a href="http://www.youtube.com/watch?feature=player_embedded&v=gsKmSjoWjH4" target="_blank">
<img src="http://img.youtube.com/vi/gsKmSjoWjH4/0.jpg" 
alt="Functional Annot on Youtube" height="500" border="10" /></a>

Click on the video above to watch on YouTube.

## Contact Us
User support for Trinotate is provided at the Trinotate Google Group:  [https://groups.google.com/forum/?hl=en#!forum/trinotate-users](https://groups.google.com/forum/?hl=en#!forum/trinotate-users)


## References

A proper 'Trinotate and TrinotateWeb' paper might eventually be written...  In the meantime, the best reference for Trinotate is this, where we describe the basics and application of the Trinotate annotation to the Axolotl transcriptome:


Bryant DM, Johnson K, DiTommaso T, Tickle T, Couger MB, Payzin-Dogru D, Lee
TJ, Leigh ND, Kuo TH, Davis FG, Bateman J, Bryant S, Guzikowski AR, Tsai SL,
Coyne S, Ye WW, Freeman RM Jr, Peshkin L, Tabin CJ, Regev A, Haas BJ, Whited JL. 
A Tissue-Mapped Axolotl De Novo Transcriptome Enables Identification of Limb
Regeneration Factors. Cell Rep. 2017 Jan 17;18(3):762-776. doi:
10.1016/j.celrep.2016.12.063. [PubMed PMID: 28099853; PubMed Central PMCID:
PMC5419050.](https://www.cell.com/cell-reports/fulltext/S2211-1247(16)31770-3)


### Notable uses of Trinotate and Benchmarking

EnTAP: Bringing faster and smarter functional annotation to non-model eukaryotic transcriptomes
Alexander J. Hart, Samuel Ginzburg, Muyang (Sam) Xu, Cera R. Fisher, Nasim Rahmatpour, Jeffry B. Mitton, Robin Paul, Jill L. Wegrzyn [Mol Ecol Resour
. 2020 Mar;20(2):591-604. doi: 10.1111/1755-0998.13106. Epub 2019 Dec 31.](https://onlinelibrary.wiley.com/doi/full/10.1111/1755-0998.13106)

