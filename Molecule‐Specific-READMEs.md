# TetrazolylTools
This is a group of codes that I have used in my research on the tetrazolyl neutral radical.

## Exclusives
These tools are only in this repository and have not been generalized to all molecules

### surfcurve.py
Given two points, this generates geom.all with linear synchronous transit points and calculates a curve plot using dat.x.

### stretching.py
This moves a single atom along a single Cartesian unit vector.

### vec.py
Generates geometries in the direction of a given Cartesian vector.
Other required inputs are step size (in units of multiples of the given vector) and number of steps, as well as the directory containing the initial geometry.
The initial geometry directory gets copied to new directories, each one having its geometry replaced by a generated point.
A job is then submitted for each of the generated directories.

### Geometry rippers

* angxyz.py: Converts one COLUMBUS geometry file into .xyz format.
* allangxyz.py: Does this for all geometries in a GEOMS directory.
* ghripper.py: Generates .xyz files with vectors included, one for each conical intersection search iteration of a polyhes listings file.

## Key inputs

### makscfky
This is the SCF key input. It describes 17 doubly-occupied orbitals and one open shell orbital.

### makmcky
This is the MCSCF key input. It describes 11 doubly-occupied orbitals and 9 complete active space orbitals.

### cidrtplky
This is the MRCI key input. It describes 5 frozen core orbitals, 6 doubly-occupied orbitals, and 9 complete active space orbitals.

### pscript.sh
This is a good parallel SLURM script input starting point. It is designed to run on the Rockfish cluster of ARCH.

## intcfl
C2v-symmetrized internal coordinate scheme.
Only the first 5 coordinates are nonzero in C2v symmetry.

# MethanethiolStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to IterativeStretcher, but is used to study methanethiol (CH3SH) instead of methyl radical (CH3).
This code is no longer receiving updates for the time being because the molecule is not conducive to the type of calculations that are desired.

This respository is used to run calculations of methanethiol geometries where either the C-S or the S-H bond is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
The default key inputs are for an active space of 6 DOCC + 7 RAS + 0 CAS + 3 AUX (orbitals).
The default key inputs for MRCI are for an active space of 6 CORE + 7 ACT + 3 AUX (orbitals).

# IterativeStretcher
Detailed information is not provided because this code is only intended for personal use.
This code replaces StretchExtractor.
This code is no longer receiving updates for the time being because the author is shifting their focus to a different molecule due to feasibility issues caused by the large number of required states.
The default key inputs are for an active space of 1 DOCC (CORE for MRCI) + 10 CAS (orbitals).

This respository is used to run calculations of methyl radical (CH3) geometries where a C-H bond is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.

# PlaneDistorter
Detailed information is not provided because this code is only intended for personal use.
This code is similar to IterativeStretcher, but involves a different set of geometries.
This code will soon be modified to an upgraded supercomputer system.
This code is no longer receiving updates for the time being because the author is shifting their focus to a different molecule.
The default key inputs are for an active space of 1 DOCC (CORE for MRCI) + 10 CAS (orbitals).

This respository is used to run calculations of methyl radical (CH3) geometries where the carbon atom is moved perpendicular from the hydrogen-containing plane.
It runs an initial point with SCF and MCSCF, and then runs adjacent points using the orbitals of the previous point as a starting point.

# ThiiraneStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to PhosphineStretcher, but is used to study thiirane, also known as ethylene sulfide, instead of phosphine (PH3).

This respository is used to run calculations of thiirane geometries where the S-CC distance is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
The default key inputs are for an active space of 12 DOCC + 6 CAS (orbitals).

# PhosphineStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to MethanethiolStretcher, but is used to study phosphine (PH3) instead of methanethiol (CH3SH).
This code is not receiving updates for the time being due to difficulties in calculation caused by interference between Rydberg and d orbitals mixing with antibonding orbitals.

This respository is used to run calculations of phosphine geometries where either the P-H bond or the PH-HH distance is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
The default key inputs are for an active space of 5 DOCC + 9 CAS (orbitals).
The default key inputs for MRCI are for an active space of 5 CORE + 9 ACT (orbitals).
The optimal basis set was being explored and was thought to possibly be a variation of cc-pVTZ for P and cc-pVDZ for H.

# MethylamineStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to MethanethiolStretcher, but is used to study methylamine (CH3NH2) instead of methanethiol (CH3SH).
This code is used only to run tests, and not to generate new data for publication.

This respository is used to run calculations of methylamine geometries where the C-N bond is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
Note that files ending in 2 generate geometries in the same fashion as MethanethiolStretcher.

# ContractedMethyl
Detailed information is not provided because this code is only intended for personal use.
This code is no longer receiving updates for the time being because the author is shifting their focus to a different molecule.

This respository is used to run calculations on Molpro of methyl radical (CH3) geometries where a C-H bond is altered from equilibrium.
It runs points simultaneously with SCF, MCSCF, and internally contracted MRCI.

## Workflow
1. Make a directory
2. Upload the python files to the directory
3. Edit stretching.py with the desired settings such as ID and geometry distortion
   - If not doing MRCI, change partition to shared, change core allocation (including removing -t 24), and remove CI instructions
4. Run stretching.py to submit jobs to SLURM
5. Extract energies by running ee.py
   - Change CI variable from True if not doing MRCI
6. View surfaces using Jupyter notebook

# ContractedMethanethiol
Detailed information is not provided because this code is only intended for personal use.
This code is similar to ContractedMethyl, but is used to study methanethiol (CH3SH) instead of methyl radical (CH3).

This respository is used to run calculations on Molpro of methanethiol geometries where either the C-S or the S-H bond is altered from equilibrium.
It runs points simultaneously with SCF, MCSCF, and internally contracted MRCI.

## Workflow
1. Make a directory
2. Upload the python files to the directory
3. Edit stretching.py with the desired settings such as ID and geometry distortion
   - If not doing MRCI, change partition to shared, change core allocation (including removing -t 24), and remove CI instructions
4. Run stretching.py to submit jobs to SLURM
5. Extract energies by running ee.py
   - Change CI variable from True if not doing MRCI
6. View surfaces using Jupyter notebook
