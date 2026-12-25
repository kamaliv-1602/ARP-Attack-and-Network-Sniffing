# ARP-Attack-and-Network-Sniffing
# Explore Network Sniffing and ARP Attacks

# AIM:

To explore network sniffing and ARP Attacks

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:


### Step 3:
Open terminal and try execute some kali linux commands

## ARP Attacks:  
ARP spoofing: A hacker sends fake ARP packets that link an attacker's MAC address with an IP of a computer already on the LAN. 
Boot kali and Windows7 virtual machines.
In windows 7 give the command arp -a
## OUTPUT:

<img width="960" height="331" alt="image" src="https://github.com/user-attachments/assets/ecc91c36-59f1-41d3-8f9f-95af516fc53a" />


From kali linux issue the command :
sudo arpspoof -i eth0 -t <target system> <gateway>
## OUTPUT:

<img width="695" height="215" alt="image" src="https://github.com/user-attachments/assets/de9a86bd-0479-4533-aee8-ab3ebcbfe467" />

<img width="552" height="451" alt="image" src="https://github.com/user-attachments/assets/c02aa1d7-3395-467f-b746-d99253a20777" />


 dsniff:


<img width="362" height="640" alt="image" src="https://github.com/user-attachments/assets/ade15f08-6242-433a-ae44-2ef60693e0ba" />




In Metasploit open the ftp console as below. Also you can try other ftp websites ftp.vim.org

In Kali issue the following commands:
sudo dsnifff
## OUTPUT:

<img width="557" height="227" alt="image" src="https://github.com/user-attachments/assets/89cdb7a3-7863-45c2-bb8c-4299c8402e58" />


Invoke the wireshark and examine the various menus  and controls of the tool:

<img width="1012" height="522" alt="image" src="https://github.com/user-attachments/assets/e2b52b16-f3a4-4b70-8cd3-2864aacdf860" />


## RESULT:
The kali linux tools for ARP Attack and Network Sniffing were identified successfully
