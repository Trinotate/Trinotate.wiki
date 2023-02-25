## 1. Software Required

>If you can use Docker or Singularity, no software installations required (except TmHMM and SignalP due to licensing restrictions). See the Trinotate Docker/Singularity guide for more info.


* ### Trinotate

    [Download Trinotate here](https://github.com/Trinotate/Trinotate/releases)

* ### Trinity
    [Trinity](http://trinityrnaseq.github.io/) includes support for expression and DE analysis using RSEM and Bioconductor ([download here](https://github.com/trinityrnaseq/trinityrnaseq/releases))

>Note, Trinity is not absolutely required.  It is possible to use Trinotate with other sources of transcript data as long as suitable inputs are available - see Inputs to Trinotate.

* ### [TransDecoder](http://transdecoder.github.io) for predicting coding regions in transcripts
    [Download TransDecoder here](https://github.com/TransDecoder/TransDecoder/releases)

* ### SQLite (required for database integration):
    http://www.sqlite.org/

* ### NCBI BLAST+: Blast database Homology Search ([Download latest version here](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)).
    http://www.ncbi.nlm.nih.gov/books/NBK52640/

Or

* ### Diamond Blast: Ultra-fast alternative to NCBI BLAST
     https://github.com/bbuchfink/diamond

## Below are optional but recommended:

* ### HMMER/PFAM Protein Domain Identification:
    http://hmmer.org/

* ### Infernal for Noncoding RNA Identification:
    http://eddylab.org/infernal/



* ### signalP v6 (free academic download)
    https://services.healthtech.dtu.dk/service.php?SignalP


* ### tmhmm v2 (free academic download)

>Note, the latest version of TmHMM is DeepTMHMM: https://dtu.biolib.com/DeepTMHMM and Trinotate is compatible with this as well, but installation is far more complex and execution more time consuming than tmhmm v2, so we will continue to support tmhmm v2 for now.

https://services.healthtech.dtu.dk/service.php?TMHMM-2.0

```
Edit the header lines of the scripts `tmhmm` and `tmhmmformat.pl` to read exactly as:

    #!/usr/bin/env perl

Then, edit line 33 of tmhmm:
   #$opt_basedir = "/usr/cbs/packages/tmhmm/2.0c/tmhmm-2.0c/";
as:
   $opt_basedir = "/path/to/your/directory/containing/basedir/tmhmm-2.0c/"

removing the comment '#' and setting the path to the directory where you installed the software.

```


![](https://trinotate/images/terminal-RNAMMER-test.png)

## 2. Sequence Databases Required
Trinotate **relies heavily on SwissProt and Pfam**, and custom protein files are generated as described below to be specifically used with Trinotate. You can obtain the protein database files by running this Trinotate build process.  This step will download several data resources including the latest version of swissprot, pfam, and other companion resources, create and populate a Trinotate boilerplate sqlite database (**Trinotate.sqlite**), and yield ***uniprot_sprot.pep*** file to be used with BLAST, and the **_Pfam-A.hmm.gz_** file to be used for Pfam searches. Run the build process like so:

    $TRINOTATE_HOME/admin/Build_Trinotate_Boilerplate_SQLite_db.pl  Trinotate

and once it completes, it will provide to you:

    Trinotate.sqlite
    uniprot_sprot.pep
    Pfam-A.hmm.gz

Prepare the protein database for blast searches by:

    makeblastdb -in uniprot_sprot.pep -dbtype prot

Uncompress and prepare the Pfam database for use with 'hmmscan' like so:

    gunzip Pfam-A.hmm.gz
    hmmpress Pfam-A.hmm


## 3. Running Sequence Analyses
* ### Files needed for execution

  - **Trinity.fasta** - Final product containing all the transcripts assembled by Trinity

  -  **Trinity.fasta.transdecoder.pep** - Most likely Longest-ORF peptide candidates generated from the Trinity Assembly. Instructions for generation of this file can be found here: [http://transdecoder.github.io/](http://transdecoder.github.io/)

* ### Capturing BLAST Homologies
![](https://trinotate/images/BLAST.png)

BLAST information 
Instructions for installation of command line stand alone blast can be found here:
http://www.ncbi.nlm.nih.gov/books/NBK52640/ 
NOTE: This step will undoubtedly take the longest, for very large files execution on a multi-cpu server HPC environment is highly recommended, and your thread count should be equal to the number of CPU's present on the node the job is run on.

### Blast Commands
| Command | Description |
| --- | --- |
| `blastx -query Trinity.fasta -db uniprot_sprot.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 -evalue 1e-3 > blastx.outfmt6` | Search Trinity transcripts |
| `blastp -query transdecoder.pep -db uniprot_sprot.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 -evalue 1e-3 > blastp.outfmt6` | Search Transdecoder-predicted proteins |


>Note use of '--max_target_seqs 1', and while this might not report the best match with dna-level searches [see Shah 2018](https://academic.oup.com/bioinformatics/advance-article-abstract/doi/10.1093/bioinformatics/bty833/5106166), I find it does seem to work as intuited with protein database searches.

In addition to searching uniprot_sprot.pep, you can search any other protein database and load the results in as a custom protein database. Searching Swissprot, however, is critical to Trinotate, because that's where it retrieves the various Kegg, GO, and Eggnog, etc., annotations from.

>Note
> - If you have access to a compute farm running LSF, SGE, PBS, or SLURM, consider using [HPC GridRunner](http://HpcGridRunner.github.io) to maximally parallelize your blast searches. 
>- **num_threads** should be equal to the amount of cores available
> - To see the number of cores of you machine, open up a **Terminal window** and hit `nproc` command (e.g bellow)
![](https://trinotate/images/nproc-terminal-window.png)

* ### Running HMMER to identify protein domains
![](http://trinotate/images/HMMER.PNG)

### hmmscan (HMMER) command:
| Command | Description |
| --- | --- |
| `hmmscan --cpu 12 --domtblout TrinotatePFAM.out Pfam-A.hmm transdecoder.pep > pfam.log` | Run hmmscan |
>Note
>- In `--cpu`, `12`should be replaced by amount of cores available
> - To see the number of cores of you machine, open up a **Terminal window** and hit `nproc` command

* ### Running signalP to predict signal peptides
![](http://trinotate/images/signalP.PNG)

### signalP command:
| Command | Description |
| --- | --- |
| `signalp -f short -n signalp.out transdecoder.pep` | Run signalP |

* ### Running tmHMM to predict transmembrane regions
![](http://trinotate/images/tmhmm.PNG)
### tmhmm command:
| Command | Description |
| --- | --- |
| `tmhmm --short transdecoder.pep > tmhmm.out` | Run tmhmm |

* ### Running RNAMMER to identify rRNA transcripts
![RNAMMER image](http://trinotate/images/rnammer.png)

RNAMMER was originally developed to identify rRNA genes in genomic sequences. To have it identify rRNA sequences among our large sets of transcriptome sequences, we first concatenate all the transcripts together into a single super-scaffold, run RNAMMER to identify rRNA homologies, and then transform the rRNA feature coordinates in the super-scaffold back to the transcriptome reference coordinates. The following script will perform all of these operations:

```
$TRINOTATE_HOME/util/rnammer_support/RnammerTranscriptome.pl
```

```
################################################################################
#
#  --transcriptome <string>      Transcriptome assembly fasta file
#
#  --path_to_rnammer <string>    Path to the rnammer software
#                                (ie.  /usr/bin/software/rnammer_v1.2/rnammer)
#
#  Optional:
#
#  --org_type <string>           arc|bac|euk   (default: euk)
#
################################################################################
```

And so, you might execute it like so:

```
$TRINOTATE_HOME/util/rnammer_support/RnammerTranscriptome.pl --transcriptome Trinity.fasta --path_to_rnammer /usr/bin/software/rnammer_v1.2/rnammer
```

Once complete, it will have generated a file:  **Trinity.fasta.rnammer.gff**, which can be loaded into Trinotate as described in sections below.

## 4. Now you can proceed to next phase [Loading Results into a Trinotate SQLite Database](https://github.com/Trinotate/Trinotate/wiki/Loading-generated-results-into-a-Trinotate-SQLite-Database-and-Looking-the-Output-Annotation-Report)
