Task 1

Simple socket program for the communication between single client and single sever without in any encryption(one way)

server.py
 
![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2a72b171-97c2-4351-840b-f005a4430c64)

client.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/d05257f8-7310-420b-a2ca-93ee6e801a39)

output :

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/5499e6a7-1a62-4c3e-bec7-14eb41b412fe)

wireshark capture output

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e0ebb73c-ee75-4d18-a659-d15e0c9a0c3d)

Task 2

Simple socket program for the communication between single client and single sever with rsa encryption (one way)

rsa_sever.py

## Server
    import socket
    import rsa

## generating the public key and the private key

   public_key, private_key = rsa.newkeys(1024)

    with open("public.pem", "wb") as f:

       f.write(public_key.save_pkcs1("PEM"))

    with open("private.pem", "wb") as f:

       f.write(private_key.save_pkcs1("PEM"))

## Create a socket

    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

## Bind the socket to a specific address and port
    
    server_address = ('localhost', 12345)
    
    server_socket.bind(server_address)

## Listen for incoming connections
    
    server_socket.listen(1)

    print("Waiting for a connection...")

## Accept a connection

    client_socket, client_address = server_socket.accept()

    print(f"Connection from {client_address}")

    while True:

    data = client_socket.recv(1024)

    if not data:
        break
    with open("private.pem", "rb") as f:

    private_key = rsa.PrivateKey.load_pkcs1(f.read())

    plain_text = rsa.decrypt(data, private_key)

    print(f"Received: {plain_text.decode()}")


    client_socket.close()

    server_socket.close()

## CLIENT 
rsa_client.py

    import socket

    import rsa 
## Create a socket
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

## Server address and port
    server_address = ('localhost', 12345)

## Connect to the server
    client_socket.connect(server_address)

    while True:

    message = input("Enter a message: ")
    
    msg = message
    
    with open("public.pem", "rb") as f:

    public_key = rsa.PublicKey.load_pkcs1(f.read())

    ## encypting the message with public key
    
    message = rsa.encrypt(message.encode(),public_key)
    client_socket.send(message)

    if msg == 'exit':
        break

    client_socket.close()



## output:


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/1705b3f8-43a5-49a7-9dee-8eb5c3f0da53)

wireshark output 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2fb85640-6e63-47d9-8451-ca51273190a3)

Here we can see that the data is encrypted when sent from client to server 

Task 3 

simple socket program to implement to way communication between the client and sever without encryption (2 way ) 

server.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/32cdcd75-bef3-4ace-9fe2-d7f294eb4aef)

client.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/cf240afb-e5f0-4da6-9eae-b31f08f4f199)

output :

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/5c8ee8ea-e850-4178-a830-c761fde96790)


Wire shark packet capture 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2553277b-ee26-4cc5-a18b-4a5d23e59ac3)

Since the communication is not encrypted we can see that the content of the message


Task 4


simple socket program to implement to way communication between the client and sever with encryption (2 way)

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/68959a55-a006-403f-809f-2db3b462363f)


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2cfb2a1c-c4fe-4bbc-b45b-e9b535ca5494)


output:

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/353cbc9d-46e2-488d-af0e-22efe1fdbec9)

wire shark output:

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/ba4f6de4-92c5-435c-9ecc-8a6954e7e0da)


Task 5


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/45e5edc3-5f89-42cb-bbb8-cede2c109e79)

To implement the above concept using socket programming and creating a chat room for client1 and client2 where server is the key distributer


Server.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/aca1cc52-034d-4325-a847-c431685854a5)

Client.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/1c64fe73-e748-4b8f-a6b7-6d2515d23495)


output:

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/43717a21-a271-4e1c-9ceb-3d1e4dea8392)

wire shark output:

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/adf5f22c-616f-49ab-aa17-a5dcd20146f0)

the communication is encrypted so by sniffing the packet we will not able to get the message.

