# intro
Pvfree serves 3 purposes:

1. ReST API for [NREL SAM CEC libraries](https://github.com/NREL/SAM/tree/patch/deploy/libraries) in a format ready for [pvlib](https://pvlib-python.readthedocs.io/en/stable/)
2. human readable, searchable, & sortable tables of CEC libraries
3. A pvlib PV tutorial & demo to step software & researchers developers through  energy model chain, including a demo pvlib API

For more info check out this [slideshow](https://pvpmc.sandia.gov/app/uploads/sites/243/2022/10/PVFree.pdf) at [PVPMC 2019](https://pvpmc.sandia.gov/workshops-and-pubs/workshops/2019-pvpmc-abq/).

# motivation
One of my tasks at SunPower was keeping out module & inverter database current with the latest CEC files, but they were frequently mis-formatted, with duplicates or missing data. I wondered what if this data was already in a database that could enforce structure that could be queried for components even if they’re listed with similar but slightly different names.