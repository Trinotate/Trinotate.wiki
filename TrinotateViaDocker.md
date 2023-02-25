# Running Trinotate via Docker

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/docker_logo.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/r/trinityrnaseq/trinotate), which contains Trinity and all software used for downstream analyses supported within the larger Trinity framework.

Pull the latest Docker image for Trinity like so:

```
    % docker pull trinityrnaseq/trinotate
```

Run Trinotate interactively like so:

```
    % docker run --rm -it \
                 -v `pwd`:/data \
                 -v /tmp:/tmp \
                 -e TRINOTATE_HOME=/usr/local/src/Trinotate \
                 trinityrnaseq/trinotate bash
```

Then cd to /data to access the contents of your earlier working directory.

The $TRINOTATE_HOME environmental variable indicates the path to where Trinotate is installed.

```
     % $TRINOTATE_HOME/Trinotate
```

to access the usage menu.

>Because tmhmm and signalp cannot be distributed within the image, these must be [installed separately](https://github.com/Trinotate/Trinotate/wiki/Running_Loading_Separately).  You can use Trinotate in the singularity image to load the results.



