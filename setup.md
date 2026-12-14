
# The environment

I would recommend using a consistent environment for everything. 

Gadget depends on a few basic libraries: gcc, fftw-3, hdf5. The `modules.sh` loads these modules as needed on Trillium, but for other systems, the appropriate models or paths can be updated.

The `paths.sh` sets a few paths used by these scripts for later. In particular, if you change the directory structure, you may want to update the associated paths.

# Setting up software

The primary software needed to run N-body models is Gadget-4 and Agama. 

## Julia

In addition to some python scripts, I use Julia for most of my analysis, as a language which is efficient and by default vectorized (I also like Julia's language design more than python's!). To setup the Julia environment, I recommend the following steps

- Install Julia via `juliaup`. See julialang.org, but this is simply available through `curl -fsSL https://install.julialang.org | sh` or load using 

## Python

Besides `Agama`, we only need `numpy` and `hdf5`, and `setuptools` to install Agama

If an appropriate development version of python is unavailable, the best option would be to install miniconda, which should install a compatible python version. (For example, the shared object library may not exist; or python may have been compiled with a newer GLIBC than julia..). If installing miniconda, ensure the LIBRARY_PATH and LD_LIBRARY_PATH include the miniconda lib directory.

To use the system python installation in julia with PythonCall, set the environment variable `JULIA_CONDAPKG_BACKEND="Null".



## Agama

Agama (https://agama.software/) is a library which can evaluate potentials, integrate orbits, and includes various other utilities for N-body dynamical modelling. To install Agama:

```bash
# download the source, unzip, and change to source directory
# I typically keep source files in a directory like ~/source
wget https://github.com/GalacticDynamics-Oxford/Agama/archive/master.zip 
unzip master.zip
cd Agama-master 

# install Agama
pip install . --no-build-isolation
# the old command is python setup.py install --user

# place a link to agama in ~/.local/lib so Gadget can find the library later
ln -s $(pwd)/agama.so ~/.local/lib/agama.so 
```

The `/gadget/` directory contains instructions on how to compile gadget-4 with a custom Agama plugin and my makefile options. 



## Gadget

Now with everything compiled, time for the last hurdle (hopefully the easiest). 

