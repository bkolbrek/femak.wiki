# FEMAK

Femak is an acoustics Finite Elements Method (FEM) program for acoustics problems. It was created at NTH (now NTNU) in the mid-90s by Tonni Franke Johansen and Ulf Kristiansen. Femak has never been commercialized, and when the pre/post-processor it was designed to be used with was discontinued by NTNU, development more or less stopped. After a discussion with Tonni, we decided to release the code as an open source project. 

Femak is written in FORTRAN77, and has been ported to GCC Fortran using Code::Blocks in 2015 by Bjørn Kolbrek. 

In the src folder is the file femak.cbp, which is the Code::Blocks project file. 

## Project Objectives

The first step, to port Femak to GCC Fortran, is completed. GCC still complains on some of the syntax, though.

Other objectives:  
* Document the code. Current included documentation documents usage.  
* Make Femak talk to modern pre/post-processors like GID or gmsh (open-source). This will probably require extra mesh restructuring algorithms due to the way the Femak solver is constructed (solving a banded matrix where the bandwidth is as large as the largest difference in element node index between neighboring elements (or something like that)).  
* Port Femak to a more modern Fortran version (like 95 or 2003) or C++. Do away with the FORTRAN77 way of dynamic memory allocation (a big preallocated array, pointers are used to locate subarrays inside this array).  


