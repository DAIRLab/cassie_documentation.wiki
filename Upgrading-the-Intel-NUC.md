1 of 1

## Upgrading the Cassie Intel NUC

Taking advantage of performance and efficiency improvements in newer generations of Intel NUCs, we replaced the existing NUC on Cassie with a newer generation. Because computation speed is necessary to achieve good performance on our controllers, we found this upgrade to be very useful.

- Note all papers/results prior to August 2022 used the stock NUC

The improved specifications and improvements to controller performance when testing on hardware are listed below.

| Specification | Stock NUC | New NUC |
| ---- | ---- | ---- |
| Model Number | [NUC7i7BNB](https://ark.intel.com/content/www/us/en/ark/products/95068/intel-nuc-board-nuc7i7bnb.html)   | [NUC11TNBi7](https://ark.intel.com/content/www/us/en/ark/products/205601/intel-nuc-11-pro-board-nuc11tnbi7.html)  |
| Number of cores  | 2 | 4 |
| Max CPU frequency  | 4.00 GHz | 4.70 GHz |
| Design Power  | 28W | 28W |
| Onboard RAM (as configured) | 32GB | 32GB |
| [QP-based Walking Controller](https://github.com/DAIRLab/dairlib/blob/master/examples/Cassie/run_osc_walking_controller_alip.cc) Frequency (Hz) | ~500Hz | ~1000Hz |
| QP-based Running Controller Frequency (Hz) | ~660Hz | ~1500Hz |

Testing on the physical robot for extended periods of time showed a 2 - 2.5x improvement to solve times, likely a combination of the additional cores and faster single thread performance. Anecdotally, we also observed better thermal performance with the new NUC.


## Installation Details
### Materials
Below is a table containing the materials we purchased to complete the installation

| Part Name | Approximate Cost (USD) | Link |
| ---- | ---- | ---- |
| New NUC | $680 | [link]([https://www.microcenter.com/product/638179/intel-nuc-11-pro-kit-bnuc11tnhi70001-minpc](https://www.microcenter.com/product/638179/intel-nuc-11-pro-kit-bnuc11tnhi70001-minpc))  |
| NVME SSD  |  |  |
| Copper Stock | | |
| Wi-Fi cable (we broke our connector in the installation process) | | |
| Thermal Paste  |  |  |
| Thermal Paste Wipes | | |
| Silicone Epoxy | | |
| Set of metric hex screws | | |
| Phillips head screwdrivers | | |

### Notable Obstacles
- Newer generations of intel nucs have shifted the cpu position. This caused issues as the heatsink for the old nuc is not compatible with the new nuc. Our solution was to machine a new heatsink
- Some other peripherals also changed with newer generations of nucs, we do not currently use additional peripherals but this may be a consideration for some labs


### Software Installation
- A significant portion of this section follows the set-up instructions for the [Caltech Cassie set up instructions](https://github.com/jpreher/cassie_documentation) written by Jenna Reher, we found it very helpful and recommend using it as an additional resource
- It is easier to set-up all the necessary software on the new NUC before placing it in Cassie. This can be done by using the NUC power brick that comes with the new NUC. Make sure to leave the stock heatsink and fan installed on the new NUC until the final installation in Cassie.

#### PREEMPT_FT Kernel
- The PREEMPT_RT kernel is used to reduce interrupts and allow the elevation of certain processes to high priorities
- This is done by applying the preempt_rt patch to the current kernel
- In our opinion, the clearest guide is from [Franka](https://frankaemika.github.io/docs/installation_linux.html#setting-up-the-real-time-kernel).

#### Connection with the Target-PC
- Our Target PC is running the UdpRealTime bootable supplied by Agility Robotics
- Our NUC communicates with the Target PC through UDP using the static address 10.10.10.100. This is a wired connection that needs to be configured manually. We found it easiest to start up the NUC with graphics and set it up through the network settings GUI in Ubuntu. In the Ubuntu network configuration for the NUC's PCI Ethernet port, under IPv4, set the configuration to manual. Then set the **IP address to 10.10.10.100**, and the **subnet mask to 255.255.255.0**. Turn off IPv6. 
- You may need to reboot the robot after configuring the network to get the target PC to properly connect. 
  
### Physical Installation

#### Replacement heatsink
- Cassie has two heatsinks in the pelvis assembly that transfer the heat from the NUC and the Target PC to the aluminum chassis
- The existing heatsink for the NUC was not compatible with the new NUC because the cpu on the new NUC is located in a slightly different position.
- Our solution was to simply machine a new heatsink out of copper that offsets cutout location. This required access to a mill and taps. The tolerances are quite tight, and we found it beneficial to consult with the department machinists for guidance. 
- [drawing](https://github.com/DAIRLab/cassie_documentation/files/9245640/modded_heatsink.pdf)


#### Installing the nuc
- connecting wires
- Keep track of the wires connected to the target PC and the old nuc. 
- The wires will make it difficult to access the nuc, the nuc is on the bracket closest to the aluminum pelvis enclosure
- Be careful with the Wi-Fi wires, 
