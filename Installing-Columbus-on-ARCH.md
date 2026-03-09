To start, one needs to load the necessary modules.
```
[From Yicheng, consider changes necessary for other HPC]
[Note that there are binary versions of COLUMBUS, which is faster to use after unzipping. However there could be problems with codes when using compiled version if the system (glibc) is too old. ]
module unload py-numpy
module load intel/2022.2-dpcpp
module load python
module load cmake
[mpi and mkl should also be loaded]
```

Now OpenMolcas is installed. It requires python3 and MKL. A special version of OpenMolcas is required: [Columbus / OpenMolcas for Columbus 7 · GitLab](https://gitlab.com/columbus-program-system/OpenMolcas)

```
git clone https://gitlab.com/columbus-program-system/OpenMolcas.git
cd OpenMolcas
mkdir build
cd build
cmake -D LINALG=MKL ../
[sometimes gfortran will be used to cmake. consider CMAKE_Fortran_COMPILER=mpiifort]
make
```
( If you do not have executable file pymolcas in build after make, you need to find a way to restart the whole process.)
Now, one needs to load the (different than before) modules necessary to compile COLUMBUS. Open a new tab in MobaXterm before proceeding.

```
module load intel/19.1.2.254
module load python
module load cmake
```

Then GlobalArrays is compiled, which requires openMPI. I downloaded it from https://github.com/GlobalArrays/ga/releases/download/v5.8.2/ga-5.8.2.tar.gz

```
wget https://github.com/GlobalArrays/ga/releases/download/v5.8.2/ga-5.8.2.tar.gz
tar -xzvf ga-5.8.2.tar.gz
cd ga-5.8.2
mkdir GA
./configure prefix=/home/cavanes1/[place to install it]/ga-5.8.2/GA
make
make install
```

Then Columbus is compiled. First I download the source code as a tarball: https://gitlab.com/columbus-program-system/columbus/-/archive/v7.2/columbus-v7.2.tar.gz.

```
wget https://gitlab.com/columbus-program-system/columbus/-/archive/v7.2/columbus-v7.2.tar.gz
tar -xzvf columbus-v7.2.tar.gz
```

After extracting, edit the install.config file (example: /home/cavanes1/C72/columbus-v7.2/install.config). `MOLCAS`, `COLUMBUS`, and `DALTON` lines need to be edited. [The MPI terms paths should also be changed. In the current COLUMBUS, the install.config file does not include information on MPI paths. ]
```
GREP /bin/grep
GMAKE gmake
TAR /bin/tar
RANLIB /usr/bin/ranlib
CPPL icpc -E -traditional
BLASLIBRARY   -Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_ilp64.a ${MKLROOT}/lib/intel64/libmkl_core.a ${MKLROOT}/lib/intel64/libmkl_sequential.a ${MKLROOT}/lib/intel64/libmkl_scalapack_ilp64.a ${MKLROOT}/lib/intel64/libmkl_blacs_intelmpi_ilp64.a -Wl,--end-group -lpthread -lm -ldl
LAPACKLIBRARY -Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_ilp64.a ${MKLROOT}/lib/intel64/libmkl_core.a ${MKLROOT}/lib/intel64/libmkl_sequential.a ${MKLROOT}/lib/intel64/libmkl_scalapack_ilp64.a ${MKLROOT}/lib/intel64/libmkl_blacs_intelmpi_ilp64.a -Wl,--end-group -lpthread -lm -ldl
MACHINEID linux64.ifc
GUNZIP /bin/gunzip
GACOMMUNICATION MPI
MPI_MAINDIR /data/apps/linux-centos8-cascadelake/intel-19.1.2.254/openmpi-3.1.6-d5iqzgx77lspks5kuha5bexs6ikhjrl7
MPI_CC /data/apps/linux-centos8-cascadelake/intel-19.1.2.254/openmpi-3.1.6-d5iqzgx77lspks5kuha5bexs6ikhjrl7/bin/mpicc
MPI_LD /data/apps/linux-centos8-cascadelake/intel-19.1.2.254/openmpi-3.1.6-d5iqzgx77lspks5kuha5bexs6ikhjrl7/bin/mpif90 -Wl,-z,muldefs
MPI_FC /data/apps/linux-centos8-cascadelake/intel-19.1.2.254/openmpi-3.1.6-d5iqzgx77lspks5kuha5bexs6ikhjrl7/bin/mpif90 -Wl,-z,muldefs
PSCRIPT
GAVERSION GA53
VMOLCAS 8.0
MOLCAS /home/cavanes1/C72tOM/OpenMolcas/build
MPI_LIBS /data/apps/linux-centos8-cascadelake/intel-19.1.2.254/openmpi-3.1.6-d5iqzgx77lspks5kuha5bexs6ikhjrl7/lib/libmpi.so
MPI_STARTUP /data/apps/linux-centos8-cascadelake/intel-19.1.2.254/openmpi-3.1.6-d5iqzgx77lspks5kuha5bexs6ikhjrl7/bin/mpirun -np _NPROC_ _EXE_ _EXEOPTS_
COLUMBUS /home/cavanes1/C72tOM/columbus-v7.2/Columbus
DALTON /home/cavanes1/C72tOM/columbus-v7.2/Columbus/source/dalton
COLUMBUSVERSION 7.2
INSTALLOPTION NOGA_INSTALL
```
Then copy all the files in the GlobalArrays lib director to the Columbus directory

`cp [global arrays install directory]/lib/* [Columbus directory]/Columbus/`

Then Columbus is compiled. First, the input program

`./install.automatic cpan`

Then installing the serial components

`./install.automatic -p linux64.ifc standard grad`

Finally, installing the parallel component

`./install.automatic -p linux64.ifc parallel`