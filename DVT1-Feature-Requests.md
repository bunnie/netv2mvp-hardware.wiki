Feature | Requester | Reason | Status
--------|-----------|--------|------
Two-color (red/green) LED per HDMI port | mithro | Differentiate presence from signal lock | WIP
Ethernet port / MII | mithro/f0f | Useful for dev and hax | looking at KSZ8081RND for 100Mbit
Add done, init, trigger to Rpi header | mithro | various contingency | INFO
Connect hax header to spare pins on PCI-e slot | mithro | ease of expansion; ~10MHz speeds anticipated | WIP
Convert SMB pins going to PCI-e to be diff | mithro | to allow for AUX channel with PCImech -> DP adapter | ACCEPT
Reduce hax port | bunnie | most other spare signals consumed by feature requests | WIP
Jumpers to remove DDC bypass on TX0/RX0 | florent | Allow EDID generation for RX0 by FPGA | WIP
PCIe x4 to SATA x4 adapter + 150MHz oscillotor | florent | allow for video recording directly to SSD | (accessory)
uSD slot wired as full SD direct to FPGA | florent | allow for linux boot from FPGA directly | WIP
XC7A50T variant for dev use | florent | allow for larger dev designs | ACCEPT (as variant)


Status states:
* ACCEPT - Feature request to be implemented, but not yet done
* INFO - Designer needs more info to accept or implement
* WIP - Working on it
* DONE - Feature request accepted and implemented in design
* REJECT - Feature request not to be implemented
* (blank) - Designer has not seen the request yet
