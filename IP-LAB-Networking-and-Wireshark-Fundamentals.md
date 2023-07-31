1.Ping : Used for checking for the whether any devices in the network is live and reachable 

  a. Pinging google.com we send 4 packets and get the reply from the google server showing how many packets are send and received

     
     
   ![ipPing](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/3c3951d9-6a73-4b98-b57c-9f18ee075606)

 b. Sending 8 ping packets to google.com

    
   ![ippacekt8](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7b7f1b2c-b7bc-4b7f-898e-930db0c14fa7)


 C. Pinging localhost
    We ping localhost generally for software testing purpose if pinging localhost fails the firewall blocking ICMP requests

 2.
    Name of the 1.jpg
    flile type jpg
   
    
    
    
  ![ping localhost](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c1f6f2fc-97a7-41b7-9a71-abf71546d386)



    
2. Trace route  commands helpful in finding exact path through which particular request is reaching from source  to destination
    it helps in showing the no of hops and it helps to resolve the hosts find the round trip time etc.

   a. Trace route google.com
      
      ![traceroute google com](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7378a1c1-269a-4c92-b7c1-6fa4648b9f10)

       14 hops left to reach google.com

    b. when first run traceroute on google.com

      no of hops took reach google.com 15 hops
      
      
     ![hop1](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/bd2ed4e7-55ab-4d72-ba02-dd281dee074c)
   
     after some time when we run trace route we get decreased hop value 
    
     
     ![hop2](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/65c41bd4-bb23-4ddf-b2d9-9f0fa1c830ae)


3. Netstat
   
   Nestat for routing table 
  
  ![routing table](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/0a9345e1-bcc1-4a5b-a98e-b4dbb9a026cf)

  Netstat for checking Ethernet statics

  
 ![ethernet statics](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4a2a4d7a-5b99-46cc-a5fe-b202d9a29f60) 
![ipv4statics](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/170cf8a1-ce23-4353-9a45-9a6b5a65d50e)
![ipv6statics](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/412f4c65-4ab4-4321-bb63-25229f78dee1)
![tcpv4](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/ae6e79d6-3d6a-4f43-8359-0fede0f3fb76)
![icmpv4 and other](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c52f206b-9d49-434f-afd4-60ff03645453)

4. NSLOOKUP

  The nslookup command helps in finding the dns address of the corresponding hostname 

   Nslookup amrita.edu
  
   
   ![nslookup amrita](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/6d0f55ca-7bf6-45b3-b652-0dc3a9f4da3f)

 domain address 192.168.75.47
  

  The email exchanger for google.com

  is smtp.google.com

  
   ![emailexchanger](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/8dee9b94-604e-4500-85f2-08d18307a0ec)
  
   Name of the server of the amrita 

   
   
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c984f706-218e-4d2c-a24e-d5e64e2a6234)

   I-AM-ELB-01-882940732.ap-south-1.elb.amazonaws.com

  5. ARP and RARP
    
    ARP is used in network layer it converts IP to MAC address.
    RARP converts MAC address to IP address.
    
   
   ![arp entries](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9c0020f3-5556-4c94-a8bb-ed2eaccba34d)


   arp entries for particular interface 
   
  ![arp entr](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2a8eb389-d895-4185-ad21-9d57d427deb0)

    Deleting an arp entry  

  ![arpa show](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4d892cd6-d097-4361-b773-d8103c0f1ae1)

  after deleting 

  ![arpdel](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/66e0ad2f-e914-4019-898d-05f34efd9df6)

  add arp entry
  
  
 ![addarp](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4bc5130b-a0b7-4d7e-a1fe-86e6eeaceb58)

 6. TCPDUMP
   
 DNS Traffic capture 
 
 ![tcpdump2](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/998a72cb-0cbf-4c22-bf52-227e20b10206)


 tcpdump on eth0

 ![tcpdump1](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/099eff67-3e0f-43c3-ae3e-0b7f2c335620)

 
7. 
  a. Data transfered
  
  ![Datatransfred](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/96cdcdfb-d5d0-41fd-bf80-a480fa810509)

   b. Source and destination
   
      
   ![source and destination](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/6cc15c31-5294-461a-871b-9a6e3ba2fff6)

  C. data length and checksum

  
   
   ![datalengthandchecksum](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/1155d43c-7d7c-494f-b8d1-b72442b3c146)



 2.
   file name transferred is 1.jpg

   
  ![filetype](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c24b7d7e-1721-4098-9b85-e3f2073b3ec3)

  hostname

  

 ![hostname](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4a582305-5ff7-4496-8af3-39e81d4d2a12)

 3.
    Extract phone protocals

    
   ![voicecall](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/93024ecf-26a9-4224-900d-cfbeb7495e4e)
  
   
   ![telephone secret info](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/092f1e26-56d4-4267-a8b0-80b2eefed632)

 Secret password LIMBO

 CALL ID 
 ![callid](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/42c48e68-39d2-4e9f-bb7f-6b8277e81754)

 Bluetooth devices

  
![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/ce9a1481-4a10-453e-afad-026250496461)

![bluetoothadapterdetails](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/f7a587fb-2eef-4828-8402-a6382b60d464)

WPA hand shake detail
 
![wpahan](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c7c7ff58-2aa7-4bb9-8110-ec8ee5b81122)

geolocation
![geolocation](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/267898ca-a0bc-4909-9c72-cb779fcd15b5)

Map
![map](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/518f5795-6ee8-4c70-bf8a-152a319cadaf)

Wireless protocal analyses

![wirelesssenabled](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/240bf632-804d-4ba2-8c6a-024cdfd709a5)


 







 







  
