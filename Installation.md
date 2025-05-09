## Installation using conda
The most straightforward way to install `CAGEcleaner` and to keep it from meddling with your other installed tools is by creating a fresh `conda` environment. You can install `CAGEcleaner` either directly from Bioconda 
```
conda create -n cagecleaner -c conda-forge -c bioconda python=3.12
conda install -c bioconda cagecleaner
```
or by using the `conda` yml environment file in this repo.
```
conda env create -f env.yml
```

## Installation using pip
`CAGEcleaner` is also installable from PyPi using `pip`.
```
pip install cagecleaner
```

## Installation using this repo
It is also possible to install CAGEcleaner by cloning this repository and running the following command at the root of your local copy of this repository.
```
pip install .
```