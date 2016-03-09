## Setup a standalone Linux server with Open vSwitch and GRE tunneling link
### Environment
A standalone Linux server can join the ENT environment using Open vSwtich and GRE tunneling links. The standalone server needs at least one public network interface. VMs on this server should have two interfaces, one for management and the other for ENT data plane. The interfaces for ENT data plane can be connected ENT backbone through Open vSwitch and GRE links.
![Standalone environment for ENT ](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/Standalone-ENT-env.png)

### Installing Open vSwitch on CentOS 6.x
Install prerequisites:

    # yum install gcc make python-devel openssl-devel kernel-devel graphviz \
       kernel-debug-devel autoconf automake rpm-build redhat-rpm-config \
       libtool

Download Open vSwitch source code from [http://openvswitch.org/download/](http://openvswitch.org/download/). In this document, we use openvswitch-2.3.2.tar.gz.

#### Building Open vSwitch
Basically, you can install Open vSwitch by following the document "INSTALL.RHEL" in the openvswitch-2.x.x.tar.gz. The following document is just a simplified version. See INSTALL.RHEL for full documentation.

If you do not have a directory, "${HOME}/rpmbuild/SOURCES", create the directory.

    $ mkdir -p ${HOME}/rpmbuild/SOURCES

Run the following commands:

    $ cp openvswitch-2.3.2.tar.gz ${HOME}/rpmbuild/SOURCES/
    $ tar xvfz openvswitch-2.3.2.tar.gz
    $ cd openvswitch-2.3.2
    $ rpmbuild -bb --without check rhel/openvswitch.spec