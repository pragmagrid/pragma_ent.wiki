Multipath TCP (MPTCP) is an extension to TCP that allows multiple TCP subflows to be created from a single application socket. This is done automatically by operating system kernel implementation, such as [MPTCP Kernel](http://multipath-tcp.org/). MPTCP has advantages over network layer and application layer multipathing. This is because MPTCP, unlike network layer mechanisms such as Equal-Cost Multipathing (ECMP), is capable of independent congestion control on multiple paths and therefore works well in unequal networks, which is the situation of PRAGMA-ENT. Also unlike application layer protocols, MPTCP is aware of network resources availability and can adjust data flow, scheduling, prioritization, and other factors. However, since MPTCP is a transport layer protocol, it has no control over the actual paths taken in the network. This can limit performance when many subflows go through the same route as a result of multipath-unaware routing.

## Objectives

Our objective is to design and develop a software-defined network (SDN) solution to achieve true multipath routing for MPTCP by independently routing multiple subflows through multiple paths.

Other possible actions that we are considering include developing and maintaining a ROCKS roll. While an alternative-kernel roll is more complicated compared to others, it is possible. Rolling MPTCP kernel for ROCKS can make MPTCP more widely used by existing ROCKS users and administrators.

We currently have developed a very simple topological algorithm and implemented it into a POX-based controller, Simple Multipath OpenFlow Controller (smoc).

## Architecture of smoc

![Components of smoc](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/mptcp_fig_controller_blocks.png)

smoc is based on [POX](http://www.noxrepo.org/pox/about-pox/), a Python OpenFlow framework. The basic functions such as topology management and controller-switch communication are based on Overseer.

smoc itself contains two parts: The first part is path calculation & selection algorithm which expands on shortest-path to provide additional paths. These additional paths are ranked. The controller will use paths with least edges shared with the shortest path first to make sure that we are not overloading a specific link. In case of a tie, the shorter path is preferred. The second path is MPTCP subflow detection and group management. It takes form of a small run-time database inside smoc that keeps track of all MPTCP instances and their subflows to support the algorithm in the first part.

In current development we are creating an independent monitoring and reporting module that strives to be simple and can be quickly adapted for use with other networks in PRAGMA.

## Current Progress

![Configuration on PRAGMA-ENT](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/mptcp_fig_e_hosts.png)
![Results on PRAGMA-ENT](https://raw.githubusercontent.com/wiki/pragmagrid/pragma_ent/images/mptcp_plot_e.png)

We have achieved a topological routing algorithm. While this works very well in data centers or LANs, it does not fare very well on WANs such as PRAGMA-ENT. Testing on LANs indicated that smoc can quickly take advantage of the network and achieve maximum throughput. On the other hand, in PRAGMA-ENT, smoc takes a long time to achieve higher performance. We suspect that it is due to TCP congestion control mechanism.

We are currently investigating on how to further improve the performance of smoc in WANs by studying the effects of unequal bandwidth and latency.

## Publications

C. Nakasan, K. Ichikawa and P. Uthayopas. "[Performance Evaluation of MPTCP over OpenFlow Network](http://ci.nii.ac.jp/naid/110009808125)," in IPSJ SIG Notes 2014-HPC-145(30), 2014, pp. 1-6.