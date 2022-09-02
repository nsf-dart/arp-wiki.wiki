The University of Arkansas, Fayetteville (UAF) and the University of Arkansas for Medical Sciences (UAMS) have signed a Memorandum of Understanding (MOU) forming the Arkansas Research Computing Collaborative (ARCC), also known as the Arkansas Research Platform (ARP), in order to share, enhance, and manage existing and future high performance and cloud computing resources and associated mass storage capabilities.

# Comparison of Clusters
The following table approximates a comparison of the two primary HPC resources available through the ARP

| Cluster Name | # of Compute Nodes | # of Cores per Node | Memory per Node (Gb) | # of Nodes with GPUs | 
|:-------------|:------------------:|:--------------:|:------------:|:--------------------:|
Grace (UAMS) | 96 Xeon | 28 | 128 | - |
Grace (UAMS) | 96 Xeon Phi  | 64 | 384 x 80 cores; 192 x 16 cores | - |
Grace (UAMS) | 4 Xeon  | 24 | 128 | 4 x 2 Nvidia GPUs |
Pinnacle (UAF) | 248 varies | varies | varies | - |
Pinnacle (UAF) | 100 dual Xeon | 32 | 192 | 22 x 1 Nvidia GPUs |
Pinnacle (UAF) | 50 dual AMD | 64 | 1024 | 50 x 70 Nvidia GPUs


# Grace at UAMS
The primary system at UAMS is named Grace, after Rear Admiral Grace Hopper, a pioneer in computer science. Grace is supported by 7 management/login/storage interface nodes. All components are interconnected via 100Gbps Omnipath interconnects and are attached to internal storage and the Internet (both commercial and I2) with redundant 10Gbps Ethernet interfaces. Intermediate storage is provided by a 1PB NAS and long term/backup storage is provided by a 4.2 PB object storage system (Dell/EMC ECS appliance). 

# Pinnacle at UAF
The primary system at UAF is named Pinnacle, after "Pinnacle Mountain" in central Arkansas. Pinnacle is supposted by ~35 management/login/storage interface nodes, including 14 VM ssh login nodes. All components are interconnected via 100Gbps Infiniband interconnects for multi-node computing and are attached to external storage and the Internet.