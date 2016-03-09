## Setup a standalone Linux server with Open vSwitch and GRE tunneling link
### Environment
A standalone Linux server can join the ENT environment using Open vSwtich and GRE tunneling links. The standalone server needs at least one public network interface. VMs on this server should have two interfaces, one for management and the other for ENT data plane. The interfaces for ENT data plane can be connected ENT backbone through Open vSwitch and GRE links.
![Standalone environment for ENT ](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/Standalone-ENT-env.png)

### Installing Open vSwitch on CentOS 6.7
Install prerequisites:

    # yum install gcc make python-devel openssl-devel kernel-devel graphviz \
       kernel-debug-devel autoconf automake rpm-build redhat-rpm-config \
       libtool python-six

If you do not have a directory, "${HOME}/rpmbuild/SOURCES", create the directory.

    $ mkdir -p ${HOME}/rpmbuild/SOURCES

Download source code using git:

    $ git clone https://github.com/openvswitch/ovs.git

In this document, we use source code of branch-2.4 as of March 8, 2016 (Commit hash: ad0099ef0554bea7df4006e71756020947c52c66).

    $ git checkout branch-2.4
    $ ./boot.sh
    $ ./configure
    $ make dist

Modify 
Basically, you can install Open vSwitch by following the document "INSTALL.RHEL" in the openvswitch-2.x.x.tar.gz. The following document is just a simplified version. See INSTALL.RHEL for full documentation.


Run the following commands:

    $ tar xvfz openvswitch-2.4.0.tar.gz
    $ cd openvswitch-2.4.0
    $ 
    $ cp openvswitch-2.4.0.tar.gz ${HOME}/rpmbuild/SOURCES/
    $ rpmbuild -bb rhel/openvswitch.spec
    
    $ cp rhel/openvswitch-kmod.files ${HOME}/rpmbuild/SOURCES/
    $ rpmbuild -bb rhel/openvswitch-kmod-rhel6.spec

The above commands create following RPM packages in ${HOME}/rpmbuild/RPMS/x86_64/.
* openvswitch-2.3.2-1.x86_64.rpm
* openvswitch-debuginfo-2.3.2-1.x86_64.rpm


#### Installing Open vSwitch packages

    # cd 
    # rpm -ivh 