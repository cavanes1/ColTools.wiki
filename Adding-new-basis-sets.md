This page describes how to add an atomic orbital basis set to COLUMBUS. These instructions were originally provided to me by [Yuchen Wang](https://github.com/ywang312). The basis set can be obtained from a lot of sources. We recommend using the [Basis Set Exchange](https://www.basissetexchange.org/).
 
There are two ways to edit COLUMBUS.
1. The basis set library is in $COLUMBUS/source/iargos/basis/. Open the .bas file and put in what you get from the website using the correct format.
2. The other way is to edit the daltaoin file in your input directory. As long as you make sure your daltaoin is the same for every directory, it will use the daltaoin to initiate the integrals. You can get the basis set in dalton format from the website and copy it into the daltaoin. The geometry doesn't matter, geom file will overwrite daltaoin.

When you finish, compute a single point and compare with Molpro.