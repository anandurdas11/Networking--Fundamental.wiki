Simple socket program for the communication between single client and single sever without in any encryption

server.py
 
![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2a72b171-97c2-4351-840b-f005a4430c64)

client.py

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/d05257f8-7310-420b-a2ca-93ee6e801a39)

Simple socket program for the communication between single client and single sever with rsa encryption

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
