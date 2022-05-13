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