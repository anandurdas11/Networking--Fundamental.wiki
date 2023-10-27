Enviroment setup

Task 1

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2f71a861-6ff7-403c-8e45-c94b6e196709)

client and sever can communicate with each other as they are in the same network

Task 2 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7cb1ce09-14c4-4501-9194-bbd9f072e4f4)

The Host and server can communicate with each other 

We can get after configuring the Host and server 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/a4f9e45d-8c2f-4d54-9c19-c03d32fc965e)

Task 2a: Create and Configure TUN Interface

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/edbec13e-0f34-416e-a5c6-f8beb310892b)

Task 2.b: Set up the TUN Interface

Tun.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/d780c5b2-2b9d-4ac8-9a11-9c6fb645524f)


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2f9b4089-51dd-4991-8778-9447f2870da8)

Task 2.c: Read from the TUN Interface

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e516391c-29d0-4352-a1fc-48a446d122c5)


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/637b33c6-8dca-441a-b433-09d26f1204d3)

Task 2.d: Write to the TUN Interface
Please modify the tun.py code according to the following requirements:

After getting a packet from the TUN interface, if this packet is an ICMP echo request packet, construct a corresponding echo reply packet and write it to the TUN interface. Please provide evidence to show that the code works as expected.

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/8a8648bf-3263-4d07-91bf-f1446a665c67)

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/33bb27f0-770d-46f1-a3d5-38b34d8459a4)

Here the icmp packet to destination so we are getting the replies

When packet with an arbitary value it show error while the execution 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/bfed4759-a093-4f18-b5e8-e73a395f9606)

packet will be send to destination so there packet loss

Task 3: Send the IP Packet to VPN Server Through a Tunnel

  Tun _server.py

  
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/977cb2a3-11fe-49fb-a40b-8414cd2a8abc)

  
  Tun_client.py

  
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9bdaa56e-a17e-4001-b25c-f8b5213b5daf)


 
 ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/64e90ec3-bdc5-48ec-b6b2-77d979c2740c)

 We can see that packet flow through tun0 interface and reach the server 

Task 4: Set Up the VPN Server

Enabling the port forwarding 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/950d3961-f6aa-4a03-af73-a3e31bbb07b0)

tun_server.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/74be9c04-66cd-4d30-b4ab-1ef40f3f9e3c)


tun_client.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7ab53b30-404f-47e1-b2a3-7e2e2df5c785)


after configuring the output

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9dc13a3c-e995-48e8-b6a2-f072c7ecf7fb)

we can see that we ping the subnet created the client and server program








