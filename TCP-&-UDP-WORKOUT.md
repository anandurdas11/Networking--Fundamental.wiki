#1
a) What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu
  
   Source address
  
   ![tcpsource address](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/6c5a7118-dea3-43a1-a39d-58547eef617a)
   
   Source port : 1161
b) What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection

   Destination address
   
   ![tcpdestination](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/f89c3472-98e1-423d-a61e-0b885f9bbe47)

   Destination Port : 80

C) What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What 
   is it in the segment that identifies the segment as a SYN segment
 
   ![tcpsquence](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/62c0edda-9fb8-456d-aad8-20da21733733)
   
   SYN FLAG SET
  
   ![SYNSET](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/3bfa7064-9ece-410a-a29e-e38f105f7c3d)

d) What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the 
  Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a 
  SYNACK segment
  
  ![destisqno](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/a9265580-5017-4dda-930f-ae4dddff4821)

  FLAGS THAT ARE SET
  
  ![Ackandsy](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/b53ae2bc-ae05-44a5-88fa-bb3936f7dcc9)

e) What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into 
   the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field. 

  ![postintcp](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2036362a-9c1f-498b-b715-095f77159b2f)
  
   SQUENCE NUMBER 1

f) Plot the RTT Graph
  
   
   ![RTTg](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/45ce3b59-45ab-47be-80b3-8b24a0c320b6)



g) First six packet with post along with length 

   ![firstsix](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/35c93426-cecd-46bd-86b4-7f302685a7f3)

   
   ![Squencesnumbersixpack](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e5569b05-392d-46fe-b8ea-84d473d52e0e)


h) Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question
   For checking the retransmission status we check the iRTT Feild since they there is no change in the iRTT feild of any packet so we can say that 
   there no packet retransmission.
   ![retransmission chek](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/cbe9e78f-db50-4a03-9272-295c055fc05f)

i) What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

   
   ![throughputgrap](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/d63535e6-3a0a-4581-b3a9-8424d4957dab)

   we can calculate throughput by using the following equation = totalbytestransferred/time


**UDP**

j) Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields.
   
   ![Udpdiagram](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/37e81923-2485-43e8-bf5b-7379262d41e3)
k) By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header 
   fields.
   ![udplength](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/eb769007-e471-4889-aba4-63b48503a01b)

l) The value in the Length field is the length of what? Verify your claim with your captured UDP packet.
   
  It's the length of the header and data 
  
  ![lengthfiled](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/55ae17db-58d8-4e3b-8c82-724477bc7a52)

m) What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.
  
   Protocol no for udp is 11 in Hexa and 17 in decimal
   
   ![udpproctocalno](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4144a952-7c13-4516-a926-dc081457f39c)

n) Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. Describeb t 
   the relationship between the port numbers in the two packets.
  
   GET Request

   ![get](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/457d9914-f0df-497a-8c42-bd8d99419ac7)

   Response msg


   ![reponse](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/8a625142-6aa4-4979-9df0-2577083a502b)


   The relationship between source port and destination port is essential for two-way communication. When a UDP datagram is sent from a source to a 
   destination, the source port of the sender helps the recipient to know which application sent the datagram, and the destination port guides the 
   recipient on which application should process the incoming datagram.


