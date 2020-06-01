## Tips for Building Docker Images

### Choice of base OS (`FROM`)
* For simple package installation, use `alpine`.
    * Example: [Inkscape](https://github.com/uvarc/rivanna-docker/tree/master/inkscape)
* Start from a [Docker official image](https://docs.docker.com/docker-hub/official_images/) if possible.
* Use the `-slim` tag if provided.

### Label yourself as maintainer (`LABEL`)
* `LABEL maintainer=<user>@virginia.edu`

### Clean up after installation
The clean up command and installation command **must be in the same `RUN` command**.

* `apt-get`  
```
RUN apt-get update && apt-get install -y --no-install-recommends \
    ... && \
    rm -rf /var/lib/apt/lists/*
```  
    * This syntax is mandatory!
        * Update and install must have `&&`
        * Flag `-y` is needed
        * Use `--no-install-recommends` to avoid installing unnecessary packages
        * Line breaks are optional
