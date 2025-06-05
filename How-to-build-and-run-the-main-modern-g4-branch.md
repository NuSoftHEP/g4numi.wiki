## Contents <!-- omit in toc -->
- [Why use main\_modern\_g4?](#why-use-main_modern_g4)
- [Build the code](#build-the-code)
  - [Setup your environment](#setup-your-environment)
  - [Initial setup to build](#initial-setup-to-build)
  - [Building the code](#building-the-code)
- [Use the code](#use-the-code)
  - [Setting up to run locally](#setting-up-to-run-locally)
  - [Setting up to submit to the grid](#setting-up-to-submit-to-the-grid)
  - [Submitting jobs to the grid on numix](#submitting-jobs-to-the-grid-on-numix)
- [Alternative login and work areas](#alternative-login-and-work-areas)
  - [numix node `/nusoft/app/users/numix` area](#numix-node-nusoftappusersnumix-area)
  - [nova node `/exp/nova/app/users` area](#nova-node-expnovaappusers-area)
    - [g4numi on AL9 with spack (geant4 11.3.0 only)](#g4numi-on-al9-with-spack-geant4-1130-only)
    - [Submitting jobs to the grid with AL9 g4numi](#submitting-jobs-to-the-grid-with-al9-g4numi)
    - [g4numi in SL7 container](#g4numi-in-sl7-container)
    - [Submitting jobs to the grid with SL7 g4numi](#submitting-jobs-to-the-grid-with-sl7-g4numi)

## Why use main_modern_g4?

The `main_modern_g4` branch is based on `main_use_cmake` branch with
changes to (a) fill the momenta as the particle was just before the
interaction and (b) the struck nucleus, for PPFX without the need for a
modified version of Geant4 (`MinervaElementIterator`).

This code also allows `g4numi` to select an alternative physics list (default
`FTFP_BERT`) by supplying a 2nd argument to the command (beyond the
`.mac` file). This `dkmeta` data object will reflect the version of
Geant4 and the base version of the physics list actually used (rather
than being hardcoded). This version also depends on the `dk2nudata` UPS
product for the `Dk2Nu` data structures rather than using an internal
(ancient) copy. This version also brings back the
`/NuMI/output/GDMLref <bool>` and `/NuMI/output/writeGDML <filename>`
commands.

As the original branch indicates, this build uses `cmake` as part of the
build system. It also installs into a UPS `local_products` structure.

It's come to the point where `main_modern_g4` is essentially the `main`
branch of the repository, as the non-cmake build of g4numi has become 
obsolete. At some point in time we will rename `main_modern_g4` to simply 
`main`, but that time is not now...

## Build the code

### Setup your environment

Assign the name of the working area, `$PROJECT`, based on your task

Here we’re using the branch name as a generic case and we’re assuming
that one is using the `numixgpvm01` node to do the work and the work
directory is in one’s home area. 
<div style="font-size:125%; px;color:red;">
See the end of this page for changes if using a novagpvm node.
</div>
<br>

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

### Initial setup to build

    # make the work area
    mkdir -p $WORKPATH
    cd $WORKPATH

    # get the code and the right branch
    git clone git@github.com:NuSoftHEP/g4numi.git g4numi
    cd g4numi
    git checkout main_modern_g4

    # make the auxiliary directories
    cd ..
    mkdir g4numi_build
    mkdir local_products

    # make local_products a viable UPS area, by supplying the magic subdir and files
    cp -va /cvmfs/dune.opensciencegrid.org/products/dune/.upsfiles local_products

### Building the code

    cd $WORKPATH
    cd g4numi_build
    setup ninja v1_10_2
    source ../g4numi/ups/setup_for_development -d

    # add the install area to the UPS areas 
    export PRODUCTS=${PRODUCTS}:${WORKPATH}/local_products

    buildtool -I ../local_products -bti -j16 --generator ninja

g4numi should now be built as a UPS product.

## Use the code

### Setting up to run locally

You will need to setup your environment to use the newly built g4numi UPS product.

    # add the install area to the UPS areas 
    export PRODUCTS=${PRODUCTS}:${WORKPATH}/local_products

    # at this point the install version should be a viable UPS product. The command below should output the configuration of the product
    ups list -aK+ g4numi dev

    # the qualifier (-q flag) might differ ... see output from above command
    setup g4numi dev -q e19:debug

### Setting up to submit to the grid

For this we must create an area where the `.mac`, job script and tarball
will live in PNFS, and ensure the output directory also exists in PNFS.

    # setup area for where tarball and job script will end up
     mkdir -p /pnfs/${EXPERIMENT}/scratch/users/${USER}/grid_cache/

    # setup output dir
    mkdir -p $OUTDIR

### Submitting jobs to the grid on numix

The `ProcessG4NuMI_localprod.py` script will make a tarball of the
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

The above setup is slightly different depending on which work area you are using. 
See below for the differences when on a numix node or on a nova node. These 
differences are important for both the build and running of the software.

### numix node `/nusoft/app/users/numix` area

    ssh numixgpvm01.fnal.gov
    ...
    export PROJECT=g4numi_modern_g4
    cd /nusoft/app/users/numix/$USER
    export TOP=`pwd`
    export WORKPATH=${TOP}/${PROJECT}
    export EXPERIMENT=numix
    export JOBSUB_GROUP=fermilab
    # setup a number of UPS areas located in CVMFS space
    source /cvmfs/fermilab.opensciencegrid.org/products/genie/bootstrap_genie_ups.sh

    # define where output file will go for grid jobs
    export OUTDIR=/pnfs/${EXPERIMENT}/scratch/users/${USER}/${PROJECT}

### nova node `/exp/nova/app/users` area

The NOvA gpvms have moved from SL7 to AL9. We have a version of 
g4numi that can be loaded using the spack tool, although there is no 
option to choose which version of geant4 to use. It is only built 
against geant4 11.3.0. If you want to use geant4 with an earlier 
version of geant4, you will have to use the SL7 container on the 
gpvms and follow the build instructions above.

#### g4numi on AL9 with spack (geant4 11.3.0 only)

The spack build is undergoing development so these steps will change at some point.

    # logon to nova gpvm (we use 01 as an example, but could be any)
    ssh novagpvm01.fnal.gov
    # source nova setup scripts
    source /cvmfs/nova.opensciencegrid.org/novasoft/slf7/novasoft/setup/setup_nova.sh
    # the spack environment should now be active
    spack load g4numi

#### Submitting jobs to the grid with AL9 g4numi

We recommend using the SL7 build for now. Instructions for running on AL9 will be added soon.

#### g4numi in SL7 container

Follow the build instructions at the top of this page, but use the 
environment setup below.

    # logon to nova gpvm (we use 01 as an example, but could be any)
    ssh novagpvm01.fnal.gov
    export PROJECT=g4numi_modern_g4
    source /cvmfs/nova.opensciencegrid.org/novasoft/slf7/novasoft/setup/setup_nova.sh
    # setup SL7 container tools
    spack load nova-grid-utils
    # enter SL7 container
    sl7-nova
    # setup environment
    cd /exp/nova/app/users/$USER
    export TOP=`pwd`
    export WORKPATH=${TOP}/${PROJECT}
    export EXPERIMENT=nova
    export JOBSUB_GROUP=nova
    # setup a number of UPS areas located in CVMFS space
    source /cvmfs/fermilab.opensciencegrid.org/products/genie/bootstrap_genie_ups.sh

    # define where output file will go for grid jobs
    export OUTDIR=/pnfs/${EXPERIMENT}/scratch/users/${USER}/${PROJECT}

#### Submitting jobs to the grid with SL7 g4numi

If you built g4numi in an SL7 container, you will have to adjust the job submission scripts of g4numi to use the SL7 container.

    # logon to nova gpvm (we use 01 as an example, but could be any)
    ssh novagpvm01.fnal.gov
    source /cvmfs/nova.opensciencegrid.org/novasoft/slf7/novasoft/setup/setup_nova.sh
    spack load nova-grid-utils
    cd $WORKSPACE/g4numi
    export JOBSUB_GROUP=nova
    export EXPERIMENT=nova
    export JOBSUB_AUTH_METHODS="proxy,token"
    ./ProcessG4NuMI_localprod.py --pot <desired POT> --outdir $OUTDIR --beamconfig me000z200i --n_jobs <desired njobs> --run <run number> --sl7
    # go to the website given from above command and complete authentication

Your data output and run log should be saved in $OUTDIR. The `sl7` option tells the submission script to run the grid job in an SL7 singularity image.