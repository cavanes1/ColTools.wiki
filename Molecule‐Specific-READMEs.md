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

## Basic description
This respository is used to run calculations of methanethiol geometries where either the C-S or the S-H bond is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
The default key inputs are for an active space of 6 DOCC + 7 RAS + 0 CAS + 3 AUX (orbitals).
The default key inputs for MRCI are for an active space of 6 CORE + 7 ACT + 3 AUX (orbitals).

## Adjusting to a different supercomputer
1. Modify how Python is loaded via module in scripts
2. Add the aug-cc-pvtz basis set to S.bas
3. Change allocation in scripts
4. Change time limits in scripts

### NERSC
Edit simul.py by replacing the script with:  

```bash
#!/bin/bash  
#SBATCH --job-name={name}  
#SBATCH -q regular  
#SBATCH -c 1  
#SBATCH -t 5:0:0  
#SBATCH -C cpu  
set -e  
module list  
module load python  
module list  
$COLUMBUS/runc > runls  
rm -r WORK  
sacct --name={name} --format="JobID,JobName,Elapsed,State"  
date
```

## Workflow to run SCF on each point before MCSCF
1. Upload GitHub repository using git clone
2. Rename the directory
3. Edit and run initialize.py
4. Run colinp with SCF and MCSCF
5. Edit and run simul.py
   - Change ID
   - Change limits and spacing
6. Extract energies
7. Plot energies

## Standard workflow after using simul.py
1. Make copy of the directory
2. Delete all directories other than the one closest to equilibrium
3. Remove SCF from that point's job control
4. Edit, copy, and run scripts

## Standard workflow (direct)
1. Upload GitHub repository using git clone
2. Rename the directory
3. Run initialize.py to prepare one initial geometry (3.4 Bohr for CS and 2.5(2) Bohr for SH)
   - Delete .git directory
4. Run colinp with SCF and  MCSCF to define the settings for that geometry
5. Run columbus (can do by submitting job to SLURM)
6. Remove SCF from job file
7. Run copyfunction
   - Copy directory
   - Remove and replace geom file
   - Remove and replace SLURM file
   - Move old directory's orbitals into new directory, and rename
   - Run columbus by submitting to SLURM
   - Repeat for each geometry
     - Or do slurmcop left and right
     - Should edit stretching.py and script.sh, then
     - Copy to lstretching.py and lscript.sh
8. Extract energies
9. Perform backup
10. Plot energies

## Fill in gaps
1. Change r to rf in stretching.py
2. Copy stretching.py to lstretching.py
3. Change rf to lf in lstretching.py
4. Change {name}s in fill.py from L/R to L.../R...
5. Run fill.py

## Change settings
1. Make a copy of the directory. This is important, as the MOCOEF directory of each geometry will become ruined when runcol.py is run.
2. Colinp at one of the geometries (default is 3.40)
   - Keep default ciudgin file if required by active space
2. Change cisrtin 60 K --> 200 K at that geometry
3. If necessary, change SD in runcol.py to the geometry in which step 1 was performed
4. Adjust {name}s in runcol.py
5. Run runcol.py

## Perform geometry optimization or saddle point search
1. Make a copy of the directory of the geometry you think is closest to the critical point of interest and navigate to that copy
2. Put the previously-calculated molecular orbital coefficients into place
3. Run colinp
4. Copy over cisrtin from just outside directory
5. Copy over and run pscript.sh

## Perform conical intersection search
1. Make a copy of the directory of the geometry you think is closest to the CI and navigate to that copy
2. Put the previously-calculated molecular orbital coefficients into place
3. Run colinp
   - 4 iterations
   - The keystroke order for the specific settings should be n 2 1 n y
4. Copy over cisrtin from just outside directory
5. Edit control.run to make ciudg parallel
6. Edit polyhesin such that scale 0.3, kscale 2, iheseq -1
7. Copy over and run pscript.sh
8. Change scale from 0.3 to 1 and resubmit pscript.sh
9. Resubmit as necessary, and change kscale to 0 when close to convergence (e-3).
   - If energy is increasing, decrease scale
   - If energy is decreasing and norm is decreasing too slowly, increase scale
### Polyhesin notes
#### kscale
- Set to 2 to get the energies degenerate, but this will not change the energy that much
- Set to 0 once you have found the degeneracy
#### scale
- Polishes up the energy
- Skip the default value of 0.1 and start out with a value of 0.3 instead
- Once you get to the degeneracy, change this to 1, you can even change it to 2 if you want
#### iheseq1
A value of -1 doesn't build the energy part of the Lagrangian, it just does 1's down the diagonal.
This is good because the algorith for optimizing the Hessian is flawed and does not take into accound the fact that the steps can be pretty big and the steps in the divided difference won't be very accurate.
It all goes downhill from there.
The vector of -1's can fix this.
A value of 1 produces the same result as using -1.

## Perform vibration analysis (needs further testing)
1. Copy geom.min into new directory and add submit-in-a-row.sh
2. Colinp SCF, MCSCF, MRCI
   - Limit number of roots
   - Use 1 root if equilibrium geometry, for example
3. If equilibrium geometry, job control SCF and MCSCF and runc
4. Copy mocoef
5. Input geometry optimize or SP search (no SCF)
6. Change cisrtin
7. Change tolerances of cigrdin
8. Input vibration
9. Run submit-in-a-row.sh
10. Wait for calculations to finish
11. Run $COLUMBUS/forceconst.pl
12. Examine MOLDEN/molden.freq

## Use vibrations to find the minimum
1. Copy to new directory
2. Run next.py
3. Remove mocoef
4. Follow website colinp instructions: https://www.univie.ac.at/columbus/docs_COL70/freq.html
5. Copy copy.sh and submit-in-a-row.sh into DISPLACEMENT
6. Run copy.sh
7. Run submit-in-a-row.sh
8. Wait for calculations to finish
9. Run $COLUMBUS/forceconst.pl
10. Examine MOLDEN/molden.freq

# IterativeStretcher
Detailed information is not provided because this code is only intended for personal use.
This code replaces StretchExtractor.
This code is no longer receiving updates for the time being because the author is shifting their focus to a different molecule due to feasibility issues caused by the large number of required states.
The default key inputs are for an active space of 1 DOCC (CORE for MRCI) + 10 CAS (orbitals).

## Basic description
This respository is used to run calculations of methyl radical (CH3) geometries where a C-H bond is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.

## Workflow to run SCF on each point before MCSCF
1. Upload GitHub repository using git clone
2. Rename the directory
3. Edit and run initialize.py
4. Run colinp with SCF and  MCSCF
5. Edit and run simul.py
   - Change ID
   - Distort geometry
   - Change limits and spacing
6. Extract energies
7. Plot energies

## Standard workflow
1. Upload GitHub repository using git clone
2. Rename the directory
3. Run initialize.py to prepare one initial geometry (equilibrium is at 2.039 Bohr)
   - Delete .git directory
4. Run colinp with SCF and  MCSCF to define the settings for that geometry
5. Run columbus (can do by submitting job to SLURM)
6. Remove SCF from job file
7. Run copyfunction
   - Copy directory
   - Remove and replace geom file
   - Remove and replace SLURM file
   - Move old directory's orbitals into new directory, and rename
   - Run columbus by submitting to SLURM
   - Repeat for each geometry
     - Or do slurmcop left and right
     - Should edit stretching.py and script.sh, then
     - Copy to lstretching.py and lscript.sh
8. Extract energies
9. Perform backup
10. Plot energies

## Fill in gaps
1. Change r to rf in stretching.py
2. Copy stretching.py to lstretching.py
3. Change rf to lf in lstretching.py
4. Change {name}s in fill.py from L/R to L.../R...
5. Run fill.py

## Change settings
1. Colinp at one of the geometries
2. If necessary, change SD in runcol.py to the geometry in which the previous step was performed
3. Adjust {name}s in runcol.py
4. Run runcol.py

# PlaneDistorter
Detailed information is not provided because this code is only intended for personal use.
This code is similar to IterativeStretcher, but involves a different set of geometries.
This code will soon be modified to an upgraded supercomputer system.
This code is no longer receiving updates for the time being because the author is shifting their focus to a different molecule.
The default key inputs are for an active space of 1 DOCC (CORE for MRCI) + 10 CAS (orbitals).

## Basic description
This respository is used to run calculations of methyl radical (CH3) geometries where the carbon atom is moved perpendicular from the hydrogen-containing plane.
It runs an initial point with SCF and MCSCF, and then runs adjacent points using the orbitals of the previous point as a starting point.

## Standard workflow
1. Upload GitHub repository using git clone
2. Rename the directory
3. Run initialize.py to prepare one initial geometry
   - Delete .git directory
4. Run colinp with SCF and  MCSCF to define the settings for that geometry
5. Run columbus (can do by submitting job to SLURM)
6. Remove SCF from job file
7. Run copyfunction
   - Copy directory
   - Remove and replace geom file
   - Remove and replace SLURM file
   - Move old directory's orbitals into new directory, and rename
   - Run columbus by submitting to SLURM
   - Repeat for each geometry
     - Or do slurmcop left and right
     - Should edit distort.py and script.sh, then
     - Copy to ldistort.py and lscript.sh
8. Extract energies
9. Perform backup
10. Plot energies

## Fill in gaps
1. Change r to rf in distort.py
2. Copy distort.py to ldistort.py
3. Change rf to lf in ldistort.py
4. Change {name}s in fill.py from L/R to L.../R...
5. Run fill.py

## Change settings
1. Colinp at one of the geometries
2. If necessary, change SD in runcol.py to the geometry in which the previous step was performed
3. Adjust {name}s in runcol.py
4. Run runcol.py

# ThiiraneStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to PhosphineStretcher, but is used to study thiirane, also known as ethylene sulfide, instead of phosphine (PH3).

## Basic description
This respository is used to run calculations of thiirane geometries where the S-CC distance is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
The default key inputs are for an active space of 12 DOCC + 6 CAS (orbitals).

## Adjusting to a different supercomputer
1. Modify how Python is loaded via module in scripts
2. Add the aug-cc-pvtz basis set to S.bas
3. Change allocation in scripts
4. Change time limits in scripts

### NERSC
Edit simul.py by replacing the script with:  

```bash
#!/bin/bash  
#SBATCH --job-name={name}  
#SBATCH -q regular  
#SBATCH -c 1  
#SBATCH -t 5:0:0  
#SBATCH -C cpu  
set -e  
module list  
module load python  
module list  
$COLUMBUS/runc > runls  
rm -r WORK  
sacct --name={name} --format="JobID,JobName,Elapsed,State"  
date
```

## Workflow to run SCF on each point before MCSCF
1. Upload GitHub repository using git clone
2. Rename the directory or copy to new directory
3. Edit and run initialize.py
4. Run colinp with SCF and MCSCF
5. Edit and run simul.py
   - Change ID
   - Change limits and spacing
6. Extract energies
7. Plot energies

## Standard workflow after using simul.py
1. Make copy of the directory
2. Delete all directories other than the one closest to equilibrium
3. Remove SCF from that point's job control
4. Edit, copy, and run scripts

## Standard workflow (direct)
1. Upload GitHub repository using git clone
2. Rename the directory or copy to new directory
3. Run initialize.py to prepare one initial geometry (2.68 Bohr for PH and 1.8(4) Bohr for PHHH)
   - Delete .git directory
4. Run colinp with SCF and  MCSCF to define the settings for that geometry
5. Run columbus (can do by submitting job to SLURM)
6. Remove SCF from job file
7. Run copyfunction
   - Copy directory
   - Remove and replace geom file
   - Remove and replace SLURM file
   - Move old directory's orbitals into new directory, and rename
   - Run columbus by submitting to SLURM
   - Repeat for each geometry
     - Or do slurmcop left and right
     - Should edit stretching.py and script.sh, then
     - Copy to lstretching.py and lscript.sh
8. Extract energies
9. Perform backup
10. Plot energies

## Fill in gaps
1. Change r to rf in stretching.py
2. Copy stretching.py to lstretching.py
3. Change rf to lf in lstretching.py
4. Change {name}s in fill.py from L/R to L.../R...
5. Run fill.py

## Change settings
1. Make a copy of the directory. This is important, as the MOCOEF directory of each geometry will become ruined when runcol.py is run.
2. Colinp at one of the geometries (default is 3.40)
3. If necessary, change SD in runcol.py to the geometry in which step 1 was performed
4. Adjust {name}s in runcol.py
5. Run runcol.py

## Perform geometry optimization or saddle point search
1. Make a copy of the directory of the geometry you think is closest to the critical point of interest and navigate to that copy
2. Put the previously-calculated molecular orbital coefficients into place
3. Run colinp
4. Copy over and run pscript.sh

## Perform conical intersection search
1. Make a copy of the directory of the geometry you think is closest to the CI and navigate to that copy
2. Put the previously-calculated molecular orbital coefficients into place
3. Run colinp
   - 4 iterations
   - The keystroke order for the specific settings should be n 2 1 n y
4. Edit control.run to make ciudg parallel
5. Edit polyhesin such that scale 0.3, kscale 2, iheseq -1
6. Copy over and run pscript.sh
7. Change scale from 0.3 to 1 and resubmit pscript.sh
8. Resubmit as necessary, and change kscale to 0 when close to convergence (e-3).
   - If energy is increasing, decrease scale
   - If energy is decreasing and norm is decreasing too slowly, increase scale
### Polyhesin notes
#### kscale
- Set to 2 to get the energies degenerate, but this will not change the energy that much
- Set to 0 once you have found the degeneracy
#### scale
- Polishes up the energy
- Skip the default value of 0.1 and start out with a value of 0.3 instead
- Once you get to the degeneracy, change this to 1, you can even change it to 2 if you want
#### iheseq1
A value of -1 doesn't build the energy part of the Lagrangian, it just does 1's down the diagonal.
This is good because the algorith for optimizing the Hessian is flawed and does not take into accound the fact that the steps can be pretty big and the steps in the divided difference won't be very accurate.
It all goes downhill from there.
The vector of -1's can fix this.
A value of 1 produces the same result as using -1.

## Perform vibration analysis (needs further testing)
1. Copy geom.min into new directory and add submit-in-a-row.sh
2. Colinp SCF, MCSCF, MRCI
   - Limit number of roots
   - Use 1 root if equilibrium geometry, for example
3. If equilibrium geometry, job control SCF and MCSCF and runc
4. Copy mocoef
5. Input geometry optimize or SP search (no SCF)
6. Change tolerances of cigrdin
7. Input vibration
8. Run submit-in-a-row.sh
9. Wait for calculations to finish
10. Run $COLUMBUS/forceconst.pl
11. Examine MOLDEN/molden.freq

## Use vibrations to find the minimum
1. Copy to new directory
2. Run next.py
3. Remove mocoef
4. Follow website colinp instructions: https://www.univie.ac.at/columbus/docs_COL70/freq.html
5. Copy copy.sh and submit-in-a-row.sh into DISPLACEMENT
6. Run copy.sh
7. Run submit-in-a-row.sh
8. Wait for calculations to finish
9. Run $COLUMBUS/forceconst.pl
10. Examine MOLDEN/molden.freq

# PhosphineStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to MethanethiolStretcher, but is used to study phosphine (PH3) instead of methanethiol (CH3SH).
This code is not receiving updates for the time being due to difficulties in calculation caused by interference between Rydberg and d orbitals mixing with antibonding orbitals.

## Basic description
This respository is used to run calculations of phosphine geometries where either the P-H bond or the PH-HH distance is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
The default key inputs are for an active space of 5 DOCC + 9 CAS (orbitals).
The default key inputs for MRCI are for an active space of 5 CORE + 9 ACT (orbitals).
The optimal basis set was being explored and was thought to possibly be a variation of cc-pVTZ for P and cc-pVDZ for H.

## Adjusting to a different supercomputer
1. Modify how Python is loaded via module in scripts
2. Add the aug-cc-pvtz basis set to S.bas
3. Change allocation in scripts
4. Change time limits in scripts

### NERSC
Edit simul.py by replacing the script with:  

```bash
#!/bin/bash  
#SBATCH --job-name={name}  
#SBATCH -q regular  
#SBATCH -c 1  
#SBATCH -t 5:0:0  
#SBATCH -C cpu  
set -e  
module list  
module load python  
module list  
$COLUMBUS/runc > runls  
rm -r WORK  
sacct --name={name} --format="JobID,JobName,Elapsed,State"  
date
```

## Workflow to run SCF on each point before MCSCF
1. Upload GitHub repository using git clone
2. Rename the directory or copy to new directory
3. Edit and run initialize.py
4. Run colinp with SCF and MCSCF
5. Edit and run simul.py
   - Change ID
   - Change limits and spacing
6. Extract energies
7. Plot energies

## Standard workflow after using simul.py
1. Make copy of the directory
2. Delete all directories other than the one closest to equilibrium
3. Remove SCF from that point's job control
4. Edit, copy, and run scripts

## Standard workflow (direct)
1. Upload GitHub repository using git clone
2. Rename the directory or copy to new directory
3. Run initialize.py to prepare one initial geometry (2.68 Bohr for PH and 1.8(4) Bohr for PHHH)
   - Delete .git directory
4. Run colinp with SCF and  MCSCF to define the settings for that geometry
5. Run columbus (can do by submitting job to SLURM)
6. Remove SCF from job file
7. Run copyfunction
   - Copy directory
   - Remove and replace geom file
   - Remove and replace SLURM file
   - Move old directory's orbitals into new directory, and rename
   - Run columbus by submitting to SLURM
   - Repeat for each geometry
     - Or do slurmcop left and right
     - Should edit stretching.py and script.sh, then
     - Copy to lstretching.py and lscript.sh
8. Extract energies
9. Perform backup
10. Plot energies

## Fill in gaps
1. Change r to rf in stretching.py
2. Copy stretching.py to lstretching.py
3. Change rf to lf in lstretching.py
4. Change {name}s in fill.py from L/R to L.../R...
5. Run fill.py

## Change settings
1. Make a copy of the directory. This is important, as the MOCOEF directory of each geometry will become ruined when runcol.py is run.
2. Colinp at one of the geometries (default is 3.40)
3. If necessary, change SD in runcol.py to the geometry in which step 1 was performed
4. Adjust {name}s in runcol.py
5. Run runcol.py

## Perform geometry optimization or saddle point search
1. Make a copy of the directory of the geometry you think is closest to the critical point of interest and navigate to that copy
2. Put the previously-calculated molecular orbital coefficients into place
3. Run colinp
4. Copy over and run pscript.sh

## Perform conical intersection search
1. Make a copy of the directory of the geometry you think is closest to the CI and navigate to that copy
2. Put the previously-calculated molecular orbital coefficients into place
3. Run colinp
   - 4 iterations
   - The keystroke order for the specific settings should be n 2 1 n y
4. Edit control.run to make ciudg parallel
5. Edit polyhesin such that scale 0.3, kscale 2, iheseq -1
6. Copy over and run pscript.sh
7. Change scale from 0.3 to 1 and resubmit pscript.sh
8. Resubmit as necessary, and change kscale to 0 when close to convergence (e-3).
   - If energy is increasing, decrease scale
   - If energy is decreasing and norm is decreasing too slowly, increase scale
### Polyhesin notes
#### kscale
- Set to 2 to get the energies degenerate, but this will not change the energy that much
- Set to 0 once you have found the degeneracy
#### scale
- Polishes up the energy
- Skip the default value of 0.1 and start out with a value of 0.3 instead
- Once you get to the degeneracy, change this to 1, you can even change it to 2 if you want
#### iheseq1
A value of -1 doesn't build the energy part of the Lagrangian, it just does 1's down the diagonal.
This is good because the algorith for optimizing the Hessian is flawed and does not take into accound the fact that the steps can be pretty big and the steps in the divided difference won't be very accurate.
It all goes downhill from there.
The vector of -1's can fix this.
A value of 1 produces the same result as using -1.

## Perform vibration analysis (needs further testing)
1. Copy geom.min into new directory and add submit-in-a-row.sh
2. Colinp SCF, MCSCF, MRCI
   - Limit number of roots
   - Use 1 root if equilibrium geometry, for example
3. If equilibrium geometry, job control SCF and MCSCF and runc
4. Copy mocoef
5. Input geometry optimize or SP search (no SCF)
6. Change tolerances of cigrdin
7. Input vibration
8. Run submit-in-a-row.sh
9. Wait for calculations to finish
10. Run $COLUMBUS/forceconst.pl
11. Examine MOLDEN/molden.freq

## Use vibrations to find the minimum
1. Copy to new directory
2. Run next.py
3. Remove mocoef
4. Follow website colinp instructions: https://www.univie.ac.at/columbus/docs_COL70/freq.html
5. Copy copy.sh and submit-in-a-row.sh into DISPLACEMENT
6. Run copy.sh
7. Run submit-in-a-row.sh
8. Wait for calculations to finish
9. Run $COLUMBUS/forceconst.pl
10. Examine MOLDEN/molden.freq

# MethylamineStretcher
Detailed information is not provided because this code is only intended for personal use.
This code is similar to MethanethiolStretcher, but is used to study methylamine (CH3NH2) instead of methanethiol (CH3SH).
This code is used only to run tests, and not to generate new data for publication.

## Basic description
This respository is used to run calculations of methylamine geometries where the C-N bond is altered from equilibrium.
It can run an initial point with SCF and MCSCF, and then run adjacent points using the orbitals of the previous point as a starting point.
It can also run SCF at each geometry before MCSCF.
Note that files ending in 2 generate geometries in the same fashion as MethanethiolStretcher.

## Adjusting to a different supercomputer
1. Modify how Python is loaded via module in scripts
2. Add the aug-cc-pvtz basis set to S.bas
3. Change allocation in scripts
4. Change time limits in scripts

### NERSC
Edit simul.py by replacing the script with:  

```bash
#!/bin/bash  
#SBATCH --job-name={name}  
#SBATCH -q regular  
#SBATCH -c 1  
#SBATCH -t 5:0:0  
#SBATCH -C cpu  
set -e  
module list  
module load python  
module list  
$COLUMBUS/runc > runls  
rm -r WORK  
sacct --name={name} --format="JobID,JobName,Elapsed,State"  
date
```

## Workflow to run SCF on each point before MCSCF
1. Upload GitHub repository using git clone
2. Rename the directory
3. Edit and run initialize.py
4. Run colinp with SCF and  MCSCF
5. Edit and run simul.py
   - Change ID
   - Change limits and spacing
6. Extract energies
7. Plot energies

## Standard workflow
1. Upload GitHub repository using git clone
2. Rename the directory
3. Run initialize.py to prepare one initial geometry
   - Delete .git directory
4. Run colinp with SCF and  MCSCF to define the settings for that geometry
5. Run columbus (can do by submitting job to SLURM)
6. Remove SCF from job file
7. Run copyfunction
   - Copy directory
   - Remove and replace geom file
   - Remove and replace SLURM file
   - Move old directory's orbitals into new directory, and rename
   - Run columbus by submitting to SLURM
   - Repeat for each geometry
     - Or do slurmcop left and right
     - Should edit stretching.py and script.sh, then
     - Copy to lstretching.py and lscript.sh
8. Extract energies
9. Perform backup
10. Plot energies

## Fill in gaps
1. Change r to rf in stretching.py
2. Copy stretching.py to lstretching.py
3. Change rf to lf in lstretching.py
4. Change {name}s in fill.py from L/R to L.../R...
5. Run fill.py

## Change settings
1. Colinp at one of the geometries (usually 3.40)
2. Change cisrtin 60 K --> 200 K at that geometry
3. If necessary, change SD in runcol.py to the geometry in which step 1 was performed
4. Adjust {name}s in runcol.py
5. Run runcol.py

# ContractedMethyl
Detailed information is not provided because this code is only intended for personal use.
This code is no longer receiving updates for the time being because the author is shifting their focus to a different molecule.

## Basic description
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

## Basic description
This respository is used to run calculations on Molpro of methanethiol geometries where either the C-S or the S-H bond is altered from equilibrium.
It runs points simultaneously with SCF, MCSCF, and internally contracted MRCI.

## Adjusting to a different supercomputer (tentative)
1. Modify how Python is loaded via module in scripts
2. Change allocation in scripts
3. Change time limits in scripts

## Workflow
1. Make a directory
2. Upload the python files to the directory
3. Edit stretching.py with the desired settings such as ID and geometry distortion
   - If not doing MRCI, change partition to shared, change core allocation (including removing -t 24), and remove CI instructions
4. Run stretching.py to submit jobs to SLURM
5. Extract energies by running ee.py
   - Change CI variable from True if not doing MRCI
6. View surfaces using Jupyter notebook
