## Instructions for Contribution

### Prerequisites

#### Access
1. rivanna-docker write access on GitHub
1. uvarc organization on Docker Hub
1. VM for building Docker images

#### Utilities
The following has been set up on the VM. If you are using your own machine, please install:
1. `docker`
1. `docker-pushrm` - add-on to push `README.md`  
https://github.com/christian-korneck/docker-pushrm
1. `git`

### Steps
1. Clone this repository
1. Build and test
    1. Prepare a `Dockerfile` (see [Tips](Tips))
        - Please provide the following labels:

            ```Dockerfile
            LABEL maintainer=<id>@virginia.edu
            LABEL homepage=https://...
            LABEL description=...
            LABEL moduleclass=...
            LABEL gpu=true  # Optional (default: false)
            ```
            The last four are needed for automated EasyBuild installation via `container2module` in [apps-tools](https://github.com/uvarc/apps-tools).
    1. Build with explicit tag (do not use `latest`): `docker build -t uvarc/<app>:<tag> .`  
       Use the app version (and suffix if needed) as the tag
    1. Test locally: `docker run --rm -it uvarc/<app>:<tag>`
    1. Convert to Singularity to test on Rivanna:  
       ```
       singularity build <app>-test.sif docker-daemon://uvarc/<app>:<tag>`
       scp <app>-test.sif <id>@rivanna.hpc.virginia.edu:
       ```
1. Write `README.md` for the app
1. Deploy
    1. Login to Docker Hub: `docker login`
    1. Push image to Docker Hub: `docker push uvarc/<app>:<tag>`
    1. Push `README.md` to Docker Hub (in subdirectory): `docker pushrm uvarc/<app>`
    1. Push to GitHub: `git add . && git commit -m "your message" && git push`
    1. Remember to logout: `docker logout`
1. Run on Rivanna
    1. `module load singularity`
    1. `singularity pull docker://uvarc/<app>:<tag>`
    1. To run the default command specified in `ENTRYPOINT`:  
       `./<app>_<tag>.sif`  
       Otherwise:  
       `singularity exec <app>_<tag>.sif <command>` or  
       `singularity shell <app>_<tag>.sif`
