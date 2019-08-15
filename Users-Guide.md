# VMCondor Users' Guide

VMCondor allows users to submit HTCondor batch jobs to a common pool of 
virtual machines managed by Vcycle/OpenStack or Vac at multiple
[IRIS](https://www.iris.ac.uk/) sites. This guide explains how to set up 
a client machine so you can submit jobs into the pool.

Please email vmcondor@iris.ac.uk for further clarifications or in case of
problems.

## Installation with Docker 

If you have Docker running on your client machine, you can use the 
irisacuk/iris-vmcondor image in Docker Hub to get started with a couple 
of commands.

When creating a container from the image, it is recommended that you
mount a directory from your $HOME directory on the host as /home/user
within the container. This can contain the files you write. This should
make it easier to move to newer versions of the image whilst retaining
your own files.

On Linux or macOS, a command like this may be used to create and enter
an iris-vmcondor Docker container as a non-privileged user:

```
mkdir -p $HOME/iris-vmcondor-home
docker run \
  --volume $HOME/iris-vmcondor-home:/home/user \
  --tty --interactive irisacuk/iris-vmcondor:latest
```

## Installation from package repositories

The vmcondor_\* commands use the HTCondor, cURL, and OpenSSL commands. 
No daemons need to be started or configuration files edited.

If you are using a package-based Linux distribution like CentOS or Debian,
you should be able to install the openssl and curl packages if not already 
present. For example on CentOS:

``` 
yum -y install openssl curl
``` 

To install HTCondor, please see [their page for 
instructions](https://research.cs.wisc.edu/htcondor/instructions/), and 
install the package (RPM etc) of the current stable version.
  
You can ignore HTCondor's instructions about editing files in 
/etc/condor or starting daemons. Just ensure that you can run the 
`condor_version` command.

Finally, you must download the vmcondor_setup script from 
https://downloads.iris.ac.uk/vmcondor/latest/vmcondor_setup
with curl, wget or a web browser and install it in a directory on your
$PATH. For example:

```
mkdir -p $HOME/bin
mv vmcondor_setup $HOME/bin/vmcondor_setup
chmod +x $HOME/bin/vmcondor_setup
```

## Installing HTCondor from a tar file

You may be in a situation where OpenSSL and cURL are installed on your
Linux machine but not 
HTCondor and you can't do a system installation of HTCondor yourself. In 
this case, download the stripped tar.gz file for the stable version of 
HTCondor from [their 
site](https://research.cs.wisc.edu/htcondor/downloads/).

Unpack the tar.gz file in your $HOME directory and add the bin 
subdirectory of the `condor-*.*.*-*-stripped` directory to your $PATH. You can 
then execute condor commands like `condor_version`.

Double check that the commands 

```
condor_version
openssl version
curl --version
```

work, and that $HOME/bin is on your $PATH too.

Finally, you must download the vmcondor_setup script from 
https://downloads.iris.ac.uk/vmcondor/latest/vmcondor_setup
with curl, wget or a web browser and install it in a directory on your
$PATH. For example:

```
mkdir -p $HOME/bin
mv vmcondor_setup $HOME/bin/vmcondor_setup
chmod +x $HOME/bin/vmcondor_setup
```

## Setting up VMCondor access

With vmcondor_setup in $HOME/bin and that directory on your $PATH, 
execute `vmcondor_setup`  This creates additonal symbolic links to 
vmcondor_setup in $HOME/bin which provide you with more commands, 
installs some configuration files in $HOME/.vmcondor, and creates your 
unique VMCondor key in $HOME/.vmcondor/vmcondor.key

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

