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
3. If necessary, change cisrtin 60 K --> 200 K at that geometry
4. If necessary, change SD in runcol.py to the geometry in which step 1 was performed
5. Adjust {name}s in runcol.py
6. Run runcol.py