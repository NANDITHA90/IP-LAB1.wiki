# 1)	  IPCONFIG
ipconfig (standing for "Internet Protocol configuration") is a console application program of some computer operating systems that displays all current TCP/IP network configuration values and refreshes Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings.
    
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/23ed0140-67e8-4ed3-af7a-6b0573d8a2fc)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4e23cb64-e5af-4139-a00f-3d3c8a384270)

## -	IPCONFIG /ALL
To show all the information about your network adapter, you will need to use the /all parameter. This is the MAC address of your network adapter. The ipconfig /all command is often used to troubleshoot network connection problems
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ceb8c305-7fcc-4cbb-a6e0-07794b8fc2fc)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7c24bd9d-9fe8-454b-ba3b-389ce37ecd70)

## -	IPCONFIG /RENEW
orders your DHCP client to renegotiate an IP address lease with the DHCP server on your router.
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8a82382e-322f-4a6b-9036-9c68f74f2872)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/edb9b659-b385-4d27-91b3-84549d24c3bb)

     
## -	IPCONFIG /RELEASE
to force the client to immediately give up its lease by sending the server a DHCP release notification which updates the server's status information and marks the old client's IP address as "available".
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c628ea9d-fa8a-4f35-a6d5-93ef31cf3ebc)

 
## -	IPCONFIG /FLUSHDNS
Flushing DNS will clear any IP addresses or other DNS records from your cache. This can help resolve security, internet connectivity, and other issues
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3fe0c61d-b5a3-4dea-bdf6-73728a33fe4d)

 
## -	IPCONFIG /FLUSHDNS, IPCONFIG /DISPLAYDNS, IPCONFIG /REGISTERDNS
displays the contents of the Domain Name System (DNS) resolver cache
The ipconfig /registerdns command updates the DNS server with the current IP address and hostname of the computer that runs the command. It tells the DNS server to create or update a DNS record for that computer so that other computers on the network can find it by its hostname
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/806c8f02-a07d-4c9b-950f-a9b0da2a5f63)


# 2)	  PING
ping is the primary TCP/IP command used to troubleshoot connectivity, reachability, and name resolution. Used without parameters, this command displays Help content. You can also use this command to test both the computer name and the IP address of the computer
    
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/598a8535-4790-4aec-925e-6e945197c03a)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f35a2374-86f1-4451-8202-5d438868c179)


## -	PING -N, PING -1, PING -F, PING -W
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2e190107-90b1-4f2e-bbed-a1183fe3d821)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0f5e6c58-4d0c-4e2c-8047-c7c95ff4ae34)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/643e5f0e-52aa-487e-ae7b-98418141e026)

# 3)	  TRACERT
The Traceroute command (tracert) is a utility designed for displaying the time it takes for a packet of information to travel between a local computer and a destination IP address or domain
  
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f9e92ae2-6d2a-40df-aad4-26efab7d8908)


# 4)	  NSLOOKUP
Nslookup is the name of a program that lets users enter a host name and find out the corresponding IP address or domain name system (DNS) record. Users can also enter a command in nslookup to do a reverse DNS lookup and find the host name for a specified IP address.
   
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/881b2738-9e30-4bc5-a872-e54a2b66ca24)

## -	NSLOOKUP -TYPE=A, NSLOOKUP -TYPE=SOA
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e6037249-3b29-4f08-b7b7-6a2081abd91e)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/db9143c2-31a3-435b-8e56-0b3ecb0e5536)


# 5)	  NETSTAT
The netstat command is used to show network status. the netstat command can be used to determine the amount of traffic on the network to ascertain whether performance problems are due to network congestion
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/49bc8652-3536-4b0d-8142-1dc9b2ceb94f)


## -	NETSTAT -A
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/02edb672-9d44-4843-8a14-95fea7f31a74)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ab6af07a-e9de-44cc-8e6c-fe53e850a218)

 
## -	NETSTAT -E
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1e6b2fd5-12c2-474b-8c2f-216c25e239fa)

## -	NETSTAT -O, NETSTAT -P, NETSTAT -S
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0aeab9-788a-43df-bfdc-1ff849767b35)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e5e6f7e6-95c7-4561-80ad-3e038a5b76c4)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a0a569c7-b45b-428e-908b-a98db9977032)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7b41860c-09f0-4c00-9a97-8df2a08663f2)

## -	NETSTAT -R
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6f42a264-3e6b-4397-92ae-9cd6ad727361)

## -	NETSTAT INTERVAL
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e91851c6-7b04-4412-b279-7238bde59232)

# 6)	  ARP
The arp command is used to display or modify the ARP cache on a computer. The ARP cache is a table that stores the mapping of IP addresses to their corresponding MAC addresses. The arp command can be used to display the ARP cache, add entries to the cache, and delete entries from the cache
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5bc73c65-ffbd-4a37-9847-fd1750238cdb)

# 7)	  GPRESULT
The gpresult command displays the resulting set of policy settings that were enforced on the computer for the specified user when the user logged on
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a3baad2f-e64b-4498-96d6-98699aa489af)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/66662367-61b6-4721-a58e-641fed153be4)


# 8)	  NBTSTAT
The nbtstat command is a diagnostic tool for NetBIOS over TCP/IP. Its primary design is to help troubleshoot NetBIOS name resolution problems
## -	NBTSTAT -A
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c0eef2be-4772-4695-be6c-0043004fd013)

## -	NBTSTAT -R
 
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/efc0be2b-b1b4-4e80-9c70-d1d37810d1b7)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d330364e-639c-4f92-8a21-fbb3e9364bdb)

# 9)	  NETSTAT
The netstat command is used to show network status. it is used more for problem determination than for performance measurement. However, the netstat command can be used to determine the amount of traffic on the network to ascertain whether performance problems are due to network congestion
     
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6fe4b808-af99-4436-853e-2c617a398259)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/46cd5ade-9853-4ecf-8a58-36d27ebccbc4)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3ad43068-0756-4599-bd0e-94fe0867e774)

 
## -	NETSTAT -AN, NETSTAT -AN 1
       
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/58679b67-e3f9-4376-aa85-ae053af1dd87)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/adaf16ec-710b-4947-b0e1-6f0a85a209df)

## -	NETSTAT -AN | FIND “LISTENING”
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0b59fc1e-b80f-4a60-ac9a-4185dbd7f691)


## -	NET USE
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/20b90364-9c06-4f3a-92d1-6d938c43b3b2)

 
## -	NET GROUP /DOMAIN, NET VIEW /CACHE, PING -T <IP>, PING -A <IP>, PATHPING
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f55011b3-28ba-4959-90b3-e5207e966ced)
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c6571224-6f25-426a-b7c2-a47856435976)

## -	SET U, SET L
![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f344e10d-fdf5-461e-86c9-048cb18ac650)



