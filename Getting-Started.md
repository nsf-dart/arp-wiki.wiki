
# 1. Getting an Account


The Arkansas Research Platform is primarily comprised of two computing resources in the State of Arkansas, Grace and Pinnacle. Both are shared resources and are for the most part 'self-service' resources.

* Before requesting an account review all terms and conditions. By submitting a request for an account you are acknowledging that you have reviewed and agree to abide by all terms and conditions.

* Users may request an account on either resource, or both, using the information below.


| Resource      | User type                       | How to request  |
| --------------------|:------------------------------- | ---------------:|
| Grace (UAMS)        | All users                       | e-mail [hpcadmin@uams.edu](mailto:hpcadmin@uams.edu) |
| Pinnacle (UAF)      | UofA Fayetteville Users<sup>1</sup>         | submit an [Internal Account Request Form](http://hpc.uark.edu/hpc-support/user-account-requests/internal.php)  |
| Pinnacle (UAF)      | Other Non-UofA Academic and Research Users<sup>2</sup>    | submit an [External Account Request Form](http://hpc.uark.edu/hpc-support/user-account-requests/external.php) |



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

| Resource      | Link to Code of Computing Practices|
| --------------------|:------------------------------- |
| Grace (UAMS)        | Need a link                | 
| Pinnacle (UAF)      | [Fayetteville Policy and Procedures 900.0 Code of Computing Practices](https://vcfa.uark.edu/fayetteville-policies-procedures/uits/9000.php)| 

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

## 3.1 Login Nodes
The login nodes are not meant for computation. Computationally intensive programs should be run as jobs using the queueing system. 
  - Users caught running computationally extensive programs (including containers) on the login nodes without permission from the system administrators may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.
  - The system administrators may kill computationally intensive programs running on the login nodes without warning to insure that other users are not adversely affected by the computationally intensive program. 
  - Compiling programs is allowed, if you have no facilities on your personal computer for compiling programs.

## 3.2 Compute Nodes 
Users may not directly login (e.g. use ssh) into any of the computational nodes, unless the user has an active job running on that node.
  - Users caught logging into computational nodes that are not running an active job may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.
  - Users may **only** login to compute nodes if you have a non-interactive job running on a particular computational node, you may ssh into that node to check that job's status, nothing else.

## 3.3 Condo Nodes
Condo computing is a shared resource model where researchers purchase nodes (referred to as "condos") that are shared by the participants who have funded the purchase of those nodes. 
  - Users who are members of the research groups who have participated in the condo purchase plan and “own” resources that are integrated into the Grace and/or Pinnacle systems should fully utilize those systems **BEFORE** assigning jobs to the general purpose queues. 
  - Users who are _not_ members of the research groups who have participated in the condo purchase plan may not login or submit jobs to condo nodes. Users caught doing so may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.

## 3.4 Management Nodes
Users may not log into any of the management nodes by any means for any purpose without permission from a system administrator. 
  - Users caught doing so may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.

## 3.5 Interactive Jobs
If you need an interactive shell or similar on a computational node, please run an interactive job. Interactive jobs include, for example, manually typing in shell commands. 
  - Launching a non-interactive job to do interactive work is strongly discouraged. If you feel that you have an exception, please contact the system administrator prior to running the job. 
  - Both Grace and Pinnacle offer access through Open OnDemand. Open OnDemand has a number of options for graphical interactive jobs, such as Jupyter Lab/Notebook, R Studio Server, or a Linux desktop. 

## 3.6 Estimating Needed Resources
Users shall accurately estimate the resources needed for a job, such as number of cores, amount of memory per core, wall clock time needed to run the job, etc.
  - Failure to accurately estimate these resource requests, especially underestimating them, could lead to problems both for you and others in running jobs. Jobs that are exceeding their requested resources can be immediately terminated by the system administrators, to avoid damaging the system.
  - Inaccuracies in resource requests also can lead to inefficiencies in the scheduler, which potentially impacts everyone.
  - Users who consistently overestimate resource requests by reserving large blocks of resources with a job, but then do not use them may have their privileges temporarily suspended and/or may have the priorities of all of their jobs lowered.
  - Flagrant violators, particularly users who 'camp' on an interactive job (e.g. Jupyter Lab or Notebook) without actively using it may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator.

## 3.7 Storage Management
| Resource            | Storage Amount | Storage Time Allowed |
| --------------------|:---------------|---------:|
| Grace (UAMS)        |             |             |
|   - /local-scratch  |     any     |  <= 14 days |
|   - /scratch        |     any     |  <= 14 days |
|   - /storage        |     any     |  <= 4 months|
|   - /storage/home   |   <=1TB     |  Indefinite |
|   - /tmp            |     any     |  <= 14 days | 
| Pinnacle (UAF)      |             |             |
|   - /local-scratch  |     any     |  <= 14 days |
|   - /scratch        |     any     |  <= 14 days |
|   - /storage        |     any     |  <= 4 months|
|   - /storage/home   |   <=10TB    |  Indefinite |
|   - /tmp            |     any     |  <= 14 days | 

The Grace and Pinnacle storage systems (e.g. /home, /scratch, /storage) are not an appropriate place to archive or permanently store data or programs. These storage systems are not backed up.
  - Data or programs that are not in routine use by running jobs should be offloaded by the user to other storage, such as ROSS (the Research Object Storage System), Network-attached Storage (NAS), a user's own workstation, lab or departmental storage, or even to cloud storage, such as Box.
  - Keep in mind that the storage systems, though highly redundant and quite reliable, are not backed up. The system administrators take no responsibility for any data loss that takes place on these storage systems. It is the responsibility of the user to backup their data.
  - System administrators reserve the right to remove data in any directory on the Grace and Pinnacle storage systems that has not be accessed for 4 months or more (14 days if in /scratch, /local-scratch or /tmp). Data or programs that total less than or equal to 1 TB that are stored in the user's or group's home directory are exempt from this rule and may be kept indefinitely. If data or program storage in a user or group home directory exceeds 1 TB the user (or group) will be asked to bring storage back into compliance (<= 1TB total stored data or programs); If the user (or group) fails to bring storage back into compliance after the request from the system administrators, data that has not been accessed for 4 months or more will be removed from the user or group home directory.
  - Requests for additional space or longer storage duration should be directed to the system administrators as soon as the need is identified. To request additional storage or permission to store data. Approval must be received before exceeding storage or time limits.
  - Anyone found to be circumventing, or attempting to circumvent, storage management policies may have their privileges temporarily suspended. Privileges will be re-instated after reviewing procedure with the system administrator. Some examples include: creating bogus accounts, projects, or groups to extend storage limits; and/or by running scripts that 'touch' files to give them the appearance of being used.

## 3.8 
