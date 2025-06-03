# ACNET Variables

Table of ACNET device names relevant to the NuMI muon monitors.

<table>
<thead>
<tr>
<th>Name</th>
<th>Index</th>
<th>Units</th>
<th>Timeline</th>
<th>Description</th>
<th>Code</th>
</tr>
</thead>
<tbody>
<tr>
<td>E:HADMDS[i]</td>
<td>i=104, 152-199</td>
<td>Volts</td>
<td>Dec-04</td>
<td>Signal reading. These array buffers store the raw reading from each
channel of the monitors’ swic scanner ON $A9. $A9 is the event which
signals beam is being delivered to NuMI. Reading comes from the VME
front end. There is a conversion applied in the VME front end which
takes the readings from ADC’s to Volts. The swic scanners are triggered
on $A9+0.01ms. The gate is 16.666s (must be to avoid 60Hz noise). The
E:HADMDS[i] and E:MMA#DS[i] buffers are filled after
$A9+0.01ms+16.666ms+~3ms. Read into lumberjack in NUMI logger on
AD+1.9sec</td>
<td></td>
</tr>
<tr>
<td>E:MMA#DS[i]</td>
<td>i=104-136, 152-199<br />
#=1,2,3</td>
<td>Volts</td>
<td>Dec-04</td>
<td>Signal reading. These array buffers store the raw reading from each
channel of the monitors’ swic scanner ON $A9. $A9 is the event which
signals beam is being delivered to NuMI. Reading comes from the VME
front end. There is a conversion applied in the VME front end which
takes the readings from ADC’s to Volts. The swic scanners are triggered
on $A9+0.01ms. The gate is 16.666s (must be to avoid 60Hz noise). The
E:HADMDS[i] and E:MMA#DS[i] buffers are filled after
$A9+0.01ms+16.666ms+~3ms. Read into lumberjack in NUMI logger on
AD+1.9sec</td>
<td></td>
</tr>
<tr>
<td>E:HADMPD[i]</td>
<td>i=104, 152-199</td>
<td>Volts</td>
<td>Jan-08, only correct after 10-Apr-09</td>
<td>Pedestal. These array buffers store the raw reading from each
channel of the monitors’ swic scanner ON $AD. $AD is the event which
comes ~1.2 secs before $A9. Thus there is no beam during this reading.
Reading comes from the VME front end. There is a conversion applied in
the VME front end which takes the readings from ADC’s to Volts. The swic
scanners are triggered on $AD+1.1s. The gate is 16.666s (must be to
avoid 60Hz noise). The E:HADMPD[i] and E:MMA#PD[i] buffers are filled
after $AD+1.1s+16.666ms+~3ms. Read into lumberjack in NUMI logger on
AD+1.9sec.</td>
<td></td>
</tr>
<tr>
<td>E:MMA#PD[i]</td>
<td>i=104-136, 152-199<br />
#=1,2,3</td>
<td>Volts</td>
<td>Jan-08, only correct after 10-Apr-09</td>
<td>Pedestal. These array buffers store the raw reading from each
channel of the monitors’ swic scanner ON $AD. $AD is the event which
comes ~1.2 secs before $A9. Thus there is no beam during this reading.
Reading comes from the VME front end. There is a conversion applied in
the VME front end which takes the readings from ADC’s to Volts. The swic
scanners are triggered on $AD+1.1s. The gate is 16.666s (must be to
avoid 60Hz noise). The E:HADMPD[i] and E:MMA#PD[i] buffers are filled
after $AD+1.1s+16.666ms+~3ms. Read into lumberjack in NUMI logger on
AD+1.9sec.</td>
<td></td>
</tr>
<tr>
<td>E:HADINT</td>
<td></td>
<td>Volts</td>
<td>Dec-04</td>
<td>These devices are the sum of the readings from each pixel of each monitor. No
corrections are applied (raw data). Calculated in VME front end.
These devices are computed after the E:HADMDS[i] and E:MMA#DS[i] buffers
are filled. Read into lumberjack in NUMI logger on AD+1.5sec.</td>
<td><code>E:HADINT=SUM(i=104, 152-199)E:HADMDS[i]</code></td>
</tr>
<tr>
<td>E:MM#INT</td>
<td>#=1,2,3</td>
<td>Volts</td>
<td>Dec-04</td>
<td>These devices are the sum of the readings from each pixel of each monitor. No
corrections are applied (raw data). Calculated in VME front end.
These devices are computed after the E:HADMDS[i] and E:MMA#DS[i] buffers
are filled. Read into lumberjack in NUMI logger on AD+1.5sec.</td>
<td><code>E:MM#INT=SUM(i=104-­136, 152-199)E:MMA1DS[i]</code></td>
</tr>
<tr>
<td>E:HADCNT</td>
<td></td>
<td>Volts</td>
<td>Jan-08, only correct after 10-Apr-09</td>
<td>These devices are the pedestal corrected sum of the readings from each pixel of
each monitor.
For the DS buffers see above. For the PD buffers: The swic scanners<br />
are triggered on $AD+1.1s. The gate is 16.666s (must be to avoid 60Hz noise). The
E:HADMPD[i] and E:MMA#PD[i] buffers are filled after $AD+1.1s+16.666ms+~3ms.<br />
Read into lumberjack in NUMI logger on AD+1.5sec</td>
<td><code>E:HADCNT=SUM(i= 104, 152­-199)[E:HADMDS[i]-E:HADMPD[i]]</code></td>
</tr>
<tr>
<td>E:MM#CNT</td>
<td>#=1,2,3</td>
<td>Volts</td>
<td>Jan-08, only correct after 10-Apr-09</td>
<td>These devices are the pedestal corrected sum of the readings from each pixel of
each monitor.
For the DS buffers see above. For the PD buffers: The swic scanners<br />
are triggered on $AD+1.1s. The gate is 16.666s (must be to avoid 60Hz noise). The
E:HADMPD[i] and E:MMA#PD[i] buffers are filled after $AD+1.1s+16.666ms+~3ms.<br />
Read into lumberjack in NUMI logger on AD+1.5sec</td>
<td><code>E:MM#CNT=SUM(i=104-136, 152-199)[E:MMA1DS[i]-E:MMA#PD[i]</code></td>
</tr>
<tr>
<td>E:HADPRC</td>
<td></td>
<td>Volts</td>
<td></td>
<td>These devices are the pressure corrected(only) sum of the readings from each
pixel of each monitor.
These devices are computed on $A5 (timeline is $A5­$AD­$A9), so the
computation is 1
spill behind. The time stamp is pushed back to the previous
$AD+0.3s so when plotting the POT normalized quantities the readings match for
each spill. These devices are logged in Lumberjack in the Stats logger.</td>
<td><code>E:HADPRC=E:HADINT*[1.0-0.00105*(E:HMGPR-700.0)]</code></td>
</tr>
<tr>
<td>E:MM#PRC</td>
<td>#=1,2,3</td>
<td>Volts</td>
<td></td>
<td>These devices are the pressure corrected(only) sum of the readings from each
pixel of each monitor.
These devices are computed on $A5 (timeline is $A5­$AD­$A9), so the<br />
computation is 1
spill behind. The time stamp is pushed back to the previous
$AD+0.3s so when plotting the POT normalized quantities the readings match for<br />
each spill. These devices are logged in Lumberjack in the Stats logger.</td>
<td><code>E:MM#PRC=E:MM#INT*[1.0-0.00105*(E:MM#GPR-800.0)]</code></td>
</tr>
<tr>
<td>E:HADCOR</td>
<td></td>
<td>Volts</td>
<td></td>
<td>These devices are the pedestal, calibration and pressure corrected sum of the readings
from each pixel of each monitor. hadcal[] and mm#cal[] are the
calibration constants determined before the monitors’ installation (see Dharma’s thesis).
These devices are computed on $A5 (timeline is $A5­$AD­$A9), so the computation is 1
spill behind. The time stamp is pushed back to the previous $AD+0.3s so when plotting the
POT normalized quantities the readings match for each spill. These devices are logged in
Lumberjack in the Stats logger.</td>
<td><code>E:HADCOR={SUM(i=104,152-199)[(E:HADMDS[i]–E:HADMPD[i])*hadcal[i]]}*[1.0-0.00105*(E:HMGPR-700.0)]</code></td>
</tr>
<tr>
<td>E:MM#COR</td>
<td>#=1,2,3</td>
<td>Volts</td>
<td></td>
<td>These devices are the pedestal, calibration and pressure corrected sum of the readings
from each pixel of each monitor. hadcal[] and mm#cal[] are the
calibration constants determined before the monitors’ installation (see Dharma’s thesis).
These devices are computed on $A5 (timeline is $A5­$AD­$A9), so the computation is 1
spill behind. The time stamp is pushed back to the previous $AD+0.3s so when plotting the
POT normalized quantities the readings match for each spill. These devices are logged in
Lumberjack in the Stats logger.</td>
<td><code>E:MM#COR={SUM(i=104,152-199)[(E:MMA#DS[i]–E:MMA#PD[i])*mm#cal[i]]}*[1.0­-0.00105*(E:MM#GPR-800.0)]</code></td>
</tr>
<tr>
<td>E:HADXAV</td>
<td></td>
<td>Inches</td>
<td>Dec-04</td>
<td>These devices are the gaussian average of the X and Y monitor profiles. X and Y
profiles are made using E:HADMDS[i] and E:MMA#DS[i]. The profiles are fit to a<br />
gaussian. Might be calculated in VME front end.
These devices are computed after the E:HADMDS[i] and E:MMA#DS[i] buffers
are filled. Read into lumberjack in NUMI logger on AD+1.5sec.</td>
<td></td>
</tr>
<tr>
<td>E:MM#XAV</td>
<td>#=1,2,3</td>
<td>Inches</td>
<td>Dec-04</td>
<td>These devices are the gaussian average of the X and Y monitor profiles. X and Y
profiles are made using E:HADMDS[i] and E:MMA#DS[i]. The profiles are fit to a<br />
gaussian. Might be calculated in VME front end.
These devices are computed after the E:HADMDS[i] and E:MMA#DS[i] buffers
are filled. Read into lumberjack in NUMI logger on AD+1.5sec.</td>
<td></td>
</tr>
<tr>
<td>E:HADYAV</td>
<td></td>
<td>Inches</td>
<td>Dec-04</td>
<td>These devices are the gaussian average of the X and Y monitor profiles. X and Y
profiles are made using E:HADMDS[i] and E:MMA#DS[i]. The profiles are fit to a<br />
gaussian. Might be calculated in VME front end.
These devices are computed after the E:HADMDS[i] and E:MMA#DS[i] buffers
are filled. Read into lumberjack in NUMI logger on AD+1.5sec.</td>
<td></td>
</tr>
<tr>
<td>E:MM#YAV</td>
<td>#=1,2,3</td>
<td>Inches</td>
<td>Dec-04</td>
<td>These devices are the gaussian average of the X and Y monitor profiles. X and Y
profiles are made using E:HADMDS[i] and E:MMA#DS[i]. The profiles are fit to a<br />
gaussian. Might be calculated in VME front end.
These devices are computed after the E:HADMDS[i] and E:MMA#DS[i] buffers
are filled. Read into lumberjack in NUMI logger on AD+1.5sec.</td>
<td></td>
</tr>
<tr>
<td>E:HMHVi</td>
<td>i=1-8</td>
<td>Volts</td>
<td>Before Nov-07, all droges set to 130V.<br />
After Nov-07, all droges set to 90V.</td>
<td>The high voltage readings from the droges supplying the HV to the
hadron monitor.
Logged in LUMBERJACK in the NuMI 2min datalogger. E:HMHV4 is also logged
in the NUMI AD+1.5s datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MM#HVj</td>
<td>#=1,2,3<br />
j=1,2,3</td>
<td>Volts</td>
<td></td>
<td>The high voltage readings from the
droges supplying the HV to muon monitors. All HV droges are set to 300V.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:HMGPR</td>
<td></td>
<td>Torr</td>
<td></td>
<td> These are the pressures in the gas lines of each monitor. The
measurement is taken at the underground electronics rack just after the gas line
fans out to the individual monitors.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MM#GPR</td>
<td>#=1,2,3</td>
<td>Torr</td>
<td></td>
<td> These are the pressures in the gas lines of each monitor. The
measurement is taken at the underground electronics rack just after the gas line
fans out to the individual monitors.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:HMRTD</td>
<td></td>
<td>Fahrenheit</td>
<td>Before Jul-10</td>
<td>Temperature at the location of the
hadron monitor. In Nov 2007 the hadron monitor was replaced. The new hadron
monitor does not have a temperature sensor.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:HMRTD</td>
<td></td>
<td>p.p.m.</td>
<td>After Jul-10</td>
<td>The O2 content in the helium gas line measured at the underground
electronics rack just before the line fans out to the individual monitors.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MM#RTD</td>
<td>#=1,2,3</td>
<td>Fahrenheit</td>
<td></td>
<td>Temperatures in alcoves 1, 2 and 3,
respectively. The measurement is taken somewhere near the monitor itself.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:HMGF</td>
<td></td>
<td>Torr</td>
<td></td>
<td>Flow rates of the helium gas
to the the hadron monitor, and muon monitors 1, 2 and 3 respectively. The
measurement is taken by flow meters at the underground electronics rack just<br />
after the gas line fans out to the individual monitors. The flow meter needle valve
can be manually controlled to change the flow rates.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MM#GF</td>
<td>#=1,2,3</td>
<td>Torr</td>
<td></td>
<td>Flow rates of the helium gas
to the the hadron monitor, and muon monitors 1, 2 and 3 respectively. The<br />
measurement is taken by flow meters at the underground electronics rack just
after the gas line fans out to the individual monitors. The flow meter needle valve
can be manually controlled to change the flow rates.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MGSMPD[i]</td>
<td>i=104,105,106</td>
<td></td>
<td></td>
<td>These devices are the readings from the gas calibration chamber located in the
gas exhaust line of muon monitors 1(104), 2(105) and 3(106). No corrections are<br />
applied (raw data).
Reading comes from the VME front end. There is a conversion applied in the
VME front end which takes the readings from ADC’s to Volts.
The swic scanner is triggered on $AD+0.1s. The gate is .5s. The E:MGSMPD<br />
buffer is filled after $AD+0.1s+0.5s+~3ms. Read into lumberjack in NUMI logger
on AD+1.5sec.</td>
<td></td>
</tr>
<tr>
<td>E:MGSMM#</td>
<td>#=1,2,3</td>
<td></td>
<td></td>
<td>These devices are the pressure corrected readings from the gas calibration
chamber located in the gas exhaust line of the muon monitors.
These devices are computed on $A5 (timeline is $A5­$AD­$A9), so the<br />
computation is 1 spill behind. The time stamp is pushed back to the previous
$AD+0.3s. These devices are logged in Lumberjack in the Stats logger.</td>
<td><code>E:MGSMM1=E:MGSMPD[104]*[1.0-0.00141*(E:MM1GPR–800.0)]
E:MGSMM2=E:MGSMPD[105]*[1.0-0.00141*(E:MM2GPR–800.0)]
E:MGSMM3=E:MGSMPD[106]*[1.0-0.00141*(E:MM3GPR­­-800.0)]</code></td>
</tr>
<tr>
<td>E:MM#GPD</td>
<td>#=1,2,3</td>
<td>Torr</td>
<td></td>
<td>The pressures in the gas lines of the muon monitors. The
measurement is taken at the location of the respective gas calibration chambers.<br />
Currently only pressure transducers in the lines of MM1 and MM2
exist. Because the device that reads out the MM1
transducer is broken the MM1 transducer is<br />
connected to the MM2 read out and the MM2 transducer is connected to the
MM3 readout. Also, the readings are wrong. Reading are ~500torr, but they<br />
should be closer to 800torr.
Logged in LUMBERJACK in the NuMI 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MGSHP#</td>
<td>#=1,2</td>
<td>psi</td>
<td></td>
<td>The pressures in the gas lines of the manifold
gas supply bottles(the 8­pack) and the single spare bottle, respectively.
Logged in LUMBERJACK in the FixTr 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MGSPUP</td>
<td></td>
<td>psi</td>
<td></td>
<td>The pressures in the gas lines after the pressure
regulation which steps the pressure from the bottles down from 2000psi to 60psi.
Measured just after the step down at the gas supply rack in the
MINOS service building.
Logged in LUMBERJACK in the FixTr 2min datalogger.</td>
<td></td>
</tr>
<tr>
<td>E:MGSP</td>
<td></td>
<td>psi</td>
<td></td>
<td>The pressures in the gas lines after the pressure
regulation which steps the pressure from the bottles down from 2000psi to 60psi.<br />
Measured at the underground electronics
rack before the gas line fan out to the individual monitors.
Logged in LUMBERJACK in the NUMI 2min datalogger.</td>
<td></td>
</tr>
</tbody>
</table>
