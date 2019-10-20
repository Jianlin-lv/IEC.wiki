# Contiv-VPP Setup
This document describes how to deployment IEC platform with Contiv-VPP networking on bare metal hosts.The automatic deployment script provided by IEC uses calico CNI by default. To enable Contiv-VPP network solution for Kubernetes, you need to make some minor modifications.Now the IEC only supports multiple NICs deployment, and does not support Configuring STN for the time being.In addition, the deployment methods of IEC type1 and type2 are slightly different, and will be introduced in different chapters.
## Setting up for IEC type2
IEC type2 deploy on large and powerful business servers.The main installation steps as following:
### Setting up DPDK
ALL port that are to be used by an DPDK aplication must be bound to the uio_pci_generic, igb_uio or vfio-pci module before the application is run, more detail info please refer [DPDK DOC][1].


[1]: https://doc.dpdk.org/guides/linux_gsg/linux_drivers.html#binding-and-unbinding-network-ports-to-from-the-kernel-modules
[2]