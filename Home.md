## Contents

- [NuMI Beam Simulations](#numi-beam-simulations)
- [Simulation Modules](#simulation-modules)
- [Data Products](#data-products)
- [Naming Convention](#naming-convention)
- [Shared Files](#shared-files)
- [NuMI-X code repositories - git](#numi-x-code-repositories---git)
  - [g4numi git branches](#g4numi-git-branches)
- [Resources](#resources)
  - [NuMI Beamline](#numi-beamline)
    - [NuMI Technical Design Handbook](#numi-technical-design-handbook)
    - [Drawings Database **Note: not available from offsite…**](#drawings-database-note-not-available-from-offsite)
    - [Other Drawing Sources](#other-drawing-sources)
    - [Other Documentation](#other-documentation)

## NuMI Beam Simulations

This area is devoted to work on the simulation of the NuMI Beamline.
This wiki should serve to facilitate those efforts by documenting how to
get, configure and run the code.

## Simulation Modules

| Modules | Location | Status | Description |
|----|----|----|----|
| g4numi | github (here) | Used | A pure `Geant4` based simulation of the beamline |
| flugg | redmine | Not used | Uses the same `g4numi` geometry, but interfaces to [fluka](http://www.fluka.org/fluka.php) for the actual particle physics |
| gnumi | redmine | Not used | The obsolete `GEANT3` based simulation |
| pbeam | redmine | Not used | A fast FORTRAN based simulation (also obsolete) |
| mars | redmine | Not used | An alternative simulation (while `mars` itself is kept up-to-date, the NuMI code to use it has probably fallen into disrepair). |

## Data Products

The most commonly used output of the first three of the simulation modules is
an ntuple that represents hadrons and muons that decay to give
neutrinos. At present, these give four different variants of the ntuple
(Minerva’s version of `g4numi` is not reflected in the mainline branch
of the code). These ntuples are very similar in form but not exactly
interchangeable in general. The
[`GENIE`](https://cdcvs.fnal.gov/redmine/projects/genie/wiki) neutrino
interaction generator can by default read all three (but not the Minerva
variant without modification). Ongoing work has a long-term goal of
migrating the first two simulations (`g4numi` and `flugg`) to a common,
extensible ntuple format:
[Dk2nu](https://cdcvs.fnal.gov/redmine/projects/nusoftart/wiki/Dk2nu)

## Naming Convention

The names of simulation configurations take the following form:
\[l/m\]\[e/n\]\[nnn\]z\[nnn\]i

- \[l/m\]: l = low energy horn 2 position, m = medium energy horn 2
  position
- \[e/n\]: e = MINOS target, n = NOvA target. In the event of target
  design changes, we have 24 letters left in the alphabet
- \[nnn\]z = pull back (unchanged for MINOS target, relative to nominal
  pos. for NOvA target)
- \[nnn\]i = horn current in kA (same as for MINOS)

A standard MINOS run would have been le010z185i; a standard NOvA run
will be mn000z200i.

## Shared Files

Files can be shared across Numi-X experiments. [This](Locations-of-shared-files) page gives more detail.

## NuMI-X code repositories - git

The older CVS multi-project repository was split into individual git
repositories for the separate “modules”. The projects were all initially 
added to redmine. The module currently used, g4numi, is now on github
and can be checked out by:

    git clone git@github.com:NuSoftHEP/g4numi.git

For modules still on redmine, they can be checked out by:

    git clone ssh://p-numi-beam-sim@cdcvs.fnal.gov/cvs/projects/numi-beam-sim-<repo-name>

a read-only copy can be retrieved by using:

    git clone http://cdcvs.fnal.gov/projects/numi-beam-sim-<repo-name>

Redmine insists that the repo name be prefixed by the project name
`numi-beam-sim`.

### g4numi git branches

<table>
<thead>
<tr>
<th>branch</th>
<th>purpose</th>
<th>origin</th>
<th>date</th>
</tr>
</thead>
<tbody>
<td colspan=4>“development branches”</td>
<tr>
<td>main</td>
<td>primary development branch</td>
<td>minerva</td>
<td>2020-12-08</td>
</tr>
<tr>
<td>main_modern_g4</td>
<td>primary development branch for modern g4 code</td>
<td>main_use_cmake</td>
<td></td>
</tr>
<tr>
<td>main_use_cmake</td>
<td>the standard g4numi built with cmake</td>
<td>main</td>
<td></td>
</tr>
<td colspan=4>“frozen branches”</td>
<tr>
<td>ancient</td>
<td>historical reference</td>
<td>original main branch</td>
<td>2020-12-08</td>
</tr>
<tr>
<td>minerva</td>
<td>minerva (geant4)</td>
<td>forked from minos repo<br />
(re-integrated)</td>
<td></td>
</tr>
<tr>
<td>nova</td>
<td>nova (flugg)</td>
<td>forked from minos repo<br />
(re-integrated)</td>
<td>?</td>
</tr>
<tr>
<td>proto1-numix</td>
<td>numi-x geant4 development<br />
(only for G4.9.6 and earlier)</td>
<td>minerva</td>
<td>2013-08-19</td>
</tr>
<tr>
<td>proto2-numix</td>
<td>numi-x flugg development</td>
<td>nova</td>
<td>2013-03-23</td>
</tr>
<tr>
<td>proto3-numix</td>
<td>numi-x geant4 development<br />
latest minerva changes<br />
with modifications for<br />
Geant4.10.1+</td>
<td>minerva</td>
<td>2016-06-29</td>
</tr>
</tbody>
</table>

## Resources

### NuMI Beamline

#### [NuMI Technical Design Handbook](http://www-numi.fnal.gov/numwork/tdh/tdh_index.html)

A followup on the TDR; contains later information; section 4.4 has
diagrams, photos and references to CAD drawing numbers that might be of
particular interest.

#### [Drawings Database](http://www-admscad.fnal.gov/) **Note: not available from offsite…**

A source of “released” CAD drawings; try this, but it is an
incomplete source. To access drawings click on “query” on left; enter a
search string. If you have a drawing number try that; otherwise try
strings involving names such as “numi” and “horn”, etc. \[VPN in to
access\]

[Here](Table-of-document-numbers-in-the-drawings-database) is a table of document numbers in the drawings database. And [Here](Other-Drawing-Sources) are other drawing sources.

#### Other Documentation

https://cdcvs.fnal.gov/redmine/projects/numi-beam/wiki/NuMI_beamline_documentation
