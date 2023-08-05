Capturing the traffic 

#1 Version of HTTP
   HTTP 1.1

#2 Version of Server
 HTTP 1.1 
![HTTPver](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/536cf498-855a-44f2-9c03-ac7a6b860262)

#3 Accept Language

![acceptlanguage](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/75b84ebc-9a8d-4c3a-83dc-8806be6e8def)

#3 Ip of my Computer

![ipofmycomputer](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/49bb7321-2bbb-44d8-aed3-415ecb95e033)

#4 Ip address of gaia.cs.umass.edu

![ipofmycomputer](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/7db2ecba-f27c-486c-b322-ae5e20bcd73e)

#5 Status code 

![status code](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/35581534-122e-4e17-8c98-720c57e2ff6b)

#6 When was the HTML file that you are retrieving last modified at the server?

HTML file was not modified 

![datemodified](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/aaafcaec-8dab-44f7-8780-394d60db29f4)

Content length returned 

![content length](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/e9bd06cd-21b4-4703-8422-56e95e671ddc)

#7 By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.
There is no header

#8 Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET
   NO 
   ![modifies](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2298dc4e-793d-468e-abf4-592bb8ae2a37)

#9 Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?
   Yes server explicitly returned the content 
   
   ![return data](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/2d7c40c9-33d1-472e-9a98-f3f51d9be3b7)

#10 Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED-SINCE:” header

  
 ![if modified ](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/df586c2f-4dfa-4cf7-ac3f-e24efd77d993)
#11 What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.

The status code is 200 Ok 

![image](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/1ebb55a2-a7d7-4e0a-9882-e29e97657e60)
Yes it is explicitly returning the content of the page 

#12 How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights

  Total no of requests 4 
  The GET Message is in 177 packet 

  
  ![getmessage](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/f861d23d-02c0-4075-b61b-b9cccc637f0a)

#13 Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request
   
    197 packet contains the status code         
   
  ![responsetohttpget](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/fa08151e-3db5-463c-9101-dbfa37a35e1c)
#14 What is the status code and phrase in the response
  
  ![statuscodereturne](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/9b69405c-83a8-44ba-aa58-54bfeb38ea6f)

#15 How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights
  
![tcpsegement](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/3e7b73ae-672a-4f95-9213-81a753d7a710)

#16 What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser
   
  
   ![statusunauthorize](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/603e7d80-c2ed-41f4-bcd4-ff3d8c7d3955)

    
#17 When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message
    
    Additional feild added id authorization feild 
    
   
   ![auther](https://github.com/anandurdas11/Networking--Fundamental/assets/83402050/78387027-8eea-4e4f-9d11-82e779b40f6d)

   

    
   