1. Download bit torrent 

2. Use wireshark to capture the traffic in background 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/20e861db-0831-4d93-9139-ac05edeccdc8)

3.

a.Give a detailed study about the working of BitTorrent in your downloading scenario. b.Working of BitTorrent.

The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server responds with a list of peers and seeds who are currently sharing the file or downloading it. The downloading peer selects a few peers from the list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

c.Protocol LevelAnalysis.

Handshake: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id. Keep-Alive: Empty message sent to maintain the connection.

Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to specific peers. Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has. Have: Sent when a peer has downloaded a specific piece. Bitfield: Indicates which pieces a peer has. Request: Sent to request a specific piece from another peer. Piece: Contains a piece of the file requested by another peer. Cancel: Sent to cancel a request previously made. Port: Sent by a peer to inform about its listening port for incoming connections
 
e. DHCT status
f. Identify other peers involved in the communication
    
![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/80983f98-595a-4fe8-8252-f805f4cdafe4)

 
 d. Tracker’s status

    
   
  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/ee3cb7dc-c42d-4162-bd92-b05c1f059d9c)

g. Try to identify the name of the file downloaded.

  ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/20e1c193-41c8-4061-8699-1d615866640a)

h. Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.
  
   
   ![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/f9783507-d946-4d60-be08-b22d280c9013)

6.Afterthe Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic

Downloading involves more varied requests for different pieces of the file. Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent
