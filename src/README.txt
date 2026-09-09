====================================================================
            SFOIL 1.0 COMPILATION GUIDE VIA MSYS2
====================================================================

This document guides the compilation process of SFOIL 1.0 in a 
Windows environment using the MSYS2 subsystem (UCRT64 terminal). 
SFOIL is an optimized fork of XFOIL 6.996 tailored for large-scale 
wind turbine airfoils operating under deep stall regimes.

--------------------------------------------------------------------
1. ENVIRONMENT SETUP AND INSTALLATION (MSYS2)
--------------------------------------------------------------------

1.1. Download and install MSYS2 from the official website (msys2.org).
1.2. After installation, launch the "MSYS2 UCRT64" terminal.
1.3. Update the package database by running the following command:
     pacman -Syu

1.4. Install the essential compilation toolchain (GCC, GFortran, 
     and Make) by running:
     pacman -S mingw-w64-ucrt-x86_64-gcc-fortran mingw-w64-ucrt-x86_64-make

--------------------------------------------------------------------
2. GRAPHICAL DEPENDENCIES (X11 LIBRARY)
--------------------------------------------------------------------

The native graphics engine of XFOIL/SFOIL uses the X11 library to 
render the OPER menu plots and airfoil geometries.

2.1. Install the X11 libraries and headers by running:
     pacman -S mingw-w64-ucrt-x86_64-xorgproto mingw-w64-ucrt-x86_64-libX11

Execution Note: To view live plots on Windows, an X11 server must 
be running in the background (such as VcXsrv or Xming). If you plan 
to run SFOIL strictly via automated batch scripts (direct polar 
generation), launching the graphical server can be bypassed.

--------------------------------------------------------------------
3. REPOSITORY DIRECTORY STRUCTURE
--------------------------------------------------------------------

Ensure your SFOIL project directory tree follows the classic layout 
expected by the build system:

SFOIL/
├── src/            <- All source files (.f) and include headers (.inc)
├── orw/            <- Complementary subroutines (if applicable)
└── bin/            <- Output directory where the executable is generated

--------------------------------------------------------------------
4. COMPILER CONFIGURATION (MAKEFILE)
--------------------------------------------------------------------

To guarantee the structural stability of shared COMMON memory blocks 
and ensure compatibility of legacy Fortran 77 code with modern 
compilers, the GFortran flags in your Makefile must be configured 
exactly as follows:

FC = gfortran
FFLAGS = -c -O1 -fno-automatic -fallow-argument-mismatch -std=legacy -fdefault-real-8

Critical Compiler Flags Explanation:
* -O1 : Maintains a safe level of numerical optimization, preventing 
  the Newton convergence iterative loops from being corrupted.
* -fno-automatic : Forces static storage of local variables inside 
  subroutines (absolutely vital for the viscous solver data state).
* -fallow-argument-mismatch : Ignores strict type-checking mismatches 
  across legacy subroutine calls.
* -std=legacy : Instructs the compiler to accept classic Fortran 77 
  standards and syntax.
* -fdefault-real-8 : Promotes all "REAL" variables to 64-bit double 
  precision, preventing precision loss and rounding errors.

--------------------------------------------------------------------
5. COMPILATION PROCESS
--------------------------------------------------------------------

5.1. In the MSYS2 UCRT64 terminal, navigate to the folder where 
     your master Makefile is located using the 'cd' command:
     cd /c/path/to/your/project/SFOIL

5.2. Clean up any previous object files and old binaries by running:
     mingw32-make clean

5.3. Trigger the compilation process by running:
     mingw32-make

The compiler will process all files in the 'src' directory, embedding 
the Kirchhoff-Spence analytical modifications implemented within 
the VISCAL subroutine in 'xfoil.f'. It is normal for the terminal 
to output Warnings regarding secondary COMMON block size differences. 
The build is successful once the 'sfoil.exe' binary is generated.

--------------------------------------------------------------------
6. COMMUNITY CONTRIBUTION AND OPEN-SOURCE CODE INTEGRITY
--------------------------------------------------------------------

This fork was developed to fix historical prediction flaws in thick 
wind turbine airfoils. If you wish to extend SFOIL 1.0, please make 
sure to preserve the comment blocks marked as "C------- [SFOIL MOD]" 
inside the VISCAL subroutine ('xfoil.f'). They protect the core 
analytical corrections of lift (CL), pitch moment (CM), and drag (CD) 
tied to the trailing-edge attached flow fraction.
====================================================================
