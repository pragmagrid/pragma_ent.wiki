## Setup a standalone Linux server with Open vSwitch and GRE tunneling link
### Environment
A standalone Linux server can join the ENT environment using Open vSwtich and GRE tunneling links. The standalone server needs at least one public network interface. VMs on this server should have two interfaces, one for management and the other for ENT data plane. The interfaces for ENT data plane can be connected ENT backbone through Open vSwitch and GRE links.
![Standalone environment for ENT ](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/Standalone-ENT-env.png)

### Installing Open vSwitch on CentOS 6.7
Install prerequisites:

    $ sudo yum install gcc make python-devel openssl-devel kernel-devel graphviz \
       kernel-debug-devel autoconf automake rpm-build redhat-rpm-config \
       libtool python-six

If you do not have a directory, "${HOME}/rpmbuild/SOURCES", create the directory.

    $ mkdir -p ${HOME}/rpmbuild/SOURCES

Download source code using git:

    $ git clone https://github.com/openvswitch/ovs.git

In this document, we use source code of branch-2.4 as of March 8, 2016 (Commit hash: 3b18b0d690fd8e9d6158ce241128277caf848f0d).

    $ cd ovs
    $ git checkout branch-2.4
    $ ./boot.sh
    $ ./configure
    $ make dist

Edit rhel/openvswitch.spec. Find the following line in rhel/openvswitch.spec, and remove --recheck option.

    make check TESTSUITEFLAGS='--recheck'; then :;
    ->
    make check TESTSUITEFLAGS=''; then :;

Run the following commands:

    $ cp openvswitch-2.4.1.tar.gz ${HOME}/rpmbuild/SOURCES/
    $ cp rhel/openvswitch-kmod.files ${HOME}/rpmbuild/SOURCES/
    $ rpmbuild -bb rhel/openvswitch.spec
    $ rpmbuild -bb rhel/openvswitch-kmod-rhel6.spec

The above commands generate following RPM packages in ${HOME}/rpmbuild/RPMS/x86_64/.
* openvswitch-2.4.1-1.x86_64.rpm
* openvswitch-debuginfo-2.4.1-1.x86_64.rpm
* kmod-openvswitch-2.4.1-1.el6.x86_64.rpm

Install Open vSwitch packages:

    $ sudo rpm -ivh ${HOME}/rpmbuild/RPMS/x86_64/openvswitch-2.4.1-1.x86_64.rpm \
       ${HOME}/rpmbuild/RPMS/x86_64/openvswitch-debuginfo-2.4.1-1.x86_64.rpm \
       ${HOME}/rpmbuild/RPMS/x86_64/kmod-openvswitch-2.4.1-1.el6.x86_64.rpm

