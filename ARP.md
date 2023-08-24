1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.
   a. What is the 48-bit Ethernet address of your computer?
   
   
   ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9a093f4c-c522-467a-8473-f057cd18af3f)

   b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its 
      Ethernet address?
   

     ![1b](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/1deaec5d-56db-41ea-bf48-19a64d48fa37)

      not is the address of the router 

   c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?


      
      ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/cfca1868-15b2-4124-bdd0-e25d3fee6bd4)
     
       it corresponds to ipv4

2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.
   a. What is the value of the Ethernet source address?

      
      
      ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/8f649283-3945-474b-8068-086b7e89150d)


   b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

      
     
      ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9148a717-6218-46db-a51f-b90015243707)

   
      it is the address of computer 

   c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?


    
     ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9ba102f2-317a-44fd-853e-2b4ec88879f2)


3. Answer the following questions based on the contents of the ARP Request packets.
   a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

      
     ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/41db0a18-e010-4516-ab69-47ab0296476c)

   b. b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

     
     ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/328eb144-f174-4477-90a2-fe6392ae8a38)

  c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

   ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/0397cbdc-d63c-45a0-be6b-bab88602b604)

  d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

   ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/0397cbdc-d63c-45a0-be6b-bab88602b604)
 
  
 e. Does the ARP message contain the IP address of the sender?

  
   
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/6084d205-3fb8-4193-95e3-e21a80f0daf7)

 f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

   
   ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/8e416046-baa0-4806-a4b9-b319fe29e3ad)


4. Answer the following questions based on the contents of the ARP Reply packets.

   a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

      
     ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/cf27a40c-a9cc-421a-841d-b1f8a2df69ef)
  
  b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?   

   ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/059a269b-ede3-4ae1-9302-f32555863873)

c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose 
   corresponding IP address is being queried?

   
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/bf1c9738-a87a-458a-9e3e-71b69260cc6f)

d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

  
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/04267bf9-825c-421c-be0d-1156f4e15b2a)

e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP 
    request in packet 6) in the packet trace? 

   There is no arp reply for the request because the specified device with that ip may be down in the network or we can say that device specified may 
   have changed the ip address.The ARP request is broadcast, but arp reply is an unicast packet, only the targeted machine will receive it.