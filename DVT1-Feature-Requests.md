Feature | Requester | Reason | Status
--------|-----------|--------|------
Two-color (red/green) LED per HDMI port | mithro | Differentiate presence from signal lock | ACCEPTED
Ethernet port | mithro/f0f | Useful for dev and hax | INFO
Add done, init, trigger to Rpi header | mithro | various contingency | INFO
Connect hax header to spare pins on PCI-e slot | mithro | ease of expansion; ~10MHz speeds anticipated | ACCEPT
Convert SMB pins going to PCI-e to be diff | mithro | to allow for AUX channel with PCImech -> DP adapter | ACCEPT
Reduce hax port | bunnie | most other spare signals consumed by feature requests | ACCEPT

 -- You could just support RGMII over the hax port - it only needs ~15 signals and they only run at ~125MHz...


Status states:
* ACCEPT - Feature request to be implemented, but not yet done
* INFO - Designer needs more info to accept or implement
* DONE - Feature request accepted and implemented in design
* REJECT - Feature request not to be implemented
* (blank) - Designer has not seen the request yet
