# Copy of Flux MC Production

# Flux MC Production

This page has instructions for running g4numi on the grid. It also has
some notes recent version changes. For legacy (not-maintained) details,
see:
https://cdcvs.fnal.gov/redmine/projects/minerva-sw/wiki/G4NuMI_instructions

If you’re looking to extract fluxes from g4numi ntuples go here:
https://cdcvs.fnal.gov/redmine/projects/minerva-sw/wiki/Flux_extraction_from_g4numi_dk2nu_ntuples

## Checkout and Compilation

To get and compile g4numi:

\- Set CVS repository:

export
CVSROOT=:ext:p-numi-beam-sim@cdcvs.fnal.gov/cvs/projects/numi-beam-sim

\- Get g4numi (see notes below on versions):

cvs co -r v6r3 g4numi

\- Some setups

    source setup_beamsim.sh

\- Compile (currently, there is a linking error, you will need to
compile twice):

make

make

You can find more details here (not maintained):

https://cdcvs.fnal.gov/redmine/projects/minerva-sw/wiki/G4NuMI_instructions

## Produce g4numi Ntuples

### Setup

    source setup_beamsim.sh
    source setup_grid.sh

### Submission

The python script

ProcessG4NuMI.py

accepts job options and some parameter configuration and submit g4numi
jobs to the grid.

Control the POT and number of jobs to adjust the size of the job(s).
E.g. for a test job,

python ProcessG4NuMI.py —pot 1000 —n_jobs 1

Use command line arguments to change focusing parameters, e.g.

python ProcessG4NuMI.py —beam_position_X 0.4 —target_position_Z –143.6
—do_horn1_old_geometry

And do

python ProcessG4NuMI.py —help

for a full list of options.

## CVS Tag’s/Version Notes:

- Note: All of the following tags are cumulative and include the changes
  from the previous tag.

<!-- -->

- CVS tag v6r0:  
  As of 2018.01, the latest official MINERvA flux production was made
  with this version.

<!-- -->

- CVS tag v6r1:  
  After v6r0 came v6r1 which included some changes to src/. This tag is
  considered stable.
      g4numi/include/NumiDataInput.hh        changed from revision 1.23.2.15 to 1.23.2.16
      g4numi/include/NumiPrimaryMessenger.hh changed from revision 1.1.4.1   to 1.1.4.2
      g4numi/include/dk2nu.h                 changed from revision 1.1.2.2   to 1.1.2.4
      g4numi/src/NumiAnalysis.cc             changed from revision 1.26.4.21 to 1.26.4.24
      g4numi/src/NumiDataInput.cc            changed from revision 1.32.2.19 to 1.32.2.21
      g4numi/src/NumiPrimaryMessenger.cc     changed from revision 1.2.4.2   to 1.2.4.3

<!-- -->

- CVS tag messerly_ME_uncerts:  
  No substantial changes to src/ compared with v6r1. This tag only
  includes (1) 64-bit g4numi compilation, (2) updated default medium
  energy focusing parameters, (3) some improvements to grid submission,
  and (4) new tweak-able knobs (horn angle, decay pipe magnetic field).
  This tag was used to produce the ME focusing uncertainties that are
  currently being used (2018.01.11).

<!-- -->

- CVS tag v6r2 AKA lebrun_horn1_improvements_nov17  
  On top of v6r1, Paul Lebrun fixed some volume overlaps and improved
  horn 1 geometry. See numix docdb 182 (Nov 2017).
      g4numi/src/NumiAnalysis.cc                 changed from revision 1.26.4.24 to 1.26.4.26
      g4numi/src/NumiDataInput.cc                changed from revision 1.32.2.21 to 1.32.2.24
      g4numi/src/NumiDecayPipe.cc                changed from revision 1.8.4.4   to 1.8.4.5
      g4numi/src/NumiDetectorConstruction.cc     changed from revision 1.13.4.8  to 1.13.4.11
      g4numi/src/NumiDetectorMessenger.cc        changed from revision 1.6.4.11  to 1.6.4.14
      g4numi/src/NumiHorn1.cc                    changed from revision 1.10.4.9  to 1.10.4.11
      g4numi/src/NumiHorn2.cc                    changed from revision 1.13.4.6  to 1.13.4.7
      g4numi/src/NumiMagneticField.cc            changed from revision 1.11.4.8  to 1.11.4.9
      g4numi/src/NumiNOvATarget.cc               changed from revision 1.1.2.3   to 1.1.2.4
      g4numi/src/NumiPrimaryGeneratorAction.cc   changed from revision 1.20.4.6  to 1.20.4.7
      g4numi/src/NumiPrimaryMessenger.cc         changed from revision 1.2.4.3   to 1.2.4.4
      g4numi/src/NumiRunAction.cc                changed from revision 1.11.4.4  to 1.11.4.5
      g4numi/src/NumiSteppingAction.cc           changed from revision 1.16.4.11 to 1.16.4.12
      g4numi/src/NumiDecayPipeMagneticField.cc is new; lebrun_horn1_improvements_nov17 revision 1.1.2.1

<!-- -->

- CVS tag new_grid_submit_jan18:  
  New method of submitting g4numi jobs to the grid. Changes in the grid
  mean that grid jobs can no longer reference blue arc in any way. New
  script, ProcessG4NuMI.py does this. No changes to src/.

<!-- -->

- CVS tag v6r3  
  More grid changes.

## Official Production Notes

The official flux g4numi ntuples were produced with v6r0 & beam spot
size = 1.4mm. The ntuples are currently stored in:

/pnfs/minerva/mc_generation_flux/mc-flux/mc/g4numiv6/

Minerva production scripts reads flux files from

/minerva/data/flux/g4numi/v6/me000z200i/minervame/

so files in `/minerva/data/flux` are sym linked to
`/pnfs/minerva/mc_generation_flux`. The ntuples are also stored (with
logfiles) in

/pnfs/minerva/persistent/users/minervapro/flux/g4numiv6/minervame/

After the files are created, the files have to be renamed for two
reasons:

\- The Minerva production scripts require a 4 digit run number to
recognize a flux files as an input.

\- GENIE recognizes a dk2nu file checking if “dk2nu” string is in file
name.

In the future, we will make these changes inside g4numi.
