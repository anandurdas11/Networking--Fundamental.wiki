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
  
       
    ![hostaddr](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2142053b-b8b2-4603-a58a-5725bba7e6fd)

   
  d) What values in the DHCP discover message differentiate this message from the DHCP request message?

      