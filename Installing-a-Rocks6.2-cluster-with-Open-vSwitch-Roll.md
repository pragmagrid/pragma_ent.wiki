# Installation
## Installing a Rocks 6.2 cluster
Install your Rocks 6.2 cluster. Currently, Open vSwitch Roll is only available on Rocks 6.2.
For the installation of the Rocks 6.2, see the document of Rocks: http://central6.rocksclusters.org/roll-documentation/base/6.2/

KVM Roll is recommended to be installed to host virtual machines to be connected to ENT.

## Build Open vSwitch Roll
Login the physical frontend of Rocks6.2 cluster as a root, and follow the following command lines to build the Open vSwitch Roll.

    mkdir /export/home/repositories
    cd /export/home/repositories
    git clone https://github.com/rocksclusters/openvswitch.git
    cd openvswitch 
    make roll

These commands will create Open vSwitch Roll, openvswitch-2.3.1-0.x86_64.disk1.iso.

## Installing Open vSwitch Roll
Install the Open vSwitch Roll by the following commands.

    rocks add roll openvswitch-2.3.1-0.x86_64.disk1.iso
    rocks enable roll openvswitch
    cd /export/rocks/install
    rocks create distro

Modify /export/rocks/install/rocks-dist/x86_64/build/graphs/default/openvswitch.xml. The edge tag must be closed. This is a bug on Open vSwitch Roll. This will be fixed soon.

Before:

    <edge from="base" to="openvswitch" cond="openvswitch">

After:

    <edge from="base" to="openvswitch" cond="openvswitch" />


Confirm the output of the following command.

    rocks run roll openvswitch

If the output of the above command is fine, run the following command.

    rocks run roll openvswitch | sh

Install openvswitch rpms

    cd /export/home/repositories/openvswitch/RPMS/x86_64
    rpm -ivh kmod-openvswitch-2.3.1-1.el6.x86_64.rpm openvswitch-2.3.1-1.x86_64.rpm openvswitch-command-plugins-1-3.x86_64.rpm

## Updating Base Roll to support Open vSwitch Roll

To support Open vSwitch Roll, Base Roll needs to be updated.

    cd /export/home/repositories
    git clone https://github.com/rocksclusters/base.git
    cd base
    git checkout rocks-6.2-ovs
    cd src/rocks-pylib
    make rpm
    yum update ../../RPMS/noarch/rocks-pylib-6.2-2.noarch.rpm

## Reinstalling worker nodes
Repeat the following command for each worker node.

    rocks set host boot vm-container-0-0 action=install
    ssh vm-container-0-0 "shutdown -r now" 
 
# Configuration

# 