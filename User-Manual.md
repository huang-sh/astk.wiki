Welcome to the ASTK wiki!
# Installation
It’s recommended to create a virtual environment to install ASTK:
```
## make sure you have installed anaconda
## create an environment named astk using conda
conda create -n astk -c conda-forge r-base=4.1 python=3.8 -y

## activate environment
conda activate astk

## install astk
pip install astk
```
And ASTK has some dependent R packages, you could install them by:
```
astk install -r
```
Note: ASTK should be installed in Linux system.
