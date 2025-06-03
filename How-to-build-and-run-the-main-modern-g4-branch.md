- [Getting started for each sub-task](#getting-started-for-each-sub-task)
- [Initial setup to build](#initial-setup-to-build)
- [Building the code](#building-the-code)
- [Setting up to run locally](#setting-up-to-run-locally)
- [Setting up to submit to the grid](#setting-up-to-submit-to-the-grid)
- [Submitting jobs to the grid](#submitting-jobs-to-the-grid)
- [Alternative login and work areas](#alternative-login-and-work-areas)
    - [numix node `/nusoft/app/users/numix` area](#numix-node-nusoftappusersnumix-area)
    - [nova node `/exp/nova/app/users` area](#nova-node-expnovaappusers-area)


The `main_modern_g4` branch is based on `main_use_cmake` branch with
changes to (a) fill the momenta as the particle was just before the
interaction and (b) the struck nucleus, for PPFX without the need for a
modified version of Geant4 (`MinervaElementIterator`). This code also
allows `g4numi` to select an alternative physics list (default
`FTFP_BERT`) by supplying a 2nd argument to the command (beyond the
`.mac` file). This `dkmeta` data object will reflect the version of
Geant4 and the base version of the physics list actually used (rather
than being hardcoded). This version also depends on the `dk2nudata` UPS
product for the `Dk2Nu` data structures rather than using an internal
(ancient) copy. This version also brings back the
`/NuMI/output/GDMLref <bool>` and `/NuMI/output/writeGDML <filename>`
commands.

As the original branch indicates this build uses `cmake` as part of the
build system. It also installs into a UPS `local_products` structure.

## Getting started for each sub-task

Assign the name of the working area, `$PROJECT`, based on your task

Here we’re using the branch name as a generic case and we’re assuming
that one is using the `numixgpvm01` node to do the work and the work
directory is in one’s home area. See the end of this page for changes if
using a `/nusoft/app/users/numix` or one of the `novagpvmXX` nodes.

    ssh numixgpvm01.fnal.gov

    # define the working directory used for this project
    # here we'll use a very generic name, but you should be specific for your task
    export PROJECT=g4numi_modern_g4

    ### begin numix, home directory use case

    cd ~  # your home directory
    export TOP=`pwd`
    export WORKPATH=${TOP}/${PROJECT}
    export EXPERIMENT=numix
    # "numix" grid slots don't exist have to use something else ..
    export JOBSUB_GROUP=fermilab

    ### end numix, home directory use case

    # setup a number of UPS areas located in CVMFS space
    source /cvmfs/fermilab.opensciencegrid.org/products/genie/bootstrap_genie_ups.sh

    # define where output file will go for grid jobs
    export OUTDIR=/pnfs/${EXPERIMENT}/scratch/users/${USER}/${PROJECT}

## Initial setup to build

    # make the work area
    mkdir -p $WORKPATH
    cd $WORKPATH

    # get the code and the right branch
    git clone ssh://p-numi-beam-sim@cdcvs.fnal.gov/cvs/projects/numi-beam-sim-g4numi g4numi
    cd g4numi
    git checkout main_modern_g4

    # make the auxiliary directories
    cd ..
    mkdir g4numi_build
    mkdir local_products

    # make local_products a viable UPS area, by supplying the magic subdir and files
    cp -va /grid/fermiapp/products/genie/local/.upsfiles local_products

## Building the code

    cd $WORKPATH

    cd g4numi_build

    source ../g4numi/ups/setup_for_development -d

    setup ninja v1_10_2

    # add the install area to the UPS areas 
    export PRODUCTS=${PRODUCTS}:${WORKPATH}/local_products

    buildtool -i -I ../local_products --generator ninja

    # at this point the install version should be a viable UPS product
    ups list -aK+ g4numi dev

    # the qualifier (-q flag) might differ ... see above
    setup g4numi dev -q e19:debug

    which g4numi
    # ~/g4numi_modern_g4/local_products/g4numi/dev/slf7.x86_64.e19.debug/bin/g4numi

## Setting up to run locally

    # add the install area to the UPS areas 
    export PRODUCTS=${PRODUCTS}:${WORKPATH}/local_products

    # at this point the install version should be a viable UPS product
    ups list -aK+ g4numi dev

    # the qualifier (-q flag) might differ ... see above
    setup g4numi dev -q e19:debug

## Setting up to submit to the grid

For this we must create an area where the `.mac`, job script and tarball
will live in PNFS, and ensure the output directory also exists in PNFS.

    # setup area for where tarball and job script will end up
     mkdir -p /pnfs/${EXPERIMENT}/scratch/users/${USER}/grid_cache/

    # setup output dir
    mkdir -p $OUTDIR

## Submitting jobs to the grid

The `.ProcessG4NuMI_localprod.py` script will make a tarball of the
`local_products` UPS area, and put that, the job script and the
`g4numi.mac` file in a subdir of `grid_cache` on PFNS for fetching from
the grid node.  
The job script `g4numi_job_localprod.sh` is what is run on the grid
node. The `g4numi.mac` file is the configured `.mac` file (except for
the filename and random seed which depend on `$PROCESS` when a multiple
of jobs are run as a cluster, such as the 100 jobs in the example
below).

    setup jobsub_client

    cd $WORKPATH/g4numi

    # "numix" grid slots don't exist have to use something else ..
    export JOBSUB_GROUP=fermilab
    ./ProcessG4NuMI_localprod.py --pot 500000 --outdir $OUTDIR --beamconfig me000z200i --n_jobs 100 --run 1

------------------------------------------------------------------------

## Alternative login and work areas

#### numix node `/nusoft/app/users/numix` area

    ssh numixgpvm01.fnal.gov
    ...
    cd /nusoft/app/users/numix/$USER
    export TOP=`pwd`
    export WORKPATH=${TOP}/${PROJECT}
    export EXPERIMENT=numix
    export JOBSUB_GROUP=fermilab

#### nova node `/exp/nova/app/users` area

    ssh novagpvm01.fnal.gov
    ...
    cd /exp/nova/app/users/$USER
    export TOP=`pwd`
    export WORKPATH=${TOP}/${PROJECT}
    export EXPERIMENT=nova
    export JOBSUB_GROUP=nova
