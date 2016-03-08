## Setup a standalone Linux server with Open vSwitch and GRE tunneling link
### Environment
A standalone Linux server can join the ENT environment using Open vSwtich and GRE tunneling links. The standalone server needs at least one public network interface. VMs on this server should have two interfaces, one for management and the other for ENT data plane. The interfaces for ENT data plane can be connected ENT backbone through Open vSwitch and GRE links.
![Standalone environment for ENT ](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/Standalone-ENT-env.png)

### Installing Open vSwitch on CentOS 6.x
Install prerequisites:

    # yum install gcc make python-devel openssl-devel kernel-devel graphviz \
       kernel-debug-devel autoconf automake rpm-build redhat-rpm-config \
       libtool

Download Open vSwitch source code from [http://openvswitch.org/download/](http://openvswitch.org/download/). In this document, we use openvswitch-2.5.0.tar.gz.

#### Building Open vSwitch
Basically, you can install open vSwitch by following the document "INSTALL.RHEL.md" in the openvswitch-2.5.0.tar.gz.

If you do not have a directry, "${HOME}/rpmbuild/SOURCES", create the directry.

    $ mkdir -p ${HOME}/rpmbuild/SOURCES

Run the following commands:

    $ cp openvswitch-2.5.0.tar.gz ${HOME}/rpmbuild/SOURCES/
    $ tar xvfz openvswitch-2.5.0.tar.gz
    $ cd openvswitch-2.5.0
    $ rpmbuild -bb rhel/openvswitch.spec
