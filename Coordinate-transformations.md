COLUMBUS has a built-in tool for transforming between Cartesian and internal coordinates.

## Creating an internal coordinate scheme
This is carried out by intc.x

The only required input file is intcin

Generated output files:
* bummer
* icoordtyp
* intcfl

## Cartesian to internal coordinates
Required files
* cart2intin
* cartgrd (dummy)
* geom
* intcfl

Generated output files:
* bmatrix
* bummer
* cart2intls
* intgeom

## Internal to Cartesian coordinates
Required files
* cart2intin
* cartgrd (dummy)
* geom
* intcfl
* intgeomch

Generated output files:
* bmatrix
* bummer
* cart2intls
* geom.new