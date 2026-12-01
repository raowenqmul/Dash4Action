User Dashboards and User Reporting
=====

Having established methods for measuring and reporting energy use and carbon 
emissions, the next step is communicating this information effectively to users 
and stakeholders. There is a well-known management principle that "what gets 
measured gets improved". By giving timely feedback on the environmental impact of 
computing activities, DRI operators can help users make informed decisions about 
how they use shared resources and identify opportunities to reduce unnecessary 
energy consumption and associated carbon emissions.

The purpose of user reporting is not to apportion blame or discourage appropriate 
use of computing resources, although it may help identify and discourage wasteful 
use of computing resources. Rather, reporting should empower users to understand 
the consequences of their computing actions and identify opportunities to improve 
efficiency. It is important to report both energy consumption and carbon 
emissions. Users can often influence their energy consumption directly through 
software design and resource utilisation choices, whereas carbon emissions are 
also influenced by factors controlled by the facility operator such as electricity 
procurement and infrastructure efficiency.


Reporting is also valuable beyond individual users. Principal Investigators (PIs), 
facility operators, sustainability teams, funders and host institutions all have 
an interest in understanding how resources are being used and what environmental 
impacts result.

Reporting to Users
----

The most effective reporting mechanisms present information regularly and in a 
form that can be readily understood.

Possible approaches include:

* Periodic email reports to individual users.
* Dashboards accessible through user portals.
* Project-level reporting for Principal Investigators.
* Sustainability reports for institutional stakeholders.

Reports should ideally include:

* Energy consumption attributable to a user or project.
* Carbon emissions attributable to a user or project.

These may be augmented by providing: 

* Historical trends showing changes over time.
* Comparisons against previous reporting periods.
* Indicators of inefficient resource usage.

Where carbon emissions are reported, it may be useful to provide real-world 
equivalencies to aid interpretation. For example, carbon emissions may be 
expressed in terms of equivalent passenger road travel distances or other commonly 
understood activities. Care should be taken that such comparisons remain 
meaningful and do not distract from the primary metrics.

Reporting Energy and Carbon Separately
----

Although carbon emissions are often the headline figure for sustainability 
reporting, energy consumption should also be reported directly.

Energy use is influenced by user choices, including:

* Algorithm selection.
* Software optimisation.
* Parallelisation strategy.
* Resource allocation decisions.
* Job runtime.

Carbon emissions depend both on energy consumption and on factors outside the 
user's control, including:

* Electricity supply contracts.
* Grid carbon intensity.
* Regional electricity generation mix.
* On-site renewable generation.

Reporting both metrics allows users to understand the effects of their own actions 
while also providing visibility of the overall carbon impact.

Identifying Inefficient Usage
----

Operators may wish to identify and report to users patterns of inefficient 
resource utilisation.

Examples may include:

* Running single-threaded applications on many-core nodes.
* Reserving accelerators which are largely idle.
* Jobs with consistently low CPU utilisation.
* Excessive memory reservations that are never used.
* Long-running idle interactive sessions.

Care should be taken to present such information as opportunities for optimisation 
rather than failures. The objective is to improve overall efficiency and reduce 
unnecessary energy consumption.

Self-Service Access to Data
----

Where technically feasible, users should be able to query their own energy and 
carbon usage through dashboards or APIs.

Providing direct access to data can:

* Reduce support overheads.
* Enable users to monitor the impact of code changes.
* Encourage experimentation with optimisation techniques.
* Support sustainability reporting for projects and grants.

Several facilities have found that user engagement increases significantly when 
reporting is available on demand rather than only through periodic reports.


Examples of sustainability reporting systems for research computing include the 
Green Algorithms Dashboard [1] and CodeCarbon [2], which provide users and 
operators with visibility of energy consumption and associated carbon emissions. 
Recent community initiatives such as NetDRIVE have also identified usage metrics, 
emissions tracking and impact dashboards as important components of sustainable 
Digital Research Infrastructure and in due course will report on that.

It should also be noted that some job managers such as slurm can be configured to record 
job energy usage in their accouting databases. This allows users to query the job 
energy usage along side other job statistics using teh slurm tools they are already 
familiar with.


Reporting to Principal Investigators
----

Principal Investigators are often responsible for allocating resources and 
managing project budgets. Project-level sustainability reporting can therefore be 
particularly valuable.

Information that may be useful at project level includes:

* Total energy consumption.
* Total carbon footprint.
* Resource utilisation statistics.
* Trends over time.
* Comparisons between projects.
* Identification of optimisation opportunities.

Such information can support both resource planning and sustainability reporting 
requirements requested by funding bodies.


Recommendations
----

User reporting should be used to inform and empower rather than blame.

Report both energy consumption and carbon emissions as these represent different 
aspects of sustainability and user influence.

Provide regular reporting to users and Principal Investigators where possible, 
supplemented by self-service dashboards or APIs.

The ultimate goal of reporting is not reporting itself, but enabling operational 
changes that reduce energy use, lower carbon emissions and improve the efficiency 
of Digital Research Infrastructure.


References
----


[1] Green Algorithms Dashboard. Lannelongue, L. et al., University of Cambridge.
    https://www.green-algorithms.org/dashboard/

[2] CodeCarbon Project. Available: https://codecarbon.io/


