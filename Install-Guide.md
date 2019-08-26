# VMCondor Users' Installation Guide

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

On Linux or macOS, commands like this may be used to create and enter
an iris-vmcondor Docker container as a non-privileged user:

```
mkdir -p $HOME/iris-vmcondor-home
docker create --name vmcondor \
  --volume $HOME/iris-vmcondor-home:/home/user \
  --tty --interactive irisacuk/iris-vmcondor:latest
docker start --attach --interactive vmcondor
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

If you are using CentOS7, you can download and install the 
vmcondor-client RPM from 
https://downloads.iris.ac.uk/vmcondor/latest/CentOS7-RPMS/ 
(browser-recognised HTTPS certificate)
or
https://repo.iris.ac.uk/vmcondor/latest/CentOS7-RPMS/ 
(UK e-Science CA certificate). Both directories can be
used as yum repositories.

Alternatively, you can download the vmcondor_setup script from 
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

When you run the vmcondor_setup command as described in the 
Users' Guide, the script will create additonal symbolic links to 
in $HOME/bin which provide you with more vmcondor_\* commands.


## Using VMCondor

Please see the [Users Guide](Users-Guide) for explanations and 
examples of using VMCondor to submit jobs to IRIS.

