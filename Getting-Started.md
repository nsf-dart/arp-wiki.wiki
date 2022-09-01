<!-- Notes/Ideas
1. A unified form for account request
2. A form for requesting additional storage  -->

- [1. Getting an Account](#1-getting-an-account)
- [2. Terms and Conditions](#2-terms-and-conditions)
- [3. System Etiquette](#3-system-etiquette)
  - [3.1. Login Nodes](#31-login-nodes)
  - [3.2. Compute Nodes](#32-compute-nodes)
  - [3.3. Condo Nodes](#33-condo-nodes)
  - [3.4. Management Nodes](#34-management-nodes)
  - [3.5. Interactive Jobs](#35-interactive-jobs)
  - [3.6. Estimating Needed Resources](#36-estimating-needed-resources)
  - [3.7. Storage Management](#37-storage-management)
    - [3.7.1. Where are these storage locations found?](#371-where-are-these-storage-locations-found)
    - [3.7.2. Storage FAQs](#372-storage-faqs)
    - [3.7.3. Storage Best Practices](#373-storage-best-practices)
      - [3.7.3.1. Sensitive Data, PI/PII1, ePHI/PHI2, HIPAA3, and FERPA4](#3731-sensitive-data-pipii1-ephiphi2-hipaa3-and-ferpa4)
      - [3.7.3.2. When to use each type of storage?](#3732-when-to-use-each-type-of-storage)
      - [3.7.3.3. HPC Users Pro-Tip for Storage](#3733-hpc-users-pro-tip-for-storage)
- [4. Glossary / Terminology](#4-glossary--terminology)


# 1. Getting an Account
The Arkansas Research Platform is primarily comprised of two computing resources in the State of Arkansas, Grace and Pinnacle. Both are shared resources and are for the most part 'self-service' resources.

* Before requesting an account review all terms and conditions. By submitting a request for an account you are acknowledging that you have reviewed and agree to abide by all terms and conditions.

* Users may request an account on either resource, or both, using the information below.


| Resource       | User type                                              |                                                                                                How to request |
| -------------- | :----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------: |
| Grace (UAMS)   | All users                                              |                                                          e-mail [hpcadmin@uams.edu](mailto:hpcadmin@uams.edu) |
| Pinnacle (UAF) | Other Non-UofA Academic and Research Users<sup>2</sup> | submit an [External Account Request Form](http://hpc.uark.edu/hpc-support/user-account-requests/external.php) |
| Pinnacle (UAF) | UofA Fayetteville Users<sup>1</sup>                    | submit an [Internal Account Request Form](http://hpc.uark.edu/hpc-support/user-account-requests/internal.php) |



<sup>1</sup>  UofA Fayetteville Users: 
* To use the Internal Account Request Form, you must have an active UofA identity/email address. 
* Students, staff, and affiliates (including academic and non-academic) should include the name and email of a current faculty member (e.g. Instructor, Advisor, PI) who will be asked to approve the account request. 
* Faculty should list their own name as approver for their request. 
* Faculty can email a bulk list of names and UofA IDs for class accounts.

<sup>2</sup>  Other Non-UofA Academic and Research Users:
* The External Account Request Form is for those without an active UofA identity/email address. 
* All requests should include the name and email of a current faculty member (e.g. Instructor, Advisor, PI) who will be asked to approve the account request. 
* For those participating in a statewide consortium, DART, CASE, and ASSET III account requests, please note the project with which you are associated. This information is required for NSF reporting. 

***

# 2. Terms and Conditions


The resources provided through the Arkansas Research Platform are governed by the Institution's Code of Computing Practices. By requesting an account you are agreeing to abide by these policies. 

| Resource       | Link to Code of Computing Practices                                                                                                          |
| -------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| Grace (UAMS)   | Need a link                                                                                                                                  |
| Pinnacle (UAF) | [Fayetteville Policy and Procedures 900.0 Code of Computing Practices](https://vcfa.uark.edu/fayetteville-policies-procedures/uits/9000.php) |

You **MUST** use resources in an acceptable manner that:

* Is ethical and legal
* Reflects academic honesty
* Shows restraint in use of shared resources
* Respects intellectual property and data ownership
* Complies with security mechanisms
* Respects personal privacy
* Does not harass or threaten 

By accepting use privileges, you **AGREE** to:

* Use authorized resources only, for authorized purposes only
* Use an approved means of identifying your work
* Use legally licensed software, in compliance with agreements
* Use shared resources judiciously

Furthermore, you **AGREE NOT** to:

* Attempt unauthorized access to systems
* Interfere with others' use of resources
* Use resources or accounts for personal financial gain
* Undermine restrictions, such as quotas and access
* Attempt to circumvent security in any way
* Provide access to unauthorized persons
* Disclose confidential data
* Create or otherwise knowingly run or distribute a computer virus or other destructive program
* Overload or waste resources, thereby affecting normal operations
* Violate copyright, trademark, or patent laws or licensing agreements by use or distribution
* Harass or threaten another person with obscene language or any actions using computing resources
* Engage in spamming or sending chain email
* Forge communications to appear as if they came from another (spoofing)
* Publish web pages that are in violation of the Code
* Engage in any other activity that is in violation of the full Code of Computing Practices

***

# 3. System Etiquette

The Arkansas Research Platform is a shared resource, and for the most part, a 'self-service' resource.  In order to be fair to all users, we have set the following rules.  Ignorance of the rules is not an acceptable excuse for bad behavior.

## 3.1. Login Nodes
The login nodes are not meant for computation. Computationally intensive programs should be run as jobs using the queueing system. 
  - Users caught running computationally extensive programs (including containers) on the login nodes without permission from the system administrators may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.
  - The system administrators may kill computationally intensive programs running on the login nodes without warning to insure that other users are not adversely affected by the computationally intensive program. 
  - Compiling programs is allowed, if you have no facilities on your personal computer for compiling programs.

## 3.2. Compute Nodes 
Users may not directly login (e.g. use ssh) into any of the computational nodes, unless the user has an active job running on that node.
  - Users caught logging into computational nodes that are not running an active job may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.
  - Users may **only** login to compute nodes if you have a non-interactive job running on a particular computational node, you may ssh into that node to check that job's status, nothing else.

## 3.3. Condo Nodes
Condo computing is a shared resource model where researchers purchase nodes (referred to as "condos") that are shared by the participants who have funded the purchase of those nodes. 
  - Users who are members of the research groups who have participated in the condo purchase plan and “own” resources that are integrated into the Grace and/or Pinnacle systems should fully utilize those systems **BEFORE** assigning jobs to the general purpose queues. 
  - Users who are _not_ members of the research groups who have participated in the condo purchase plan may not login or submit jobs to condo nodes. Users caught doing so may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.

## 3.4. Management Nodes
Users may not log into any of the management nodes by any means for any purpose without permission from a system administrator. 
  - Users caught doing so may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.

## 3.5. Interactive Jobs
If you need an interactive shell or similar on a computational node, please run an interactive job. Interactive jobs include, for example, manually typing in shell commands. 
  - Launching a non-interactive job to do interactive work is strongly discouraged. If you feel that you have an exception, please contact the system administrator prior to running the job. 
  - Both Grace and Pinnacle offer access through Open OnDemand. Open OnDemand has a number of options for graphical interactive jobs, such as Jupyter Lab/Notebook, R Studio Server, or a Linux desktop. 

## 3.6. Estimating Needed Resources
Users shall accurately estimate the resources needed for a job, such as number of cores, amount of memory per core, wall clock time needed to run the job, etc.
  - Failure to accurately estimate these resource requests, especially underestimating them, could lead to problems both for you and others in running jobs. Jobs that are exceeding their requested resources can be immediately terminated by the system administrators, to avoid damaging the system.
  - Inaccuracies in resource requests also can lead to inefficiencies in the scheduler, which potentially impacts everyone.
  - Users who consistently overestimate resource requests by reserving large blocks of resources with a job, but then do not use them may have their privileges temporarily suspended and/or may have the priorities of all of their jobs lowered.
  - Flagrant violators, particularly users who 'camp' on an interactive job (e.g. Jupyter Lab or Notebook) without actively using it may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.

## 3.7. Storage Management
| Resource           | Storage Amount | Storage Time Allowed |
| ------------------ | :------------- | -------------------: |
| **Grace (UAMS)**   |                |                      |
| **Pinnacle (UAF)** |                |                      |
| - `/local-scratch` | any            |           <= 14 days |
| - `/local-scratch` | any            |           <= 14 days |
| - `/scratch`       | any            |           <= 14 days |
| - `/scratch`       | any            |           <= 14 days |
| - `/storage/home`  | <=10TB         |           Indefinite |
| - `/storage/home`  | <=1TB          |           Indefinite |
| - `/storage`       | any            |          <= 4 months |
| - `/storage`       | any            |          <= 4 months |
| - `/tmp`           | any            |           <= 14 days |
| - `/tmp`           | any            |           <= 14 days |


### 3.7.1. Where are these storage locations found?
  - `/scratch` refers to storage that is shared across all the nodes; intended to support large inputs/outputs directly required to process, or resulting from, computational jobs
  - `/local-scratch` refers to storage on an individual compute node; this storage is __not__ shared across all nodes
  - `/tmp` aka local tmp; refers to storage on an individual compute node
  - `/storage` refers to the shared area of library files, such as package installs that are made avaialble to all users
  - `/storage/home` refers to indivudal or group storage (aka "home directory") that resides in a location shared across all the nodes, including the login node


### 3.7.2. Storage FAQs
The Grace and Pinnacle storage systems (e.g. `/home`, `/scratch`, `/storage`) are not an appropriate place to archive or permanently store data or programs. These storage systems are not backed up.
  - Data or programs that are not in routine use by running jobs should be offloaded by the user to other storage, such as ROSS (the Research Object Storage System), Network-attached Storage (NAS), a user's own workstation, lab or departmental storage, or even to cloud storage, such as Box.
  - Keep in mind that the storage systems, though highly redundant and quite reliable, are not backed up. The system administrators take no responsibility for any data loss that takes place on these storage systems. It is the responsibility of the user to backup their data.
  - System administrators reserve the right to remove data in any directory on the Grace and Pinnacle storage systems that has not be accessed for 4 months or more (14 days if in /scratch, /local-scratch or /tmp). Data or programs that are stored in the user or group home directory are exempt from this rule and may be kept indefinitely. If data or program storage in a user or group home directory exceeds the storage limits specified in the above table; the user (or group) will be asked to bring storage back into compliance by a system administrator; If the user (or group) fails to bring storage back into compliance after the request from the system administrators, data that has not been accessed for 4 months or more will be removed from the user or group home directory.
  - Requests for additional space or longer storage duration should be directed to the system administrators as soon as the need is identified. To request additional storage or permission to store data. Approval must be received before exceeding storage or time limits.
  - Anyone found to be circumventing, or attempting to circumvent, storage management policies may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator. Some examples include: creating bogus accounts, projects, or groups to extend storage limits; and/or by running scripts that 'touch' files to give them the appearance of being used.


### 3.7.3. Storage Best Practices
#### 3.7.3.1. Sensitive Data, PI/PII<sup>1</sup>, ePHI/PHI<sup>2</sup>, HIPAA<sup>3</sup>, and FERPA<sup>4</sup> 
- You should never put sensitive information, such as fully identified patient records, onto Grace or any of her storage systems. These systems are not considered HIPAA or FERPA repositories.
- You should never attempt to access sensitive data on the Grace or Pinnacle networks. Such activity would be reported, and could result in disciplinary actions. If you attempt unauthorized access to data protected by HIPAA or FERPA regulations, you may be subject to criminal charges.
- You agree to maintain the confidentiality of any information that you may encounter that does not belong to you. If the data is not yours, you may not disclose it to anyone without permission.

<sup>1</sup> Personal Information (PI); Personally Identifiable Information (PII)
<sup>2</sup> Personal Health Information (PHI); electronic Personal Health Information (ePHI)
<sup>3</sup> Health Insurance Portability and Accountability Act (HIPPA); https://www.hhs.gov/hipaa/index.html
<sup>4</sup> Family Educational Rights and Privacy Act (FERPA); https://studentprivacy.ed.gov/?src=fpco


#### 3.7.3.2. When to use each type of storage?
  - `/scratch` 
    - refers to storage that is shared across all the nodes; intended to support large inputs/outputs directly required to process, or resulting from, computational jobs
    - users may temporarily store data in the /scratch directory
    - data in the `/scratch` directory is not considered permanent, and could be purged of older data at any time
    - do not count on keeping things in `/scratch` for more than 14 days after a job ends
    - it is strongly recommended that users utilize data staging options to move data onto `/scratch` before the job starts, then copy the output data to outside storage after the job completes
    - advantages of using `/scratch` include that it may be faster for long sequential reads and writes due to the large block size and parallelism on the shared storage system
  - `/local-scratch` and `/tmp`
    - refers to storage on an individual compute node; this storage is __not__ shared across all nodes; it is only available to the processes on that specific node
    - each compute job has the option to use local scratch storage - `/tmp` or `/local-scratch` - on each node.  
    - advantages of using `tmp` or `/local-scratch` include that accessing the local scratch storage incurs no network overhead; it can be faster than accessing `/scratch` if a program is doing lots of small, random reads and writes.  
    - be sure to save any data results and/or intermediate results that write to `/local` scratch when the job is completed
  - `/storage` 
    - refers to the shared area of library files, such as package installs, that are made avaialble to all users
    - do not store personal files in this area
  - `/storage/home` 
    - refers to indivudal or group storage (aka "home directory") that resides in a location shared across all the nodes, including the login node 
    - this storage is created for each individual HPC user

#### 3.7.3.3. HPC Users Pro-Tip for Storage
Always stage (move) data into a scratch area (local or shared, as needed) prior to the start of a job; after the job has completed, move (copy) data out of the scratch areas. After results have been moved (or copied) out of the scratch area - clean up any data in the local or shared storage that is no longer being used.

***


# 4. Glossary / Terminology
This list includes some of the frequently used terms that are used in the ARP community. For more terms refer to: https://csrc.nist.gov/glossary or https://hpcc.umd.edu/hpcc/help/glossary.html; though be aware that some terms may have a slightly different meaning for other entities.



| Term                                      | Definition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| :---------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bandwidth                                 | the amount of data that can be moved over a network; measured "per second".                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| big data                                  | HPC oriented to analysis of large data collections.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| bioinformatics                            | HPC used for biological studies, particurly genomics.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| cluster                                   | a group of nodes connected by a network. Depending on budget and need for communication, the network may be inexpensive commodity (Gigabit ethernet) or faster and more expensive (Infiniband or 40Gb or 100Gb Ethernet).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| compute node                              | a cluster node dedicated to scientific computing tasks. Usually controlled by a scheduler program. Usually isolated from the public internet by login nodes. Usually has a high-speed network for running parallel computing and delivering files over the network.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| cpu (aka: socket; core; thread; processor) | Circa 1980, one computer= one node= one CPU= one socket = one core = one processor = usually one thread. Since then computer design has become more complicated. Typical server computers used for HPC have two to eight sockets (usually two) on a mainboard or motherboard. Each socket holds a CPU “central processing unit” chip. Each CPU has 1 to 64 or more cores, each of which can run an independent program. Intel and recent AMD computers also have 1 or more hardware threads or hyperthreads per core, each capable of running an independent program, but which, unlike more cores, do not add any more hardware capability to the system. “Processor” is a little vague and may refer to the CPU chip (usually in a hardware context) or to a core (usually in a software context).                                                                                   |
| data mover node                           | a cluster node connected to the public internet and dedicated to moving data to/from remote computers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| distributed memory and multi-tasking      | In software, a program or group of programs that run on multiple nodes or shared-memory instances and use programs such as MPI to communicate between the nodes. In hardware, a cluster that runs distributed-memory programs. Distributed-memory programs are limited in memory size only by the size of the cluster that runs them, though there may be some useful limit that is smaller.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| gpu                                       | a graphical processing unit, a specialized type of CPU derived from a graphics card. Effectively has hundreds of small cores. For certain tasks (those that can be effectively parallelized), is much faster than a general-purpose CPU. Presently available versions are “co-processors” that must be attached to a PCI bus which is connected to and controlled by a CPU. Also, sometimes, Xeon Phi, a CPU with many small cores which has the software interface of a general purpose CPU, but is used on highly parallel codes like a GPU. Xeon Phi is available either as co-processor or as a CPU. Some would say Xeon Phi is not a GPU since it has no graphics functions.                                                                                                                                                                                                      |
| head or login node                        | a cluster node connected to the public internet and dedicated to logins, editing, moving data, submitting jobs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| hpc                                       | high performance computing. Implies a higher percentage of CPU and memory usage than typical administrative computing, or implies a program too large for, or that takes too long to reasonably run on, a desktop computer. In academia, used for and implies computing for research. Related, HTC, high throughput computing, essentially similar but oriented to processing large data files and/or many separate instances of non-parallel computing.                                                                                                                                                                                                                                                                                                                                                                                                                               |
| hpc scheduler                             | A program that maintains a list of batch jobs to be executed on a cluster, ranks them in some priority order, and executes batch jobs on compute nodes as they become available. It tries to keep the cluster from being overloaded or idle. Also the OS scheduler, a part of the kernel that runs on a shared-memory node and allows competing user programs access to CPU time, and the IO scheduler, another part of the kernel that orders multiple disk accesses for a node.                                                                                                                                                                                                                                                                                                                                                                                                      |
| i/o node                                  | a cluster node dedicated to delivering networked file systems to a cluster.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| latency                                   | delay, or the time it takes to access a minimal message over a given network. Used to characterize networks in combination with bandwidth. In HPC varies from one processor clock in cache memory to about 10 ms for a spinning disk drive.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| memory hierarchy                          | A design element used to make fast computers affordable. Memory is arranged in levels with very small and very fast and very expensive levels close to the CPU, and each succeeding level is made larger and slower. Modern computers generally have registers (very fast and of KB size), L1 to L3 or L4 cache of MB size, and main memory of GB size, or “memory” if unspecified. The operating system automatically handles staging data from main memory through the cache and registers, unless the programmer uses assembly language to control that staging. This process makes sequential access to main memory relatively fast, as large blocks of memory can be staged through the cache while computing is ongoing, but random access to main memory is relatively slow, as the processor can idle for around 200 cycles while waiting for a single element of main memory. |
| mpi                                       | message passing interface, software standard used for most programs that use distributed memory. MPI was originally designed as multi-tasking over networks on separate computers. Current implemetnations call lower-level functions, either networking or shared memory, so it may be used transparently over either distributed or shared memory without changing the user interface. On a cluster that means it can run transparently either on one node or multiple nodes. MPI has multiple implementations (OpenMPI (not to be confused with OpenMP), MVAPICH, several commercial) that must be used consistently to both compile and run an MPI program. Each MPI task is a separate program which can be single-threaded or further multi-threaded using a threading system such as Posix threads or OpenMP.                                                                   |
| node                                      | a single computer in a box, functionally similar to a desktop computer but typically more powerful and packaged for rackmount in a datacenter. Usually two or four CPU sockets vs. one socket for a desktop. Implies shared memory for the programs running on the node.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| nvme                                      | A type of SSD with the currently fastest available interface for a disk drive that connects directly to the computer's PCI bus instead of emulating a disk drive.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| parallel program                          | A program that is either multi-tasked (like MPI) or multi-threaded (like OpenMP) or both, in order to effectively use more cores and more nodes and get more computing done. May be either shared-memory or distributed-memory. Opposite, a serial program. “parallel” usually implies that the multiple threads or tasks are significantly communicating with each other to subdivide some larger task. HTC implies the that multiple tasks are independent.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| parallel scaling                          | The efficiency of a parallel program, usually defined as the parallel speedup of the program divided by the number of cores occupied. Speedup is defined as the serial run time divided by the parallel run time. Usually parallel computing introduces overhead, and scaling is less than 1 or 100%. Rarely, running on multiple CPUs can make each task fit within the memory cache of each CPU, avoiding waiting for main memory access, and scaling can exceed 1. In most cases, scaling starts at 1 at 1 core (by definition) and decreases as more cores are added, until some point is reached at which adding more cores adds overhead and makes the program slower.                                                                                                                                                                                                           |
| scratch file system                       | A temporary file system, designed for speed rather than reliability, and the first tier in the storage hierarchy. Usually composed of low-latency faster disks, usually NVMe or SSD.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| shared memory and multi-threading         | In software, a program that runs multiple tasks or software threads, each of which sees the same available memory available from the operating system, and shares that memory using one of the multiple shared memory/multi-threading communication methods (OpenMP, pthreads or POSIX threads, POSIX shm, MPI over shared memory, etc.). Shared memory programs cannot run across multiple nodes. In hardware, usually a node or a single computer system that supports shared memory access across its memory. Implies a limit (a little less than the amount of memory in the node) to the memory size of the running program.                                                                                                                                                                                                                                                      |
| single-threaded                           | A software program that cannot take advantage of multi-threading because it was written without multi-threading support, or because of dependencies between threads, is not capable of being multi-threaded. Essentially can use only one core on one node regardless of the number of cores available, but multi-tasking can make the other cores usable. Also multiple separate single-threaded programs can be run on a single node on multiple cores in an HTC fashion if sufficient memory is available.                                                                                                                                                                                                                                                                                                                                                                          |
| ssd                                       | Solid state disk, memory chips packaged with an interface that interfaces to the computer as a disk drive. Faster than rotating disk drives and still more expensive, though decreasing in price over time.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| storage hierarchy                         | By analogy with memory hierarchy, the practice of using multiple disk storage systems with an HPC system. Each tier of storage is larger and slower than the preceding tier. The first “scratch” tier is relatively small and fast for a disk, usually composed of SSD, and does most direct data movement to the compute nodes. The last tier may be tape or large and inexpensive disk drives and holds longer term and larger files. Latency is the main difference between tiers. There are few automated systems to move data between storage tiers, so it usually hs to be done by the user.                                                                                                                                                                                                                                                                                     |
| supercomputer                             | a large and powerful cluster, or rarely, shared memory computer. Exact definition uncertain, although in the top 500 or top 10 systems of https://www.top500.org are sometimes used.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| virtual machine (VM)                      | a program running on a node that emulates a computer and connects the host computer's resources to the emulated computer. The VM runs an operating system, which runs user programs, like a physical computer. Useful for programs that do not consume a lot of CPU time, and also useful to keep user programs from exceeding memory limits, and providing a way to save the state of a user program. A single powerful computer can run a number of VMs. Also container as in Docker, a form of VM that is smaller and less isolated from the host computer than is a full VM.                                                                                                                                                                                                                                                                                                       |
