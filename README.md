### Hardware partitioning between 5G Vs 6G run on real deployment

Hardware partitioning between 5G and 6G splits physical compute and radio resources across shared baseband and radio units.

When deploying Multi-RAT Spectrum Sharing (MRSS) on 6G-capable RAN hardware at site, __hardware partitioning__ between 5G and 
6G splits physical compute and radio resources across shared baseband and radio units. Instead of requiring separate physical 
networks, modern RAN architectures partition resources dynamically across three primary layers.

The anchor __MRSS Arbitrator__ which can split radio resources between 5G and 6G which sits in 6G RAN SW.

multi-vendor split.

What is architectural trade-off here, 6G Hardware vs. Legacy 5G Hardware?

* DU/Baseband partitioning: Running MRSS on new 6G-ready baseband hardware means a single high-capacity compute pool handles both 5G New Radio (NR) and 6G signal processing simultaneously. Today, cloud RAN solution is capable of running both 5G SA and MRSS. 

* Radio Unit (RU) & RF Front-End Sharing: When MRSS runs on new 6G-capable Radio Units (such as FR1 or upper mid-band FR3 hardware), the physical transceiver chain is shared across both radio access technologies.

