# Copy of Minerva instructions

# G4NuMI instructions

**Mar ’18 — For the most concise instructions on checking out, building,
and running g4numi, go here:**  
https://cdcvs.fnal.gov/redmine/projects/minerva-sw/wiki/Flux_MC_Production

A \[\[copy of Flux MC Production\]\] as of 2021-03-12

This document includes further details, legacy instructions, info on
local geant4 builds, and descriptions of macros for analyzing results.\*

## Checking Out g4numi

1\. Start with a clean environment in which you have not sourced any of
the MINERvA offline software setup scripts. g4numi is independent of the
offline software and may depend on a different version of geant4.

2\. Make a fresh working area under /minerva/app/users/<you>/

3\. Checkout the g4numi package:

% cvs -d :ext:p-numi-beam-sim@cdcvs.fnal.gov/cvs/projects/numi-beam-sim
co -r minerva g4numi

OR

    export CVSROOT=:ext:p-numi-beam-sim@cdcvs.fnal.gov/cvs/projects/numi-beam-sim
    cvs co -r minerva g4numi

If you get permission denied errors you will need to contact Robert
Hatcher and ask for read/write access. In the meantime you can still
checkout g4numi but will not be able to commit any changes to the
repository:

% cvs -d :pserver:anonymous@cdcvs.fnal.gov/cvs/projects/numi-beam-sim co
-r minerva g4numi

This checks out the minerva branch of g4numi from the official
repository. One can also checkout the minos and nova branches in a
similar way. It is important to note however that the various
experiments’ branches have diverged greatly in the last few years, and a
significant number of recent improvements have all been made
specifically to the minerva branch.

Note on tags and versions: The latest official minerva flux production
was made with the CVS tag “v6r0”, which lies on the minerva branch. The
current stable version is v6r3. See
https://cdcvs.fnal.gov/redmine/projects/minerva-sw/wiki/Flux_MC_Production
for more info on versions.

## Building g4numi

By default, it is not necessary to checkout and build geant4 from
source. By default, `v4_9_2_p03_mod` geant4 is sourced from the minerva
cvmfs area:
/cvmfs/minerva.opensciencegrid.org/minerva/beamsim/x86_64/geant4/.

To nonetheless manually build geant4 from source, follow (possibly
outdated) instructions below. Otherwise **most users can skip to step
8**.

### Building GEANT4 From Source

4\. Go to the g4numi area under /minerva/app/users/<you>/

Make a directory to put Geant4 in:  
% mkdir geant4

Copy the geant4 source files from the FNAL afs area into your personal
geant4 directory:  
% cp -r
/afs/fnal.gov/ups/geant4source/v4_9_2_p03/NULL-g77/geant4.9.2.p03 .

Copy some libraries to the “data” area of your geant4 installation. The
“correct” way to do this is probably  
to configure your g4 installation to get the correct paths to these
libraries. The easy way is to just copy  
them to the place that g4 thinks they should be.

% cd geant4.9.2.p03  
% mkdir data  
% cp -r /afs/fnal.gov/ups/g4photon/v2_0/NULL/PhotonEvaporation
PhotonEvaporation2.0  
% cp -r /afs/fnal.gov/ups/g4radiative/v3_2/NULL/RadioactiveDecay3.2 .  
% cp -r /afs/fnal.gov/ups/g4neutron/v3_13/NULL/G4NDL3.13 .  
% cp -r /afs/fnal.gov/ups/g4abla/v3_0/NULL/G4ABLA3.0 .  
% cp -r /afs/fnal.gov/ups/g4emlow/v6_2/NULL/G4EMLOW6.2 .

You are now ready to build geant4.

5\. Edit the configuration to compile with a 32-bit architecture. In
geatn4.9.2.p03/config/sys, modify the file Linux-g++.gmk:

Add “CXXFLAGS += -m32” to the first block of code, so that it looks like
this:

ifeq (\$(G4SYSTEM),Linux-g++)  
CXX := g++  
CXXFLAGS := -W -Wall -ansi -pedantic -Wno-non-virtual-dtor
-Wno-long-long  
CXXFLAGS += -Wwrite-strings -Wpointer-arith -Woverloaded-virtual -pipe  
CXXFLAGS += -m32

At the very end of the file, add -m32 to the \$(CXX) lines, so that it
looks like this:

define build-granular-shared-lib  
`` libdir=`(cd $( ``D);/bin/pwd)\`; \\  
cd \$(G4TMPDIR); \\  
\$(CXX) -m32 -Wl,-soname,\$(`F) -shared -o $$libdir/$(`F) \$(INTYLIBS)
\*.o  
endef  
define build-global-shared-lib  
`` libdir=`(cd $( ``D);/bin/pwd)\`; \\  
cd \$(G4TMP)/\$(G4SYSTEM); \\  
\$(CXX) -m32 -Wl,-soname,\$(`F) -shared -o $$libdir/$(`F) \$(INTYLIBS)
\\  
\$(foreach dir,\$(SUBLIBS),\$(dir)/\*.o);  
endef  
endif

6\. Compile geant4.

% cd ..  
% ./Configure -build

You will now be asked a bunch of questions. Almost all of them should be
answered with the default (just hit enter),  
but there are a few that you absolutely need to change, so pay
attention. The following is a complete list of the  
things you need to do that are NOT the default, in the order that you
will encounter them.

When asked if you want to copy the include files to a single directory,
enter: y  
When prompted for the CLHEP_BASE_DIR, enter:
/grid/fermiapp/products/minerva/prd/clhep/v2_0_4_5/Linux-2-6  
When asked if you want to create shared (.so) libraries, enter: y  
When asked if you want to build g3tog4, enter: y

All other questions, just hit enter for the default. After your first
build, it will find a config.sh file with your  
settings saved, so you may just hold down enter until it starts
compiling.

7\. Go for coffee. The initial compile of geant4 takes about an hour on
the minervagpvm machines under normal conditions.

### Building g4numi

8\. Go to your g4numi area and source the beamsim script:

% source setup_beamsim.sh

This script sources
/cvmfs/minerva.opensciencegrid.org/minerva/beamsim/x86_64/geant4/env.sh,
which is the minerva-modified geant4: `v4_9_2_p03_mod`. It is modified
only in that it can extract some extra information, not typically
available in the base version. See the PDF below for details. When we
moved everything to 64-bit, I’m not sure any other version made it to
cvmfs. Trung was the one to perform the move (fall ’17).

9\. Compile with GNUmakefile:

    make
    make

There is a cint linking problem at the end of the compilation so you
need to “make” twice. This should generate an executable `g4numi`.

### Running a Test Job

10\. Run an interactive test job:

g4numi macros/run_le_example.mac

The output file is `g4numi_testing_8000.root`.

11\. To run a test on the grid (out of the box, this will work for v6r2
and onward), first

<pre>

source setup_beamsim.sh  
source setup_grid.sh

</pre>

Check that your `$EXPERIMENT` is set to whichever experiment with which
you have computing/analyzer/access privileges.

python ProcessG4NuMI.py —pot 1000 —n_jobs 1

The output will go to
`/pnfs/{EXPERIMENT}/persistent/users/{USER}/flux/test/`. Defaults to ME
nominal parameters (Mar ’18).

## Modifying the code

ProcessG4NuMI.py together with the macros offer a variety of adjustable
parameters (horn positions and currents, beam sizes and positions, etc.)
which get determined at runtime and do not require a fresh compilation.
For a full list, do:

python ProcessG4NuMI.py —help

Otherwise, changes to g4numi/src require the GNUmakefile again:

make

and if you installed geant4 manually, you have to build again:

./Configure -build

It will not take nearly as long, since most things will require no
change.

## Running Instructions – `ProcessG4NuMI.py`

**Mar 18** – many changes to the grid (~winter ’17-’18) have broken many
previous methods for running g4numi jobs on the grid. `ProcessG4NuMI.py`
is intended to replace all the old g4numi job scripts
(`g4numi_grid_submit.sh`, `make_macro.py`, etc.). Hopefully, if it
doesn’t already do what you want it to do, you’ll find it easy to work
with.

### When `ProcessG4NuMI.py` Runs:

1\. makes a macro (.mac file) from your input job parameters (e.g. —POT
1000) and from the templates in the `macro/` directory,  
2. collects your entire local directory into a tarball, and  
3. sends the tarball to the grid with a `jobsub_submit` command where
the `g4numi_job.sh` script is executed.

### Commands

By way of setup, do

     source setup_grid.sh 

and make sure `$EXPERIMENT` is set to the experiment with which you have
computing privileges. You don’t need to run `setup_beamsim.sh` but it
doesn’t hurt. It will automatically set your `$EXPERIMENT` to “minerva”.

Run a test with:

python ProcessG4NuMI.py —pot 1000 —n_jobs 1

The output will go to
`/pnfs/{EXPERIMENT}/persistent/users/{USER}/flux/test/`.

Use command line arguments to change parameters, e.g.

python ProcessG4NuMI.py —beam_position_X 0.4 —target_position_Z –143.6
—do_horn1_old_geometry —outdir /path/to/your/files/

And do

python ProcessG4NuMI.py —help

for a full list of options.

**NOTE:** `ProcessG4NuMI.py` will by default attempt to make a macro
with ME nominal focusing parameters. I.e. if the template provided
(default = `macros/template_ME.mac`) has an open field for a parameter,
`ProcessG4NuMI.py` will attempt to fill in the field with the nominal ME
value, as defined by the constants at the top of `ProcessG4NuMI.py`.

## Descriptions of Programs, Scripts, and Utilities

### grid jobs

<u>ProcessG4NuMI.py</u>

Currently the only way to submit grid jobs. See instructions above.

<u>g4numi_job.sh</u>

The script that is actually executed on the grid. It untars the tarball,
performs some setup, and then calls `g4numi g4numi.mac`.

### programs

<u>g4numi</u>

The simulation of the NuMI beamline in geant 4. The simluation includes
the whole beamline geometry, starting with the target and ending with
the hadron absorber. The program takes a single argument, the name of a
.mac file which lists the job options. Users can create their own macro
file by hand or, better, use makemacro.py

<u>g4na49</u>

A deceptively named program! No, it doesn’t simulate the NA49
experiment. It is, instead, a thin target simulation used to calculate
particle production cross-sections by analyzing the interaction records
for many events. You can then **compare** those cross-sections to the
data from NA49/61 and other hadron production experiments.

### setup scripts

<u>setup_beamsim.sh</u>

Source this file to setup the environment needed to build g4numi. This
file must be sourced while sitting inside the g4numi area (directory
containing g4numi.cc). It chooses the appropriate versions of root and
g4, and sets LD_LIBRARY_PATH. It is also called on the grid in
`g4numi_job.sh`

<u>setup_grid.sh</u>

Sets up the needed grid permissions and jobsub utilities. Assumes a
minerva user.

<u>custom_g4_environment.sh</u>

Sets up the environment for a customized version of geant4. This is only
needed if you are working with a local build of geant4. Otherwise
setup_beamsim.sh does this work (via UPS setup commands). Should not be
used in conjunction with setup_beamsim.sh

### utilities

<u>macros/\*.mac</u>

Used by ProcessG4NuMI.py to create the .mac file you need to supply when
running g4numi. These template files have various fields such as:

/NuMI/det/BeamConfig \${beamconfig}

which ProcessG4NuMI.py overwrites. Different templates already contain
default parameters for LE/ME or horn/target positions.
`macros/template.mac` for example was used for the LE horn configuration
that NuMI operated from 2005-12. `macros/tempate_ME.mac` is pretty
flexible and could actually be used to run the LE beam via the
beamconfig parameter.

<u>renameG4Numi.py</u>

When g4numi is run it produces outputfiles that do not adhere to the
usual minerva naming convention. Specifically, the numerical fields are
not fixed width. This script renames such files. This is really only
needed when doing a standard production. Users should look at the source
of this script and comments in the header to figure out how to use it
appropriately.

### analysis

<u>CreateYields.C</u>

Reads the ntuple produced by g4na49 and histograms the yield (in xF,pT)
from each inelastic interaction:

TFile\*
/minerva/data/users/kordosky/hp/FTFP_BERT/histos/Yields_FTFP_BERT_pC0120GeV_mc99.root  
KEY: TDirectoryFile pip;1 pip  
KEY: TDirectoryFile pim;1 pim  
KEY: TDirectoryFile kap;1 kap  
KEY: TDirectoryFile kam;1 kam  
KEY: TDirectoryFile klong;1 klong  
KEY: TDirectoryFile kshort;1 kshort  
KEY: TDirectoryFile prt;1 prt  
KEY: TDirectoryFile neu;1 neu  
KEY: TH2D xFpT_pip;1  
KEY: TH2D xFpT_pim;1  
KEY: TH2D xFpT_kap;1  
KEY: TH2D xFpT_kam;1  
KEY: TH2D xFpT_klong;1  
KEY: TH2D xFpT_kshort;1  
KEY: TH2D xFpT_prt;1  
KEY: TH2D xFpT_neu;1  
KEY: TH1D dndxf_neu;1  
KEY: TH1D dndxf_neu_cut;1  
KEY: TH1D dndxf_neu_prod;1  
KEY: TH1D dndxf_neu_prod_cut;1

Note, the directories have a bunch of 1D histograms that tabulate the
yield as a function of pT for narrow xF slices. Those are not really
used anymore.

A summary “QEInfo” file tabulating various interaction categories, is
also created:

Processing 1 trees in the chain  
\#Nentries Entries el_like qe_like frag_like prod_entries  
394582 394582 2527 27500 20292 344263  
average pi+ multiplicity per production event: 2.97258  
average pi- multiplicity per production event: 2.63708

<u>CreateInvXS.C</u>

Reads the output of CreateYields.C and transforms it into an invariant
cross-section.

Note, CreateYields and CreateInvXS are rather “fiddly” and assume quite
a lot about how g4na49 was run, including the thickness and density of
the target, the beam energy, etc. They should be used with a skeptical
and careful eye.

<u>make_mc_reweight_files.py</u>

Reads a set of yields files produced by many g4na49 jobs, concatenates
them, then calculates the invariant cross-section. This program
duplicates the basic calculation done in CreateInvXS (which was easier
than figuring out how to call that program). It’s also a script that
assumes a whole lot about how g4na49 was run, including some hardcoded
output directories, the beam energy, thin target details, number of
incident protons per job, etc. It was crated to handle the thousands of
files we made when running g4na49 at different proton energies for use
in the energy scaling correction.

<u>compare_mc_reweight_files.py</u>

Compares the files produced by make_mcreweight_files.py with the
previous version in the minerva repository. Again, has hardcoded lines
and makes some assumptions about how upstream programs were run.

### Depreciated Job Scripts

<u>g4numi_grid_submit.sh</u>

Submit a collection of jobs onto the grid at fermilab. Users edit this
file to change the beam configuration, POTs, number of jobs, output
directory, etc.

This script calls jobsub with a number of arguments to pass information
into g4numi_job.sh, the actual job script that runs on the farm.

<u>send_grid_tarpos.sh</u>

Submits a large production, with MINERvA playlist dependent target
positions, onto the grid. This script was used to do the low energy
MINERvA “eroica” production in Autumn 2014.

<u>process_na49Grid.pl</u>

This perl script (written by Leo Aliaga and later modified by Mike
Kordosky) submits multiple g4na49 jobs to the grid. Run it without
arguments to see the options.

<u>g4na49_job.sh</u>

This is the actual job that runs g4na49 on the grid. It calls g4na49 and
then calls CreateYields.C to make a histogram of the yields.

<u>make_macro.py</u>

Reads `macros/template.mac` and writes a new `.mac` file to standard
output, substituting some `${flags}` in the file according to defaults
or the command line.

This script takes various command line options. Run ./makemacro.py -h
for more information. Used by g4numi_job.sh
