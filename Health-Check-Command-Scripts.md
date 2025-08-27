******************************************************************************************
* Cisco Router 
******************************************************************************************

* show ver | in reload|uptime|restart|boot\nshow ip int bri | ex admin\n
* show arp
* show ip eigrp neigh
* show ip eigrp vrf doj neigh
* show ip nhrp nhs
* show eigrp address-family ipv6 vrf doj nei
* show ppp multi
* sh crypto pki timer
* show bfd neighbors detail
* terminal length 0 
* show log | i UPDOWN|BFD|NBRCHANGE|COLDSTART
* term len 24  
* sh clock 
* show hw-module subslot 0/0 transceiver 0 idprom brief | i Trans|PID
* show hw-module subslot 0/0 transceiver 0  status\n sh int g0/0/0 | i load|erro|runt|drop|CRC|los

* Script Explanation

🔧 System & Uptime Info
show ver | in reload|uptime|restart|boot
Filters show version output to show lines containing reload, uptime, restart, or boot—useful for checking device uptime and reboot history.

sh clock
Displays the current system time on the device.

🌐 Interface & IP Info
show ip int bri | ex admin
Shows a summary of all IP interfaces (status and IP address), excluding lines with "administratively down".

show arp
Displays the ARP table—IP to MAC address mappings.

📡 Routing Protocols (EIGRP & NHRP)
show ip eigrp neigh
Lists EIGRP neighbors for IPv4—used to verify adjacency.

show ip eigrp vrf doj neigh
Same as above, but scoped to the VRF named doj.

show ip nhrp nhs
Displays Next Hop Servers in NHRP (used in DMVPN setups).

show eigrp address-family ipv6 vrf doj nei
Shows EIGRP neighbors for IPv6 under the VRF doj.

🔌 PPP & Crypto
show ppp multi
Displays PPP multilink bundle information.

sh crypto pki timer
Shows timers related to PKI (Public Key Infrastructure), such as certificate validity and renewal.

🔁 BFD (Bidirectional Forwarding Detection)
show bfd neighbors detail
Provides detailed info about BFD neighbors—used for fast failure detection.
📜 Logging & Terminal Settings
terminal length 0
Sets terminal output to no pagination—useful for scripting or logging.

show log | i UPDOWN|BFD|NBRCHANGE|COLDSTART
Filters logs to show interface up/down events, BFD changes, neighbor changes, and cold starts.

term len 24
Resets terminal pagination to default (24 lines).

🔍 Hardware & Interface Diagnostics
show hw-module subslot 0/0 transceiver 0 idprom brief | i Trans|PID
Displays transceiver (SFP/GBIC) info like part number and type.

show hw-module subslot 0/0 transceiver 0 status
Shows operational status of the transceiver in slot 0/0.

sh int g0/0/0 | i load|erro|runt|drop|CRC|los
Filters interface statistics for errors, load, CRCs, drops, and loss—useful for troubleshooting.


******************************************************************************************
* Cisco Firewall 
******************************************************************************************

* show ver | in reload|uptime|restart|boot|up
* show fail
* show conn count
* show cpu
* show context
* sho int ip brie | e admin
* sho nameif
* sho clock

* Script Explanation

 System & Uptime Info
show ver | in reload|uptime|restart|boot|up
Filters show version output to show lines related to uptime, reloads, restarts, and boot events—useful for checking system stability and uptime.

sho clock
Displays the current system time.

⚠️ Failover & Connection Monitoring
show fail
Displays failover status—used in HA (High Availability) setups to show active/standby roles and sync status.

show conn count
Shows the number of active connections—useful for monitoring traffic load.

🧠 CPU & Context Info
show cpu
Displays CPU usage statistics—helps identify performance issues.

show context
Lists security contexts (virtual firewalls) in multi-context mode—used in ASA or FTD devices.

🌐 Interface & Naming Info
sho int ip brie | e admin
Shows a brief summary of IP interfaces, excluding those that are administratively down.

sho nameif
Displays interface names and their security levels—used in ASA devices to map logical names to physical interfaces.
