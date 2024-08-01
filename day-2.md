##BURPSUITE
- open the terminal in the kali OS and enter the root user by use follow code (sudo su) 
 
- now to use burp suite application enter follow code in the terminal (burp suite) 
 
 
- open a webpage with login dashboard(webpage used is altoro mutual) to act like a victim and enter a random UID and password. now press login button 
 
 
- now we will be change some network settings ,so enter browser settings , open network settings and change to manual proxy. 
 
- we will enter our IP address and port manually, now click OK button 
 
- by starting the scanning face of webpage we will be able to UID and password. now by forward load request we insert payload 
 
- to insert payload ,we have to send a request to intruder by clicking 3 line drop menu by clicking "send to intruder" button 

![image](https://github.com/user-attachments/assets/a51df8c9-c447-4084-b3d6-bc12a6ffe189)

- to attach payload we have to download a payload (xml payload from https://github.com/payloadbox/xml-payload-list.git) 
 
- after the complete the download of payload , in burpsuite application move to intruder tab ,load the payload with menu given 
 
- click on the start attack button in right top conner. 

![image](https://github.com/user-attachments/assets/8874e79e-bef1-44ef-a6cb-8a7fad0f34eb)

