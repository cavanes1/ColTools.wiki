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
This is good because the algorithm for optimizing the Hessian is flawed and does not take into account the fact that the steps can be pretty big and the steps in the divided difference won't be very accurate.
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
4. Follow docs freq.html colinp instructions
5. Copy copy.sh and submit-in-a-row.sh into DISPLACEMENT
6. Run copy.sh
7. Run submit-in-a-row.sh
8. Wait for calculations to finish
9. Run $COLUMBUS/forceconst.pl
10. Examine MOLDEN/molden.freq