## Installation using conda
The most straightforward way to install `CAGEcleaner` and to keep it from meddling with your other installed tools is by creating a fresh `conda` environment. You can install `CAGEcleaner` either directly from Bioconda 
```
conda create -n cagecleaner -c conda-forge -c bioconda python=3.12
conda activate cagecleaner
conda install -c bioconda cagecleaner
```
or by using the `conda` yml environment file in this repo.
```
conda env create -f env.yml
```

## Docker
CAGEcleaner is available as a Docker image from DockerHub in case you have issues setting it up for your system.
```
docker pull lucodevro/cagecleaner
```


## Installation using pip
`CAGEcleaner` is also directly installable from PyPi using `pip`.
```
pip install cagecleaner
```

## Installing the development version in this repo
Alternatively, it is also possible to install the latest semi-stable development version by cloning this repository and running the following command at the root of your local copy of this repository.
```
pip install .
```