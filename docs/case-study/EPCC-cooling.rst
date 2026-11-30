Optimising the hybrid cooling system at the Advanced Computing Facility 
========================================================================

Authors
-------

Harry Rhodes and Thian Iskandar, Zoe Payne, Lorna Smith, Paul Clark,
Adrian Jackson, EPCC, The University of Edinburgh

Abstract
--------

The Advanced Computing Facility at EPCC operates a hybrid cooling
system, cooling machines such as and the National Compute Resource
Cirrus [1] and previously the UK’s National Supercomputing service
ARCHER2 [2]. During summer 2026, while ARCHER2 was operational, the
cooling system was investigated with the aim of reducing overall power
consumption. Investigation of a set of ARCHER2 Cooling Distribution Unit
(CDU) setpoints found these to be limiting the cooling performance.
Investigation suggested these could be changed without additional risk
to the service and the setpoints across all 6 CDUs were slowly changed.
Coupled with this, maintenance cleaning of the towers was carried out.
Increasing return temperatures, together with tower cleaning, improved
free-cooling performance by ≈13% and decreasing computer cooling (CC)
pump power by ≈30%.

Introduction
------------

The Advanced Computing Facility (ACF) is a large-scale HPC and data
facility, owned and operated by EPCC [3] at the University of Edinburgh.
EPCC is a UK National Supercomputing Centre, with the ACF being one of
Europe's largest research computing data centres. EPCC is committed to
ensuring the ACF reduces it's carbon footprint and contributes to the
University of Edinburgh being zero carbon by 2040. This is being
achieved through a series of initiatives around efficient cooling,
biodiversity, energy efficiency, and re-use and recycling.

Method
------

The ACF has a series of chilled water loops which are closed loop, with
water absorbing heat from large-scale systems before being cooled and
recirculated. This ensures the amount of water consumed on site is
minimal.

The site’s cooling system is a hybrid one, with three operational modes:

- full free cooling, where the water loop is fully cooled by the outside
  weather through dry air cooling towers (DACs);

- hybrid cooling, where some of the water is cooled by free cooling and
  some cooled by conventional mechanical chillers;

- and full mechanical cooling, when mechanical chillers are used
  entirely, active when the outdoor temperature is too high to provide
  any free cooling benefit.

ARCHER2 was the UK National Supercomputing Service, an HPE Cray EX
architecture with 5,860 compute nodes, 750,080 CPU cores, and 15+ PB of
storage. The system is now closed and will be replaced by the Next
National Supercomputing Service, which is in the procurement phase.
ARCHER2 utilised direct liquid cooling, which allows coolant to flow
close to heat generating components. ARCHER2’s internal cooling loop
temperature is maintained by one of the site’s chilled water loops,
through six Coolant Distribution Units (CDUs). The two loops travel
through these heat exchangers, with thermal load transfer occurring
without mixing of these. The return temperature from the ARCHER2 cooling
loop directly impacts the speed of ARCHER2’s cooling loop pump and the
load on the mechanical chillers.

Results
-------

Following a review with HPE and one of the cooling loop designers it was
established that the ARCHER2 return temperature could potentially be
increased without increasing the risk to the system. This had the
potential to reduce the computer cooling loop pump speed and to reduce
mechanical chiller load, thus reducing power consumption and mechanical
wear. This also has the potential to improve the services resilience to
hot weather.

To increase the return temperature, the setpoints across all 6 ARCHER2
Cooling Distribution Unit (CDU)s were slowly changed. The rollout showed
significant increases in return temperatures (approx. 5°C). This, in
turn, also increased the outlet temperature. The increase in free
cooling also has a knock-on effect of reducing chiller load, saving a
significant amount of power used for cooling.

Routine cleaning of the Dry Air Cooling (DAC) fins was being performed
concurrently with the CDU change rollout, the reality of a working
large-scale facility rather than a research setup. As such the change in
free cooling performance cannot be wholly attributed to the CDU changes.
However, overall, tower cleaning and the CDU changes resulted in
improved free-cooling performance by ≈13% and decreasing computer
cooling (CC) pump power by ≈30%.

Lessons Learnt / Future work
----------------------------

To further improve the load shedding efficiency, future work will
investigate the use of predictive modelling. By analysing historical
data, future system behaviours under varying conditions can be
forecasted. As more data is gathered, the predictive approach would
enable the load shedding mechanism to be more proactive. This will be
particularly relevant as we move to the Next National Supercomputing
Service. Future work will also investigate the improvements realised
from the use of adiabatic cooling in the new extended computer room 4,
replacing DACs. These adiabatic coolers should reduce the amount of
mechanical chilling required and thus reduce power consumption without
significant increase in water consumption.

Sustainability Impacts
----------------------

The use of cooling towers significantly reduces power consumption over
exclusive use of mechanical chillers. The ACF has a certified renewable
energy contract and the carbon intensity of the South Scotland region is
also very low due to the abundance of renewal energy sources in the
region. Hence the impact on emissions of reducing power consumption is
small for the ACF. However minimising energy consumption on site is
important, providing greater resource for our neighbours, linking
directly to the United Nation’s Sustainability Development Goal 7, which
aims “to ensure universal access to affordable, reliable, sustainable
and moder energy for all by 2030” [4].

Conclusions
-----------

BEMS provides a rich set of real-time data for the hybrid cooling system
at the ACF. The student interns were able to utilise this data to assess
the impact of two improvements to the on-site cooling and to understand
the impact of hot weather on the site. Changes to the return temperature
on all 6 CDUs on ARCHER2, coupled with cleaning of the DAC fans,
resulted in improved free-cooling performance by ≈13% and decreasing
computer cooling pump power by ≈30%. This is a significant benefit that
has both a cost and environmental impact. This real-time monitoring also
allowed dynamic load scaling to be implemented based on real-time
weather conditions, reduced the ARCHER2 compute capacity lost to hot
weather to under 1.9%.

Acknowledgements
----------------

This work was funded by the NetDRIVE Dash4action [5] and CONTINENTS
projects [6].

References
----------

[1] Cirrus, National Compute Resource, See: https://www.cirrus.ac.uk
(accessed Nov 2026)

[2] ARCHER2, The UK National Supercomputer, See:
https://www.archer2.ac.uk (accessed Nov 2026)

[3] EPCC, UK National Supercomputing Centre, See:
https://www.epcc.ed.ac.uk (accessed Nov 2026)

[4] United Nation’s Sustainability Development Goal 7, See:
https://sdgs.un.org/goals/goal7 (accessed Nov 2026)

[5] NetDRIVE Dash4action community project, See:
https://uknetdrive.org/netdrive-community-projects (accessed Nov 2026)

[6] CONTINENTS, See:
https://www.epcc.ed.ac.uk/research-epcc-expanding-boundaries-understanding
(accessed Nov 2026)
