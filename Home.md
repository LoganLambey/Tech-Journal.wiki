# # Logan's Tech Journal

## Lab 1-1
In this lab we pinged websites and got our ethernet info as well as checked addresses for websites.                                                
Important Commands: tracert, ping, ipconfig, ipconfig/all, nslookup                                                                                    , There were no problems during this lab

Ethernet info                                                                                                                                           : 
 IPv4 Config- 10.0.17.14                                                                                                                                                            ,  Subnet Mask- 255.255.255.0                                                                                                                                                            ,  Default Gateway- 10.0.17.2                                                                                                                                                            ,  Physical Address- 00-50-56-A1-88-95                                                                                                                                                            ,  DNS Servers- 10.0.17.2

##  Lab 2-1

This lab I Used packet tracer to ping using virtual machines with different wires and pcs.
to deploy work stations and switches in packet tracer add from the bottom bar with the icon that when hovered over says it. You can do the same with cables but to access the command line click on the computer then the desktop tab.

## Lab 2-2
This lab had me pinging the default gateway and recording it with Wireshark to find out where the pings go and come from.

To get a mac address you do ipconfig /all and its the physical address

## Lab 3-1
This lab had me pinging in linux kali and capturing it with wireshark.

Important Commands for linux: Route, ifconfig, sudo ip -s -s neigh flush all

## Lab 3-2
In this lab we pinged and checked mac addresses for google and the person next to me.

If there is issues with it working it could be because of the firewall on the network

## Lab 4-1
This lab had me using packet tracer to ping different computers on a switch and find their mac address.

Useful Info: Use show mac-address-table into switch, Use enable before using show, make sure to ping all computers to have them show up on the table.

## Lab 4-2

This lab had me tracking how a packet goes between the switch and pc through the simulation feature

Important Info: To set up gateway address on PC's click on settings and insert it into default gateway. To set the IP and subnet mask on a switch you go to the config of where the interface is coming from for example PC0 is from ethernet 0/1 and you can insert the IP and subnet mask in there. To enter Simulation Mode click on the bottom right with simulation and then if you want to filter press show all/none and then edit filters and enable what you want.

## Lab 4-3
In this lab we were tracking packets for when you either ping through a router or access an html file of a specific IP.

Important Info: To save IP info for a router save NVRAM, MAKE SURE TO TURN ON ROUTER WHEN USING, Simulation mode can show what layer the packet is at and can show when its HTML or other forms.

## Lab 5-1
In this lab we made a network then used a sniffer to inspect packets

Important Info: When assigning a router assign the default gateway within the ip area. Using a sniffer you connect it with copper straight through and cross over and after it should get gui input. Assigning ip use something like 192.168.y.x for computer. Default gateway should be similar.

## Lab 6-1
In this lab we got out Ip and subnet mask to get information with binary and bitwise.

for binary just use a converter or just convert from memory. For the network id do a bitwise between the IP in binary and the Subnet Mask in binary for the Host id its the inverse of the subnet mask. The first host id is the network id + 1. The last host id uses the broadcast address -1. Broadcast Address is setting host bits to 1 for binary then converting back to decimal.

## Lab 6-3

This lab we set up serial networks and had specific subnets that allow routers to communicate with each other.

To use rip you go into the config and then go over to cli and type version 2. Then you can write the network into the text box then add network. For serial connections you use serial DCE wire and make sure the subnet mask is different then the other because in this lab it was /27 for our pcs but /30 for the serial. PDU the mail icon is also very helpful and will be useful for later labs.

## Lab 7-1

This lab we set up a network with two routers and five branches.

make sure to use the third ethernet to drag a GLC-T into bottom right area on top left. When trying to ping between devices fast forward a bit between because if not the ping has problems. Make sure when calculating the CIDR account for the number of members needed and double check it because it became an issue later. When setting the ip for routers dont use network address use the first usable host and use first usable host for the default gateway on connected devices. then do the first known address plus one and keep doing for each devices ip.

## Lab 10-1

This lab we set up dynamic routing and checked out rip and packet details for each device

When setting up rip use version 2 by typing into the cli and then if you want to see ip routes type exit and exit then show ip routes. When you want to check where the hop is going you can use the simulation and check the pdu information button of the packet for when it is going from one to the other.

## Lab 10-2
In this lab we set up RIP routes and ips on computers.

when setting up rips make sure to make it version 2 and use cli to set network by typing network ip. I had some problems with pinging make sure to do it in the command prompt of the computer because PDU's dont always work. When setting up rip make sure to add all connecting networks to the RIP or there will be problems with the serial.

## Lab 11-1
In this lab we set up WLAN to make it so pcs can ping only those on their LAN

To set up WLAN on a switch make sure to add WLAN with a name and number and set the ports for each pc connected as a access port with their specified LAN 
to set up the connection between multiple switches set the gigabit ethernet to trunk and connect with copper crossover with each switch.

## Lab 11-2
In this lab we set up a router to make it so WLANs could communicate with each other

When setting up the new router give it the same WLAN setup as the switches that had been done with the previous lab.

Instructions to fix problems = to fix this, go to the CLI in packet tracer and type exit until you see Router#. If you see Router> you have typed one too many exits and you need to type enable to get back to privilege mode. 
config t
interface FastEthernet0/0.10
no encapsulation dot1Q 10 native
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0