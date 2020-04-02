# laritOS VM

Download from [here](https://laritos.page.link/amTC) (md5sum: `020d22a894d07839e0b251993fc5e222`)

## What is this VM for?

I have created this machine for those who don't want to go through the process of setting up their own environment for building and running the OS. This VM comes with all the repositories, packages, and tools pre-installed and ready to use. 

## Credentials
<img src="https://media.giphy.com/media/RPwrO4b46mOdy/giphy.gif" align="left" width="200">

```
user: laritos

pass: laritos

```


## Setting up your VM

1. Download VM from [here](https://laritos.page.link/amTC) (md5sum: `020d22a894d07839e0b251993fc5e222`)

1. Install [Virtual Box](https://www.virtualbox.org/wiki/Downloads)

1. Enable the hardware virtualization features in your BIOS (VT-x for Intel processors): `laritOS VM` is a 64bits ubuntu box, virtual box requires hardware virtualization for running 64 bits OSes

1. Extract file with:
   ```
   cd <virtualboxdir>
   tar xvfz laritos-ubuntu-server-18.04.04.tar.gz
   ```

## Updating repositories

:warning: Before doing any work with the OS, make sure you update the repositories to their latest version. To do so run:
   ```
   cd ~/dev/src/
   ./updaterepos.sh
   ```

## laritOS VM features

1. `openssh` service up and running, you can connect to the VM via `ssh laritos@localhost -p 22222`
1. The VM comes with a 'clean state' snapshot, useful when you break things up and want to rollback 
1. No UI support, who needs it?
1. Host/Guest shared folder under `/home/laritos/shared`
1. Guest additions installed
