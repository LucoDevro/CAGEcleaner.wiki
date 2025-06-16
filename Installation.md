## Installing from Bioconda
This the recommended and most straightforward way to install `CAGEcleaner`. It should work on any Linux or MacOS system. Create a fresh `conda` environment as well to keep it from meddling with your other tools. You can install `CAGEcleaner` either directly from Bioconda 
```
conda create -n cagecleaner -c bioconda -c conda-forge cagecleaner
```
or by using the `conda` yml environment file in this repo.
```
conda env create -f env.yml
```
Then start using it by activating the `conda` environment.
```
conda activate cagecleaner
```

## Pulling the Docker image
Alternatively, CAGEcleaner is available as a Docker image from DockerHub. This is one of the recommended ways to run CAGEcleaner on Windows (the other one being turning on Windows' WSL feature).

```
docker pull lucodevro/cagecleaner
```

There is no entrypoint set up so running `CAGEcleaner` requires prepending your CAGEcleaner command with the appropriate Docker commands.

```
docker run lucodevro/cagecleaner -v <your-cblaster-session>:session.json -v <your-output-folder>:output \
cagecleaner -s session.json -o output
```

## Installing from PyPi
`CAGEcleaner` is also installable from PyPi using `pip`, yet we know there may be issues with getting the NCBI Datasets CLI and/or Entrez Direct installed properly. So either install these dependencies separately or use one of the other installation options of CAGEcleaner.
```
pip install cagecleaner
```

## Installing from GitHub
Alternatively, it is also possible to install the latest semi-stable development version by cloning this repository and running the following command at the root of your local copy of this repository.
```
pip install .
```