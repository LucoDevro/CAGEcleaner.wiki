## Installation using conda
The most straightforward way to install `CAGEcleaner` and to keep it from meddling with your other tools is by creating a fresh `conda` environment. You can install `CAGEcleaner` either directly from Bioconda 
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

## Docker
CAGEcleaner is available as a Docker image from DockerHub. There is no entrypoint set up so running `CAGEcleaner` requires prepending your CAGEcleaner command with the appropriate Docker commands.
```
docker pull lucodevro/cagecleaner
```


## Installation using pip
`CAGEcleaner` is also directly installable from PyPi using `pip`.
```
pip install cagecleaner
```

## Installing the development version in this repo
Alternatively, it is also possible to install the latest semi-stable development version by cloning this repository and running the following command at the root of your local download of this repository.
```
pip install .
```