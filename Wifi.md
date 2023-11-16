a. Open Wi-Fi (No Password) - Personal
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

d. Analyse the difference between key exchanges in wpa2 and wpa3.

e. Capture other devices' traffic in open Wi-Fi and try to find its risks.

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

g. Add your further observations on the traffic that can lead to a leak of sensitive information from this captured traffic.

b. Wi-Fi with WPA2 – Personal (As an insider)
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

b. Wi-Fi with WPA2 – Personal (As an insider)
a. Analyse the Wi-Fi header parameters for each of the traffic files captured

 A probe request 


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/bec9a542-1b21-4290-bce6-56731077ddf6)


A probe request is a type of WiFi management frame that is used for network discovery. When a device wants to connect to a WiFi network, it sends out a probe request to all available network access points (APs) in its range.

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4e2ce9ea-a792-4419-ab9c-b2ce2526af50)

so in the above image we can see that details of the wifi such as data rate current channel etc.


A probe response 

A probe response is a frame sent by a wireless access point in response to a probe request from a wireless client device. The probe response contains information about the wireless network, helping the client device decide whether to connect to that particular network.

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/663dcf8d-0fee-49f9-9a71-be18caeaae51)

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c4ac710b-274e-4b92-a64b-9eaa781404d3)

the probe response contains much more information than probe request it also contains different encryption supported by the wifi AP

After this authentication request is send for connecting

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2abd6424-4e15-40a0-9637-87ef0c39d4e7)


if analyze the packet carefully we can see the time stamp the algorithm used .

Association request 

An association request in Wi-Fi is a message sent by a client device to a Wi-Fi access point, indicating the client's desire to join or associate with the wireless network. The association process is a crucial step in establishing a connection between a Wi-Fi client (such as a laptop, smartphone, or tablet) and an access point.

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/044d971e-8c34-4f69-bbd8-1e0e93c4340f)

Association response 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c6a13265-3730-4375-a9a9-8e83313b3231)

An Association Response frame in Wi-Fi is sent by the access point in response to an Association Request frame from a client device. The Association Response frame contains information that informs the client whether its request to associate with the wireless network was accepted or rejected.

4 way handshake EAPOL

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7d23c6dd-7dd2-46af-865b-e0a7f49c0b3c)

it can some info about the keys used and encrypted keys 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/f4d20cf7-963d-466b-9815-40c6a0b143ab)

Client making HTTPS request using Web Browser

## Wi-Fi with WPA2 – Personal (As an outsider)
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process.
c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

Beacon frame 

A Beacon frame is a type of management frame in Wi-Fi networks that is periodically transmitted by wireless access points (APs) to announce their presence and provide information about the network. Beacons are part of the fundamental functions in a Wi-Fi infrastructure, helping client devices discover and connect to available wireless networks

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/5dcf904d-0334-4c44-9f66-b23d74b7006a)

we can get some basic info about the WIFI by analyzing the beacon frame 

A probe request is a type of WiFi management frame that is used for network discovery. When a device wants to connect to a WiFi network, it sends out a probe request to all available network access points (APs) in its range.

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/4e2ce9ea-a792-4419-ab9c-b2ce2526af50)

so in the above image we can see that details of the wifi such as data rate current channel etc.


A probe response 

A probe response is a frame sent by a wireless access point in response to a probe request from a wireless client device. The probe response contains information about the wireless network, helping the client device decide whether to connect to that particular network.

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/663dcf8d-0fee-49f9-9a71-be18caeaae51)

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c4ac710b-274e-4b92-a64b-9eaa781404d3)

the probe response contains much more information than probe request it also contains different encryption supported by the wifi AP

Acknowledgement

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/081ee6a1-8201-4be3-b468-ff10a306dea0)



## Wi-Fi with WPA2 – Enterprise

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Beacon Frame

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/b083cbc8-c31e-44e9-b1ea-1b8b8689f62f)

probe request 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/c2853b54-21fc-4464-bf23-0c8f46f752f5)


probe response 


![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/1ff0c68d-b324-4664-8c6d-56395f60f6f9)



![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2a4f661e-f576-46c5-9a14-3c1d796a6397)


Acknowledgement 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/61be374f-8d4f-4977-ba3b-da68543187e1)

Authentication 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/42da110c-c9b7-4603-bf58-69ae17a77c71)

Request Identity

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2df2cee6-21fa-49ac-8b9f-4717564eedb7)

In WPA2-Enterprise and WPA3-Enterprise, the authentication process often involves an EAP method such as EAP-TLS (Transport Layer Security), EAP-PEAP (Protected Extensible Authentication Protocol), or EAP-TTLS (Tunneled Transport Layer Security). During this process, the client device may initiate a request for identity information as part of the authentication exchange.

Response identity 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/19870ab1-2f13-49ba-8e64-7f92a44d9a93)

we are getting the response for the requested identiy 

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.


## Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.

![WhatsApp Image 2023-11-16 at 10 36 53_a6f33e77](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/bf2b69dd-42b5-4aa2-a35a-27d7419ba019)





