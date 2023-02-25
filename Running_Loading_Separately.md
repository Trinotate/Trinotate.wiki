# Executing / Loading into Trinotate Separately

Certain software tools such as those provided by [DTU Health Tech](https://www.healthtech.dtu.dk/about) have restricted licensing that prevent distribution, and so these cannot be included in our Docker or Singularity images and must be obtained/installed separately by users.

These, in particular, include both TmHMM and SignalP utilities. While these can be installed natively and automatically run by Trinotate, they cannot be automatically run via the Docker/Singularity images.  Instructions below provide for execution and loading of the results into the Trinotate sqlite database.

## TmHMM

TmHMM v2 can be run like so:

```
   tmhmm --short $transdecoder_pep > tmhmm.v2.out

```

and loaded into Trinotate like so:

```
    Trinotate --db $sqlite_db --LOAD_tmhmmv2 tmhmm.v2.out

```

>If DeepTmHMM is used, then load using 'Trinotate --db <sqlite.db> --LOAD_deeptmhmm <file.gff3>'


## SignalP v6

SignalP v6 can be run like so:

```
    signalp6 --fastafile $transdecoder_pep --output_dir sigP6outdir --format none --organism euk --mode fast

```

and loaded into Trinotate like so:

```
   Trinotate --db $sqlite_db --LOAD_signalp sigP6outdir/output.gff3
```


  