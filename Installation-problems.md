# Installation

```bash
$ conda install mamba -n base -c conda-forge  # "mamba" is much much faster than the "conda" command!
$ mamba create -n mitozEnv -c bioconda mitoz
$ source activate mitozEnv   # or use "mamba" or "conda" instead of "source" the command here.

$ circos --modules # check if all Perl modules required by circos are installed. Some modules could still be missing (don't know why conda did not fix them automatically). Similar problems can be seen at https://github.com/bioconda/bioconda-recipes/issues/9830

# Now we are ready to go:
$ mitoz # all subcommands are within this command now!

$ mitoz-tools # some useful tools for mitochondrial genome analysis
```

If the above installation method does not work for you, you can try
```bash
$ conda install mamba -n base -c conda-forge  # "mamba" is much much faster than the "conda" command!
$ mamba env create -n mitozEnv  -f mitozEnv.yaml
$ conda activate mitozEnv
$ pip install ./mitoz-3.2.tar.gz # please download the newest version
# or 
$ tar -zxvf mitoz-3.2.tar.gz
$ cd mitoz-3.2
$ python3 setup.py install
```

**The newest version may not always be available on bioconda, because it takes time for the bioconda team to incorporate a new version of software into the bioconda channel. Thus, in this case, you may want to use the second method for installation.**

# Problems
## mamba installation
```bash
$ conda install mamba -n base -c conda-forge
Collecting package metadata (current_repodata.json): done
Solving environment: / 
The environment is inconsistent, please check the package plan carefully
The following packages are causing the inconsistency:

  - defaults/linux-64::python-language-server==0.34.1=py38_0
  - defaults/noarch::python-jsonrpc-server==0.3.4=py_1                                                  
\ failed with initial frozen solve. Retrying with flexible solve.
```

Possible solutions:

```bash
$ conda clean -a -y
```
and try again.

Or, install the `mamba` into a separate environment:

```bash
$ conda create -n mambaEnv -c conda-forge mamba
# and then use the `mamba` command within this env:
$ conda activate mambaEnv
```

Please use Google to find the solution that works for you. 

**Or, you can simply keep using the `conda` command (just replace the `mamba` with `conda`) to install MitoZ, which might cost you extra time though.**