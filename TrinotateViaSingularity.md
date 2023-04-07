# Running Trinotate via Singularity

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/singularity_logo.png" width=200 >

Singularity is easier and safer to use than Docker, and is our preferred method for running Trinity. All modern releases of Trinity have a Singularity image (.simg) offered for download from our [Trinotate Singularity Image Archive](https://data.broadinstitute.org/Trinity/TRINOTATE_SINGULARITY/).  If you have [Singularity](https://sylabs.io/docs/) installed and the .simg file downloaded, you can run Trinotate interactively like so:

```
    %  singularity shell -e trinotate.simg

    # and for convenience, set the TRINOTATE_HOME environmental variable to 
    #  where Trinotate is installed in the image:

    %  export TRINOTATE_HOME=/usr/local/src/Trinotate

```

Access the Trinotate usage info like so:

```
   %  $TRINOTATE_HOME/Trinotate

```


>Because tmhmm and signalp cannot be distributed within the image, these must be [installed separately](https://github.com/Trinotate/Trinotate/wiki/Running_Loading_Separately).  You can use Trinotate in the singularity image to load the results.
