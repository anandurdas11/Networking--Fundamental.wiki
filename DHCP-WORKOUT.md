1. Perform the following steps to capture the DHCP traffic.
  
 a) Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.
    
     
  ![Screenshot 2023-08-18 205814](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e63e285e-d062-4d37-a16a-9a7f01d3a180)

 b) Start up the Wireshark packet sniffer.

   
   ![wireshark](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e845b9a6-56d0-4a2e-87dc-ef2e1c5302c3)


 c) Now go back to the Windows Command Prompt and enter “ipconfig /renew”.
    
     
   ![renew1](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2aeb97fd-0a4b-4431-a048-5bf46681b48b)

d) Wait until the “ipconfig /renew” has terminated. Then enter the same command “ipconfig /renew” again.
   
   ![renew1](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2aeb97fd-0a4b-4431-a048-5bf46681b48b)

e) When the second “ipconfig /renew” terminates, enter the command “ipconfig/release” to release the previously-allocated IP address to your computer.
   
   ![renew1](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/ce8f5a4b-d242-414f-833f-5a9b52e555d5)

g) Stop Wireshark packet capture.

   ![wiresharkstop](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/ce9bc88b-c000-4ab1-a13f-c77dc13fe932)

2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.
    
   a) Are DHCP messages sent over UDP or TCP?  

      ![dhcpusingudp](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/5ba795b0-0353-4e9a-b198-58ce235e9e06)

   b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. 
      For each packet, indicated the source and destination port numbers.
      
      ![dhcptimingdiagram](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7d6271a2-4917-4bb9-bd42-8044275796b2)
  
 
    c) What is the link-layer (e.g., Ethernet) address of your host?

       
      ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/cc4a7ae0-6cc6-4390-8d8d-4f656c7879a8)
      
   
  d) What values in the DHCP discover message differentiate this message from the DHCP request message?

    DHCP request message
   
   ![Dhcprequest](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e7953fd0-4943-4585-9fac-5c165e5ed96b)

   DHCP Discover message
   
   
   ![dhcpdiscover](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c15a1baf-cd97-432e-8ed4-8100d1e67d2c)

e) What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction- 
   ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?
   
   First 4 packets
    
   ![trancscationfirst4](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2fe5e9b8-6330-4577-a37e-dc6111519bf6)

   Second set of packets

   ![secondsetranscationid](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/3a4b1060-51d7-41b4-b41f-a362f67ce039)

   Transaction IDs are unique identifiers for each transaction, such as an order confirmation number. They help avoid counting duplicate conversions. Use 
   transaction IDs for tracking online and offline conversions.
  
f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If 
   the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For 
   each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the 
   encapsulating IP datagram.

   
   
   ![sourceandadr](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/0bf2139c-ae31-45b3-9330-96b6ca1715ce)

g) What is the IP address of your DHCP server?

   Ip address 192.168.1.2

h) What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

   ![ipgivenbydhcp](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/69d361e6-dedc-425a-8cb7-f38c5141d275)
   
   DHCP message contains the  offered dhcp address

i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the 
   absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?
There is no relay agent in the packet file if take the any packet in the pcap file we get the relay agent ip as 0.0.0.0 the purpose of relay  is for the communication outside the network. Since the traffic captured in the same network so there no relay agent in this capture.
The ip of the relay agent : 0.0.0.0

j) Explain the purpose of the router and subnet mask lines in the DHCP offer message.

   Subnet the mask tells the client which subnet mask to use.
   The router line indicates where the client should send messages by default.
  
k) In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does 
   the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

   The client accepts the IP address given in the oﬀer message within the request message. After being oﬀered the IP address 192.168.1.101 in the oﬀer 
   message, my client sent back a message further requesting that speciﬁc IP address.

l) Explain the purpose of the lease time. How long is the lease time in your experiment?

  The purpose of lease time is to tell the client how long they can use the speciﬁc IP address assigned by the server before they will have to be 
  assigned a new one.

  ![lease time ](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e7970e92-aa5f-4852-9dda-57b105984336)

  
m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would 
   happen if the client’s DHCP release message is lost?

   The purpose of the release message is to release the IP address back to the server.There is no veriﬁcation that the release message has been 
   received by the server. If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients 
   lease on the address expires.

n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the 
   purpose of those ARP packets.
  
  ![arpanddhcp](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/db93c40b-7f5d-4af5-8e69-7821633a132c)

  Arp packet is send as a broad cast message during the dhcp address assigning the address

  Arp help in identifying MAC address when an IP address is known, by broadcasting an ARP request message to all devices on a particular Ethernet network
  To use the gathered information to create a viewable table of IP address to MAC address mappings

  