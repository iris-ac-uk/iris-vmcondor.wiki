# VMCondor Users' Guide

VMCondor allows users to submit HTCondor batch jobs to a common pool of 
virtual machines managed by Vcycle/OpenStack or Vac at multiple
[IRIS](https://www.iris.ac.uk/) sites. This guide explains how to set up 
a client machine so you can submit jobs into the pool.

Please email vmcondor@iris.ac.uk for further clarifications or in case of
problems.

## Installation for users

Please see the [Install Guide](Install-Guide) for recipes for
installing the VMCondor client with Docker, RPM, or tar files.

## Setting up VMCondor access

Running the vmcondor_setup command installs some configuration files
in $HOME/.vmcondor, and creates your unique VMCondor key in 
$HOME/.vmcondor/vmcondor.key

During this process your VMCondor username is shown and you can display
it again at any time with `vmcondor_version` (along with the versions
of VMCondor and HTCondor which are installed.)

To activate your account, send an email to vmcondor@iris.ac.uk stating

- your VMCondor username
- your preferred name
- your home institute
- your IRIS user community

within 7 days of running vmcondor_setup.

## Submitting jobs

Once you receive a notification that your VMCondor account has been
approved, you can try out the system with the following example.

Create example.sub like this:

```
Executable              = example.sh
#Input			= example.stdin
Output                  = example.stdout
Error                   = example.stderr
+Owner                  = undefined
Notification            = never
When_To_Transfer_Output = on_exit
Queue
```

And create example.sh like this:

```
#!/bin/sh
date
printenv
```

Then you can run the job, check its status and then retrieve its output
once it reaches state C ("Completed") with:

```
vmcondor_submit example.sub
 Submitting job(s).
 1 job(s) submitted to cluster 66.

vmcondor_q -nobatch
 -- Schedd: vmcondor@vmcondor.iris.ac.uk : <195.194.108.226:9618?... 
  ID      OWNER            SUBMITTED     RUN_TIME ST PRI SIZE CMD
   66.0   user0026        8/11 23:37   0+00:00:01 C  0    0.0 example.sh
 Total for query: 1 jobs; 1 completed, 0 removed, 0 idle, 0 running, 0 held

vmcondor_transfer_data 66
 Fetching data files...

cat example.stdout
 USER=cndrusr1
 TEMP=/scratch/condor/dir_6031
 ...
 ...
```

## VMCondor sites

Jobs submitted to VMCondor can run at any of the sites contributing to the
pool of VMs. Sites are identified using GOCDB-style names, which are also
used by the APEL accounting. (Please see the [Sites' Guide](Sites-Guide) for
details of adding capacity from your site to the pool.)

To get a list of site names use the vmcondor_sitenames command:

```
vmcondor_sitenames 
 CERN-PROD
 UK-CAMBRIDGE
 UKI-NORTHGRID-MAN-HEP
```

You can target a job to a particular site if, for example, it is
significantly closer to data files the job downloads. To do this, add
a +Requirements line. In this example, we send a job to Manchester:

```
cat example-MAN.sub
 +Requirements           = TARGET.VMCondorSite == "UKI-NORTHGRID-MAN-HEP"
 Executable              = example.sh
 #Input	                 = example.stdin
 Output                  = example.MAN.stdout
 Error                   = example.MAN.stderr
 +Owner                  = undefined
 Notification            = never
 When_To_Transfer_Output = on_exit
 Queue

vmcondor_submit example-MAN.sub
 Submitting job(s).
 1 job(s) submitted to cluster 100.

vmcondor_q -nobatch
 -- Schedd: vmcondor@vmcondor.iris.ac.uk : <195.194.108.226:9618?... @ 08/18/19 08:25:42
  ID      OWNER            SUBMITTED     RUN_TIME ST PRI SIZE CMD
 ...
   99.0   user0042        8/18 08:03   0+00:00:03 C  0    0.0 example.sh
  100.0   user0042        8/18 08:19   0+00:00:11 C  0    0.0 example.sh

 Total for query: 17 jobs; 17 completed, 0 removed, 0 idle, 0 running, 0 held, 0 suspended              

vmcondor_transfer_data 100
 Fetching data files...

cat example.MAN.stdout 
 Sun Aug 18 09:25:27 BST 2019
 HOSTNAME=wn5916190-00.blackett.manchester.ac.uk
 ...

```
