Welcome to the wave-fenics wiki!

fenics-dolfinx is installed on baskerville using spack.
Files are in our shared project folder `/bask/projects/m/mhdz1996-wavefenics`.

You need to have a **compute node** to compile anything. 

You should first do something like:

`salloc --qos=epsrc --time=4:0:0` to get a login to a compute node.

To use:

```
module load OpenMPI
source /bask/projects/m/mhdz1996-wavefenics/spack/share/spack/setup-env.sh
spack load fenics-dolfinx
spack load cmake
```

I have compiled and run the 'performance-test'.