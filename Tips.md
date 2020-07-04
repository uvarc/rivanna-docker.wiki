## Tips for Building Docker Images

### Choose base image (`FROM`)
* For simple package installation, use `alpine`.
    * Example: [Inkscape](https://github.com/uvarc/rivanna-docker/tree/master/inkscape)
* Start from a [Docker official image](https://docs.docker.com/docker-hub/official_images/) if possible.
* Use the `-slim` tag if provided.

### Label yourself as maintainer (`LABEL`)
```Dockerfile
LABEL maintainer=<user>@virginia.edu
```

### Clean up after installation
The installation command and clean up command **must be in the same `RUN` statement**.

#### `apt-get` (Debian/Ubuntu)

```Dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
        ... && \
    rm -rf /var/lib/apt/lists/*
```  

* Flag `-y` is needed
* Use `--no-install-recommends` to avoid installing unnecessary packages
* Line breaks are optional

#### `yum` (RHEL/CentOS)

```Dockerfile
RUN yum -y install ... && \
    yum -y clean all && rm -rf /var/cache/yum
```

#### `apk` (Alpine)

```Dockerfile
RUN apk add --no-cache ...
```

No separate clean up is needed.

#### `conda` (Anaconda/Miniconda)

```Dockerfile
RUN conda install ... && \
    conda clean --all
```

#### `pip`

```Dockerfile
RUN pip install --no-cache-dir ...
```

### Reduce the number of `RUN` statements
But it is not necessary to concatenate everything into one `RUN` command.
* Example: [Hydrator](https://github.com/uvarc/rivanna-docker/tree/master/hydrator) has one for `apt-get` and another for the software.

### Add environment variables (`ENV`)
* Add `PATH`, `LD_LIBRARY_PATH`, etc. for user's convenience.
* Set `LC_ALL C` (or some other locale).

### Set default run command (`ENTRYPOINT`)
This is the command that will be executed upon `singularity run <app>_<tag>.sif` or equivalently `./<app>_<tag>.sif`.
