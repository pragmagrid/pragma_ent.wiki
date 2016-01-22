Infrastructure Development on the PRAGMA Experimental Network Testbed (ENT) allows for testing and monitoring the use of networking resources by ENT users. Setting up your connection to the ENT involves installing software that will allow you to connect to the ENT and configuring it to edit and monitor its activities. 

The steps below will guide you through the installation, configuration, and testing of your connection to the ENT.

# Installation Overview

The first step in connecting to the ENT involves starting and connecting your physical switch. PicOS and Open vSwitch will form the software interfaces for this step. 

Once your physical switch is operating, you will need to install ROCKS as a computer management foundation. Finally, the ENT uses perfSONAR to gather diagnostic tools on the use of the network.

# Pre-Setup

Before you connect to the ENT, you will need to set up your physical switch and connect it to the ENT network. This includes installing PicOS on your local switch and configuring it to run in open vSwitch mode. You will also need to use ROCKS to manage your local computing cluster. Finally, the ENT uses perfSONAR to monitor network traffic. Have your switch and computing clusters ready for the installation and connection of these items before you start.