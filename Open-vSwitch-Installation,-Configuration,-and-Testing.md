Open vSwitch is the virtual connection between your physical switch and the ENT network. Below is the recommended installation and configuration process. The expanded documentation is located at: 

http://www.pica8.com/support/documentation

This walkthrough will describe the necessary steps towards installing, configuring, and testing Open vSwitch. In addition, it provides an introduction to setting up your network controller.

# Installation
Open vSwitch is already installed into your Pica8 switch and only needs to be configured. 

If you are going to be using a network controller, you should that before you begin. The recommended controller is RYU. Download it via the following shell commands

    git clone git://github.com/osrg/ryu.git
    cd ryu; python ./setup.py install 

#Configuration
To configure your switch into OVS mode, you must first SSH into the switch. We recommend also changing the default password. Once you can SSH into your switch, you can create the default bridge 0 and set switch to OVS mode. 

Additional connection requirements for the PRAGMA ENT are

* Changing fialsafe mode
* Setting OpenFlow 1.0 as default
* Create additional ports
    
The walkthrough below will guide you through these steps

##Change the root password
The first step is to connect to your switch via SSH. Within a terminal, type

    ssh 10.1.1.15

The default ID is 

    admin

The default password is 

    pica8

You can now set a new password. Type the following commands to change the default

    $ sudo su -
    $ passwd

##Change the booting mode to OVS mode
Your switch is first set up as a simple L2/L3 switch and must be set into OVS mode. SSH into the switch and type the following commands

    picos_boot

The output should look like this

    Please configure the default system start-up options:
    (Press other key if no change)
    [1] PicOS L2/L3 * default
    [2] PicOS Open vSwitch/OpenFlow
    [3] No start-up options
    Enter your choice (1,2,3):

Type 2 and press enter to set Open vSwitch as the default

##Reset
You should now reset your switch to check that the configuration to OVS mode is correct. Type the following command

    run request system reboot

##Add bridges

    ovs-vsctl add-br br0 -- set bridge br0 datapath_type=pica8

Set failsafe mode

    ovs-vsctl set-fail-mode br0 secure

Set OpenFlow 1.0 as default

    ovs-vsctl set bridge br0 protocol=OpenFlow10


Add ports (3)
	
    ovs-vsctl add-port br0 ge-1/1/1-- set Interface ge-1/1/1type=pica8
    ovs-vsctl add-port br0 ge-1/1/2 -- set Interface ge-1/1/2 type=pica8
    ovs-vsctl add-port br0 ge-1/1/3 -- set Interface ge-1/1/3 type=pica8 

RYU configuration (set any controller)
    ovs-vsctl set-controller br0 tcp:xx.xx.xx.xx:xxxx

#Testing
Once Open vSwitch is installed and configured, you can 

#Login Interface GUI

Open vSwitch has an interactive online interface 

Final Image
	OVS confirmation