Welcome to the Vendors wiki!

* Palo Alto
* 	- Show interface all - shows all interfaces and details 
* 	- show system info –provides the system’s management IP, serial number and code version
* 	- show session all | match [ IP address ] - show active sesions to / 
* 	- show system statistics [ session or application ]  – shows the real time throughput on the device ( session) 
* 	- show system software status – shows whether various system processes are running
* 	- show system disk - show percent usage of disk partitions
* 	- show system resources - shows processes running in the management plane similar to “top” command
* 	- show counter interface – shows interface counters
* 	- show counter global | match drop – used to troubleshoot dropped packets
* 	- show routing route – displays the routing table
* 	- show high-availability state - Display HA status
*         - show log system direction equal backward  
*         - show system logs 

Fortinet
		
* 	- Get system performance status - shows system info, uptime, etc. 
* 	config global - gets you into the global configuration.
* 	Config ha - enter ha mode / run ha commands  
* 		- End -  after entering config to save / similar to "write" in Bash 
* 	get sys ha stat - check the ha status
* 	get system status - show version information
* 	get system performance status – CPU, mem, session counts
* 	get sys performance firewall statistics  - traffic statistics / types of traffic 
* 	EXECUTE HA MANAGE  [0] [pm7966] - switch to secondary device / ha device 
* 	diag hardware sysinfo memory – memory utilization
* 	get sys ha status – shows HA status
* 	diag debug crashlog read – read crashlog
* 	diag sys ha history read - shows the HA Logs / any HA related logs 
* 	get router info routing-table all - Equivalent to ‘show ip route’
* 	get sys session list - brief listing of connections
* 	show system snmp user - 
* 	Show system interface 
* 	Execute Sensor List - shows list of sensors on device 
* 	Execute Sensor Detail - provides detail on each sensor including thresholds
* 	diagnose hardware deviceinfo nic mgmt1 
* 	fnsysctl ifconfig - detailed interface statistics / status / IP 
* 	
SSH Key not operating - Troubleshooting Tip: SSH error 'No matching host k... - Fortinet Community


Checkpoint
* 	- Show [tab] - shows list of options/features 
* 	Show sysenv all - power supply info 
* 		Cpstat os -f power_supply 
* 	Clish - exit expert mode 
* 	Show virtual-system all - shows members in cluster 
* 	Show commands - shows all commands you can run 
* 	Show uptime - gives you the uptime of the device
* 	Show time – displays the current time
* 	Cpview - shows number of CPUs and stats, memory,
* 	cpstat os -f cpu – displays cpu status
* 	cpstat os -f memory – displays memory status
* 	cpstat fw - show policy name, policy install time and interface table
* 	cphaprob stat - list the state of the high availability cluster members. Should show active and standby devices.
* 	cplic pint – prints all the licensing information
* 	fw tab -t connections –s – show connection stats
* 	cpstat fw -f policy - show connection status
* 	ps auxx | grep -i sshd – to confirm if a certain process is running (example greps for sshd process)
* 	Show fw log - displays content of log files
* 	Show ifconfig -a - verify the TCP/IP configuration of the firewall
* 	Show netstat -rn - shows the routing table on the firewall.
* 	cpinfo -y all - shows hotfix packages installed using Cpinfo utility 
* 	Top -H - CPU utilization leaderboard 
* 	Enabled_blades - blades enabled on FW 
* 	
* 	cat /var/log/messages* | grep -i eth    - logs / interface logs 


Juniper 

	- Show security policies 
	- Show policy 
	- Show firewall 
	- Show interfaces terse 
	show interfaces [irb.262] extensive
	- Configure - enter config mode / enable mode 
	- show interfaces terse ge-0/0/* | find down
	- show chassis environment - power supply, cpu, etc. and statistics
	- Show chassis alarms
	- show system connections inet show-routing-instances   - show connections 
	- Show system [ configuration, uptime ] - multiple options under show system 
	-  show interfaces brief 
	- show system statistics ip  - connection / ip statistics 
	- Show route terse - routing table brief 
	- show route brief | find 192.168.251 - view traffic to certain IP / from IP 
	- Show log messages 
	- show log messages | match COLD_START 


• Cisco / ASA 
	* - SNMP Commands
* 	-  show snmp group
* 	-  show snmp-server statistics
* 	-  show snmp-server host
* 	-  Show run snmp-server
* 	- show snmp mib ifmib ifindex 
* 	- Other Commands
* 	- show clock - displays the current time
* 	- show version – displays the current uptime, license information, version, serial number, and last reason for restart
* 	- show ver | i Cisco|up|Ser
* 	- show interface ip brief – show interfaces on firewall
* 	- show ip interface brief – show interfaces on routers
* 	- show interface [gigabitethernet 0/1/0] – displays the interface status (example: show int ser0/1/0)
* 	- Show interfaces summary - summary of interface traffic detail / packets / drops /etc. 
* 	- show connection count – displays the number of connection
* 	- show running-config – displays the current running configuration
* 	- show logging – displays the logs
* 	- Show conn | include [ IP ] - 
* 	- clear counters – clears counters on all interfaces
* 	- show ip route – show the ip route on routers
* 	- show route – displays the routes on a firewall
* 	- write memory – writes the current configuration to memory
* 	- reload – reboots the firewall/router – BE CAREFUL WHEN USING THIS COMMAND. Do not reload unless a window is provided by the customer.
* 	- show arp – displays the current arp table
* 	- show ip eigrp neigh – displays neighbor information.
* 	- show failover – displays the failover status.
* 	- show ip bgp summary - displays the status of all Border Gateway Protocol (BGP) connections
* 	- show ip ospf interface - shows neighbor ID, Priority, IP, & State if the neighbor router, dead time.

*   	CELL ROUTERS
* 	
* 	Command	Purpose	What to Look For
* 	show cellular cellular0/1/0 radio	Shows radio status, signal metrics, and current band info	Signal strength, SNR, band, cell ID
* 	show cellular cellular0/1/0 network	Displays network registration and cell site details	Registration status, operator, cell site info
* 	show cellular cellular0/1/0 statistics	Provides usage stats, data transfer rates, error counts, retransmissions	Throughput, packet drops, errors, resets, busy time

* 	
* 	- Virtual Context 
* 	-  show context - shows virtual contexts on firewall, class, interface, mode and URL 
*  changeto context [ context name ] - CASE SENSITIVE / changes to input context 

* 	- Packet Capture ASA / Cisco 
* 		○ lets say you were on a troubleshooting call and you wanted to monitor the logs in real-time while the customer attempts to access  
* 		○ you'd run this in today's logs directory:  tail -f syslog_info | grep <ip address> 
* 		○ or you can just keep running this command over and over:  cat syslog_info | grep <ip address> 
* 		○ Alternate method from FW 
* 			§ copy /pcap capture:capin flash:capin.pcap
* copy /pcap capture:capout flash:capout.pcap


* 	- Configuration Commands 
* 		○ copy filename.txt running-config
* 		○ wr or copy run start

* Cisco Router commands
* 	- show ver | in reload|uptime|restart|boot
* 	- show ip int bri | ex admin
* 	- term len 0
* 		○ Prevents having to press space to read output 
* 	- show log | i UPDOWN|BFD|NBRCHANGE|COLDSTART
* 	- term len 24
* 		○ Sets back to normal / where you have to press space 
* 	- show ip eigrp neigh
* 	- show ip eigrp vrf doj neigh
* 	- show ip nhrp nhs
* 		- RE = Responding / expecting replies 
* 		- If just "E" - bad 
* 	- show eigrp address-family ipv6 vrf doj nei
* 	- show ppp multi
* 		- Multilink bundles 
* 	- sh crypto pki timer
* 		- Shows tunnel certificates 
* 			§ Cert must be in date 
* 			§ Digicert is used to auto renew / revoke certs 
* 		- Routers only 
* 	- show bfd neighbors detail
* 		- Show PER IPv4 / neighbor 
* 		- UP/UP = good 
* 		- UP/DOWN - reload router 
* 		- DOWN/DOWN - open BMP 
* 		- RX and TX statistics 
* 	- sh arp
* 	- sh clock
* 	- show hw-module subslot 0/0 transceiver 0 status 
* 			§ Check the fiber light statistics 
* 	- sh int g0/0/0 | i load|erro|runt|drop|CRC|los
* 			§ Show circuit interface / check for errors 
* 	- View Crash log 
* 		- # dir
* 		- # show crashinfo
* 	- Check T1's 
* 		- sh service-module Serial0/1/0 performance-statistics
* 			§ Integrated T1 
* 		- show interfaces serial 0/1/0
* 		- show controller t1
* 		- Show controller T10/10/0/0/2/7 tabular 
* 			§ Doesn't work on all routers 
* 	- SNMP walk 
* snmpwalk -v1 -c


F5 

	- list sys url-db url-category | grep "url-\|zoom"
		○ That will check all of the URL categories for zoom from the F5 CLI. 
		○ Quick way to check category and see if a site has been re-categorized.
	- Check logs:
		grep IP /var/log/apm
		grep IP /var/log/ltm
		grep IP /var/log/ltm.1
	
		
	-  curl -vk  https://google.com
	 
	- Check curl 
		check cert
		check cert exp.
		check HTTP status code
		check x-frame-options
	 
	- Check cert chain for site certificate:
		System>Certificate Management>Traffic Certificate Management
	 
	- Check cert
		openssl s_client -connect website:443 -showcerts </dev/null
	
	- tcpdump -c 50 -s0 -vvenni 0.0:nnnp host <something> 
	 
	- tcpdump -nnni 0.0:nnnp -s 0 -w /shared/tmp/<some_descriptive_name.pcap> host <Client IP>
		Packet capture command that writes to a file
	 
	- tcpdump -nnnAi 0.0 host 10.227.243.20 and port 514 | grep <Client IP> | tee /shared/tmp/some_descriptive_name.txt
		Displays logs on screen and writes to a .txt file
		 
	- tcpdump -evvnni 0.0 -s0 -w /shared/evidance.pcap host 156.9.235.100
	- Show net properties [int name] all-properties
