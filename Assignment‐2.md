 ## Understand PING and document it, then answer the following question:


When the ping command is executed, the computer sends a series of small data packets to the target host, and then it waits for a response from the host. The command measures the round-trip time it takes for the packets to travel from your computer to the target host and back. This process helps to determine the responsiveness and latency of the network connection to that particular host.

 ## Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/e544f9c5-2f4c-4138-b7b4-f9a397a9f92d)

On performing the PING Command for www.google.com, it is observed that:

1. IP Address www.google.com :- 142.250.71.4
2. Time to live Value (TTL): - 53

> The TTL value refers to the maximum number of network hops (routers or switches) that a packet can traverse before it is discarded. Each time a packet passes through a router or switch, the TTL value is decremented by one. When the TTL reaches zero, the packet is dropped, and the sender is typically notified with an ICMP (Internet Control Message Protocol) message. 

>The Default Value of TTL is 255, It gets decremented while traversing through each router, If TTL decrements to 0, The data packets will be dropped.

>The primary purpose of TTL is to prevent packets from being trapped in infinite loops or circulating indefinitely within a network. It also helps in ensuring that outdated or misconfigured packets do not linger in the network and cause congestion.

Round Trip Time Value (in Milliseconds): - Minimum = 65ms, Maximum = 92ms, Average = 76ms. RTT in PING Command is used to measure the time taken by the data packets to reach the destination host. 

## By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/e5d9d066-3e2d-4548-9be1-9eb7223123fb)

**_**Running the command "ping -n 8 [www.google.com](http://www.google.com/)" allows us to analyze network performance and latency by sending a specific number of data packets. Incrementing the packet count helps us assess potential data packet loss and gain insights into the overall network reliability and responsiveness.**_**


 ## Ping your local host. Explain the purpose of doing it. 

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/bf409049-e75e-4d00-ae4b-ac4907f7670c)

_The primary purpose of using the ping command on our local host is to verify the proper functioning of the TCP/IP stack. It serves as a fundamental network troubleshooting tool to identify connectivity issues and ensure the network software is functioning correctly. When encountering a network connectivity problem while attempting to send ICMP echo request packets to a destination, the initial step in troubleshooting is to assess the local system's network connectivity. By using the ping command on our local host, we can determine if there are any issues within our network before investigating external network connections._

## Read the Unix manual page for traceroute OR help for tracert. Experiment with the various options. Describe the three things that you found most useful in the result.
Answer the following question:

a. Try tracert over google.com:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/4b9e865e-a560-45a2-a860-967e20cb37bc)

_TRACERT Command displays the path that data packets hops from different networks to reach the destination host._

b. Type tracert -d google.com:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/6666f3bb-1940-4d57-a19a-f8e94cec3c3e)

### 1. How many hops is your machine away from google.com?

_From the output, it is clear that the data packet makes 11 hops to reach the destination host._

### 2. Wait for a while and execute the same command again. Is the output the same as the first time?

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/3297fb02-83da-47a6-9d2c-d51c247ab2b3)
 
When compared to the first attempt the number of hops has been significantly increased to 14.


## You have to read about NETSTAT from the manual page or help, before answering the below questions:

### a . Use netstat to display information about the routing table:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/25b7b839-bf4b-45a8-b859-f4c95a527bca)


### b .  Use netstat to display about ethernet statistics:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/766e0eb5-dd3e-4163-bbd0-18e0a16ecb39)


##  What is the purpose of NSLOOKUP? Answer the following questions below:

nslookup command is used to obtain information about a specific domain or IP address and also resolves the Domain name with its corresponding IP address.

### a. Use nslookup to find out the internet address of the domain amrita.edu:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/536b805d-c7e6-4231-b224-b5e5c56e115d)

### b. What is the mail exchanger for the domain google.com:

To find out the mail exchanger for the domain google.com we can use the nslookup command with the flag -type=MX (MX = Mail Exchanger) so that we can find o the mail exchanger for the required domain. 

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/935107c3-b4a6-446e-b40c-1d9d0c13da6a)

### c. What is the name server for amrita.edu:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/ad17e407-a56e-42cb-bb78-0176f16defd3)


## What is ARP and RARP? Answer the following questions below:

_ARP resolves IP addresses to MAC addresses, allowing devices to communicate on the same local network._

_RARP resolves MAC addresses to IP addresses._


### a. Use arp command to find the gateway address and host systems hardware address:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/ff7c7258-d5c1-4056-b5f1-fdcdf5216c6d)



### b. How do you find the arp entries for a particular interface?

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/d9762b4d-9516-4a31-8e8c-bfb6f4b867db)

### c. How do delete an arp entry?

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/7043b505-4f1c-4b0f-ab56-ef8dce4ccbfa)

### d. How do you add and arp entry in arpcache?

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/ba973022-9599-410c-9e12-b8ca8548323c)


## Read about TCPDUMP tool [use manual page]. Answer the questions below:
 
### a. Using tcpdump, get the information about the general incoming network traffic with domain names.

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/b2a8bc12-6c31-400c-8abc-eefca34742fe)

__When we run this command, tcpdump will start capturing DNS (Domain Name System) traffic on the specified network interface.  we can see the IP addresses __of the source and destination hosts along with the DNS queries and responses, which may include domain names.

### b. Using tcpdump, get the information about the general incoming network traffic with ip address on specific interface

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/893b61f6-bb03-487f-8043-eb7e015d5489)

__When we run this command, tcpdump will start capturing all incoming network traffic on the specified network interface. The output will display the IP __addresses of the source and destination hosts, along with other information about the packets.


##  Use Wireshark (Latest version) to solve the below scenarios:

### 1. You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information might transferred in it. Analyze the traffic file.

a. Find the data transferred:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/d81397e7-7179-4ca4-93f8-19ef9fab35d5)

_To identify the transferred data, From the wireshark interface it is observed that Someone tried to send information (PING) to unknown IP Address. PING command sends ICMP Packet, In Filter section enter ICMP to list only the ICMP Packets._

b. Find the source and destination IP of that log:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/6e592646-c5ec-4253-8960-d0ec3dc422e5)

_To identify the source and destination address--> navigate towards the bottom left panel and click the internet protocol version 4 dropdown._

c. Find the Data length (Bytes) and verify the checksum status on destination.

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/58faa95f-1d79-4cde-a533-6c4c526813f7)

## 2. Now you have found that some kind of file has been downloaded by insider in unencrypted web traffic. Your task is to:

a. Find the name and type of file:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/795a2113-d332-48f7-a20d-13dddbea86bf)

The unencrypted web traffic can be identified if we search for any of the HTTP packets. 

b. Export that file from that web traffic, then analyze the file for any secret information:

_To Export the file click on File in Left top corner->Click Export Objects->HTTP._
_A New Box will open HTTP Object List, There we can preview the image and download it. _

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/8992cb85-6bf1-49ca-9a8d-814f5619cf74)

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/f8e651f2-9a5a-4fb1-bf73-f2c7dc46f161)


 c. Find the hostname in which the file is stored:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/8992cb85-6bf1-49ca-9a8d-814f5619cf74)


## 3. Based upon their activities, auditing team has started investigation against them and found that the insider passed some sensitive information via call to someone. The traffic has been captured.

a. Analyze the traffic and find those conversations and extract the sensitive information in it:

To Analyze traffic in call we can use VOIP CALLS Options in Telephony Column and we can search for SIP Protocol in Filter Column as this protocol is used in voice communication.

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/f1440ad2-3ad4-4620-a0cb-38ad02fa8248)

> **2. Click telephony and select VOIP calls:**

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/9a1ec988-1fe7-4938-8b1b-5f4dd50537ae)

> **3. To play the VoIP Call Uncheck the Limit Display Filter, Click Play Stream. **

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/318bb385-ca29-404c-ae1e-10a708ced3d2)


b. Find the call-ID when the status of the call is ringing.

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/f5798943-39a6-45cb-9307-ec0487d89f07)


## 4. On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic and find the details about native Bluetooth adapter.

a. Analyze the captured WPA handshake from this traffic and report in detail about it to your administrator.

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/01abd63b-1776-4273-9bab-8d625b1c1791)

b. Geo locate all the endpoint of wireless devices:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/b5239189-35f7-4578-88d5-512f8dec9cb1)

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/a50cf22e-d9c6-4b09-a754-2874ae558bf3)




c. Analyze the protocol level information transfer between wireless devices:

![image](https://github.com/adithya-9801/Assignment_2/assets/103358857/016075d1-94e6-426f-a2f9-4a878ce532d6)






