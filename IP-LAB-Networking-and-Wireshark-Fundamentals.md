1.Ping : Used for checking for the whether any devices in the network is live and reachable 

  a. Pinging google.com we send 4 packets and get the reply from the google server showing how many packets are send and received

     
     
   ![ipPing](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/3c3951d9-6a73-4b98-b57c-9f18ee075606)

 b. Sending 8 ping packets to google.com

    
   ![ippacekt8](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7b7f1b2c-b7bc-4b7f-898e-930db0c14fa7)


 C. Pinging localhost
    We ping localhost generally for software testing purpose if pinging localhost fails the firewall blocking ICMP requests
    
    
    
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



     
      

       
  
