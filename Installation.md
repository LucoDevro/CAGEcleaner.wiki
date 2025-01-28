## Installation using conda
The most straightforward way to install `cagecleaner` and to keep it from meddling with your other installed tools is by using the `conda` yml environment file in this repo. **Make sure you have installed the NCBI Edirect utilities already.**

Set up the environment and activate it like this
```
conda env create -f env.yml
conda activate cagecleaner
```

## Installation using pip
`cagecleaner` is also readily installable from PyPi using `pip`. Make sure you have installed all dependencies listed at the [Software Requirements page](https://github.com/LucoDevro/cagecleaner/wiki/Software-requirements).
```
pip install cagecleaner
```