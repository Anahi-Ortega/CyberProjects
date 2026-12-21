# Who Turned Out the Lights?
## Introduction 
Just before the town went black, McSkidy's SOC did one last useful thing. It recorded. Every message that crossed the network in those final minutes got saved to a file, a packet capture, sitting on the desktop in front of her right now.


`http`, "follow the stream", two lines that mean nothing to her yet. She almost peels it off and bins it in the recycling. Almost.

Little does she know, that grubby sticky note is exactly what she is about to need.

Learning Objectives
By the end of this room, we will be able to:

- Explain what a packet is and what a packet capture actually contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to only the traffic that matters
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us
- Spot an attacker's signature repeated across many packets


## What is Network Traffic
Network traffic is computers sending each other messages.

### Packets, the Envelopes of the Internet
Packet - the chunk data sent from once computer to another, include a to and from address, and small amount of content inside

A single webpage can be comprised of many of these packets, each one sent separately and reassembled at the recieving end. 

This matters because an attacker cannot send a command without it showing up as one or two packes. The instructions to shut down the poewr had to travel across the network as packets which are now captured. 

### IP Addresses, the "From" and "To"
When a packet travels from one computer to another it carries a source IP and  destination IP.

If we ,now the IP address of the Power Grid's control system, we know the GET Bandits' packets are going to that address, we can review traffic that fits those parameters.

### Protocols, the Language Being Stolen
Computers agree on a shared language which is their protocol. Below a few common ones we will encounter: 

| Protocol | What is it for |
|---|---|
| HTTP | Loading web pages and talkingto web-based control panels
| DNS | Turning a name like `vaulthaxor.thm` into an IP address, the network's phone book | 
| TCP | The underlying connectino that carries HTTP (and much more) reliable from one end to the other

Every packet is tagged with the protocol it's using. Wireshark can show that tag directly.

### Packet Captures, the Recording 
Packet Capture (PCAP) - a file that stores every packet that crossed a network during a given window of time, in the exact time it arrived

### Section Questions: 
What do we call a single "envelope" of data sent across a network? **packet**

What piece of information acts like the "from" and "to" address on that envelope? **IP address**

What is the name for a saved recording of network traffic? (Four-letter term) **PCAP**

## Getting Started with Wireshark
### Intro to Wireshark
Wireshark opens a packet capture and lays out every single packet in a list we can actually read. We only need a handful of ideas to get comfortable. 

### Opening the Training Capture
Our screen is separated into three sections: 
1) packet list - one row per packet
2) packet details - everything Wireshark knows about whichever packet we have selected in the packet list
3) packet bytes - the raw data behind that packet (we will ignore for the scope of this room)

A SOC analyst spends most of the time in the packet list and looks in the packet details when we need a closer look.

We can open the `training.pcapng` file and review the affects of selecting any packet from the list. We can observe how this affect the other two panels and click around the GUI for exploration. 

### Reading the Packet List
The coloumn headings of the packet list: 
| Coloumn | What it tells us | 
|---|---|
| No. | The packet's position in the capture | 
| Time | When it was captured, relative to the start of the recording | 
| Source | The IP address that sent the packet  | 
| Destination | The IP address the packet was sent to | 
| Protocol | What language the packet is speaking | 
| Info | A short, human-readable summary of what the packet is doing | 

### Filtering out the Noise 
The display filter bar can reduce the amount of information presented to us according to our input. We can utilize very simple filters such as `http` or builds more specific ones. 

### Reading a Full Conversation
A single packet is only a slice of the network traffic's converstion. It can take several exchanges and several packets to get the full picture. 

We can right click any one HTTP request then select `Follow > HTTP Stream` and a window with the entire conversation is reassmbled and presented to us so we are not tracking down every individual packet. 

### A Header Worth Knowing 
`User-Agent` - a header which identifies which program sent it   
Ex. `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36`

Some attackers may not bother or simply forget to imitate a real browser and leave a distictive user-agent behind. 

### Reading Login Details in the Packet Details Pane
Note every login sends its passwods as a plain form. Some store it inside a request header called `Authorization`. We can search for these types of 
`http.request.uri == "/login"`

### Section Questions: 
Which display filter shows only web (website) traffic? **http**

In the packet list, which column tells us which computer a packet was sent to? **Destination**

Using Follow HTTP Stream on the training file, what single word appears in the page title? **welcome**

The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in? **townhall:gingerbread**

## Practical: Catching the GET Bandits 
### Investigate the Blackout
Now that we know the basics, we can take a look at the night the lights went out.

### The Last Thing McSkidy's SOC Recorded
Somewhere in the `blackout` file are the packets the GET Bandits sent to switch the town's power out. In those packets will be a source.

### Same Tools, New Case
Open blackout.pcapng inside the artefacts folder, and let us find out what the bandits did not think anyone would ever read.

### Section Quetions: 
What User-Agent is the attacker using on their requests? **GET-Bandits/1.0**

What page did the attacker request to cut the power? **/admin/blackout**

What credentials did the attacker use to log into the Wareville Power Grid admin page? **gridops:black0ut**

Following the streams, what flag did you find? **THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}**


## Conclusion
We opened a real packet capture, filtered out the noise, followed a conversation from start to finish, and used one repeated signature to spot an attacker hiding in plain sight. That is the same core workflow a SOC analyst uses on their first day and on their thousandth.

We can now:

Explain what a packet, an IP address, and a packet capture are
Open a capture in Wireshark and read the packet list
Filter a busy capture down to the traffic that matters
Follow a stream to read a full conversation in plain text
Read a decoded Authorization header without needing to decode anything ourselves
Spot a repeated signature shared across an attacker's traffic
Back in Wareville, McSkidy has what she needs. The repeated signature in the GET Bandits' traffic is now unmistakable, and on her one working monitor, the Power Grid's status finally flickers from red toward green. The lights are not back on yet, but for the first time since the blackout began, she has a lead she can act on.