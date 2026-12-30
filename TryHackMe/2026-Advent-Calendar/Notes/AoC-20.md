# Casing the Joint
## Introduction 
It's Week 3 of Advent of Cyber 2026, and Wareville is dark. Techo has seized the town's power grid control server and locked down access, cutting electricity to thousands of homes right before the holidays. McSkidy and Echo are done playing defence. It's time to hit back.

Before she can do anything, she needs to know what she's up against. The seized server is live on the network, and somewhere on it is a control channel — a hidden port the Bandits are using to maintain access to the grid. Find that channel and you've found the way back in. This room is step one of McSkidy's offensive: casing the joint.

You're running McSkidy's recon. Let's map the grid.

Learning Objectives
By the end of this room, you'll be able to:

- Run a basic TCP port scan with nmap and interpret the results
- Use `-p-` to scan all 65535 TCP ports
- Detect service names and version strings with `-sV`
- Grab a raw service banner using netcat (`nc`)
- Run a UDP scan with `nmap -sU` and understand why it behaves differently
- Perform a port knock sequence to open a gated TCP port

## A Knock Before Christmas
Port scanning is the art of finding out which doors on a target machine are open and what's listening behind them.

Nmap (Network Mapper) is the industry-standard tool for this. It sends packets to each port and watches for responses that indicate whether a port is open, closed, or filtered.

When McSkidy cases a target, she works through the ports methodically: default scan first, then dig into what she finds. That's the workflow we'll follow here.

### Step 1: The Default TCP Scan
Start with a basit `nmap` scan against the power grid: 
```
nmap [POWERGRID_SERVER_IP]
```
Nmap scans the 1000 most commonly used TCP ports by default. The output is a list of open ports and a guess at the service behind each one based on well-known port assignments. 

We see four:
| PORT | STATE | SERVICE |
|---|---|---|
| 22/tcp | open | ssh |
| 80/tcp | open | http |
| 3000/tcp | open | ppp |
| 8080/tcp | open | http-proxy |

There are an additional 64535 ports that can be scanned with the addition of `-p-`:
```
nmap -p- 10.66.164.204
```
This takes longer but will catch services hiding in unusual spots. 

Now we have the following: 
| PORT | STATE | SERVICE |
|---|---|---|
| 22/tcp | open | ssh |
| 80/tcp | open | http |
| 1225/tcp | filtered | slinksearch | 
| 3000/tcp | open | ppp |
| 8080/tcp | open | http-proxy |

We notice port 1225 appears as filtered. It exists but is behind a firewall rule. That's the control channel. 

### Step 2: Reading the Power Grid Operations Dashboard (Port 80)
We can either open `http://10.66.164.204` in a browser or with `curl`.
The grids own internal status page, now tampered with by the GET Bandits. 

Upon inspection of the page, we find the comment: `<!-  grid relay still broadcasting on UDP 40311, kill it later ->`

This hint lets us know there is UDP service broadcasting on port 40311. 

### Step 3: Service and Version Detection on Port 8080
Nmap can show what is actually running there or which version with `-sV`.  

We can run this on a single port 8080:
```
nmap -sV -p- 8080 10.66.164.204
```
The outputwill show the version string:
| PORT | STATE | SERVICE | VERSION | 
|---|---|---|---|
| 8080/tcp | open | http | GridManager 1.6.1 |

>You can also run this against all ports by not specifying a port. It takes longer but will provide the servives of all found ports. 

GridManager is the grid's own management software. This one is running on an old version. A pentester will run checks for known vulnerabilites for old software. Techo likely found a CVE for GridManager 1.6.1. 

### Step 4: Banner Grabbing Port 3000 with Netcat
Version detection with `-sV` works by sending standardised probes. Banner grabbing is the raw alternative: you connect directly to a port and read whatever the service sends back the moment you connect. To do this we use netcat:

```
nc [MACHINE_IP] [PORT_NUMBER]
```

nc port 3000 provides Techo's daemon banner:
```
+--------------------------------------------------+
|                 Techo-Relay v3.1                 |
+--------------------------------------------------+
|  Crew-only comms daemon.  If you are reading     |
|  this, you are either one of us or you are       |
|  very much not supposed to be here.              |
|                                                  |
|  Credentials dumped from comms relay:            |
|  FLAG: THM{b4nd1t_c0mms_l3ak3d}                  |
|                                                  |
+--------------------------------------------------+
```

### Step 5: UDP Scanning the Grid Relay Beacon (Port 40311)
Everything so far has been TCP. UDP (User Datagram Protocol) works differently: it's connectionless, so there's no handshake. When Nmap sends a UDP probe and gets no reply, it can't tell whether the port is open and silent or simply not there. So, UDP scanning is slower and the results are less definitive than TCP.

To send raw UDP probes, you'll need elevated privileges. Scan the specific port the dashboard told us about:
```
sudo nmap -sUVC -p 40311 10.66.164.204
```
Breakdown: 
`U` - puts nmap into UDP mode.
`V` - starts service versioning.
`C` - runs default scripts to aid in fingerprinting the service.

The response contains the port-knock sequence, three port numbers, in a specific order. It also tells us what port opens if you knock correctly.

### Step 6: Port Knocking to Open Port 1225
Port knocking is a firewall technique where a specific sequence of connection attempts to closed ports triggers a firewall rule that temporarily opens a new port. The firewall daemon watches silently for the pattern. When it sees the right ports hit in the right order, it opens the gated port for your IP address only.

The Grid Relay Beacon gave you the sequence: 24, 12, 2026. To knock in exactly that order:
```
nmap -Pn -n -p 24 10.66.164.204 && nmap -Pn -n -p 12 10.66.164.204 && nmap -Pn -n -p 2026 10.66.164.204
```
Breakdown: 
`&&` - runs each command stricktly in order
`-Pn` - skips host discovery
`-n` - skips DNS resolution to allow each scan to complete almost instantly

The full sequence is expected in its specific order and within a tight window. If your scans are slow they can time out before the last knock lands. If they are out of order the knock fails and the port stays shut.

### Step 7: Connecting to Port 1225 - The Way In
We verify the port opened: 
```
nmap -p 1225 10.66.164.204
```
Output: 
| PORT | STATE | SERVICE | 
|---|---|---|
| 1225/tcp | open | slinkysearch |

We now netcat to 1225: 
```
+--------------------------------------------------+
|    *** TECHO'S RELAY UNLOCKED - ACCESS OK ***    |
|                                                  |
|   You found the way in.                          |
|   Techo did not expect anyone left               |
|   in town to come knocking.                      |
|                                                  |
|   Here is your proof of access:                  |
|   FLAG: THM{f0und_th3_w4y_1n}                    |
|                                                  |
|   Next stop: take back the grid.                 |
|         -- keep going, McSkidy                   |
+--------------------------------------------------+
```
This is Techo's control channel into the power grid, the hidden port they're using to maintain their grip on the system. You've found the way in.

### Section Questions: 
How many TCP ports were open on the initial nmap scan? **4**

What version string does the service on port 8080 report? **1.6.1**

What flag does the Techo-relay service on port 3000 reveal in its banner? **THM{b4nd1t_c0mms_l3ak3d}**

What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? **24,12,2026**

Which TCP port opens after a successful knock? **1225**

What is the final flag from the uncovered service? **THM{f0und_th3_w4y_1n}**

