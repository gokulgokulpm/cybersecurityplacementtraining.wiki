**STEG (IMAGE AND TEXT):**
 

STEP 1 - to perform a steganography(image x text) you must have to create a image and text file with so content.

Step 2 - now direct you terminal to files location.

Step 3 - enter code (ls) to check that the file located in this folder. 

Step 4 – now enter the code to combine to file(copy /b kratos.jpg+steg.txt output.jpg) 

Step 5 – the output will be displayed below the command.

![image](https://github.com/user-attachments/assets/d7193e1b-e6c8-4263-b9ff-642d703c2163)

# Nmap 
 

* Step 1 - To perform nmap scan we should have targets IP address. 
[target IP address (192.168.253.209)].
* Step 2 – first and for most access as root users by (sudo su).
* Step 3 – enter the following command (nmap -a IP address) for aggressive scan and (nmap -o IP address) for OS scan.
![image](https://github.com/user-attachments/assets/4143a362-26c5-4adc-af44-1620ec2709f5)

Result of aggressive:
* No. of port available in system. 
* No. of port scanned by system.
* A list of HOP,RTT and address with 3 output.
 
Results of OS scan:
 
* No. of port available is system. 
* No. of port filtered.
* Unreliable because of no port open or closed.