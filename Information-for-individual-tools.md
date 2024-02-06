## gradcomp.py
This tool was designed for comparing two symmetry-equivalent geometries. The following notes reflect patterns in the output.

• "Zero contribution"
- Cause: A coordinate's geometry equals zero
- Effect: Symmetry-equivalent geometry does not have the same magnitude for some coordinates § Gradient: Problem affects coordinates equaling zero § Coupling: The coordinates equaling zero are either affected, or are the only ones not affected

• "Degeneracy contribution"
- Cause: States have the same energy
- Effect: Symmetry-equivalent geometry does not have the same magnitude of values that involve either state § Affects all coordinates Affects gradients and couplings