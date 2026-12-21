# Who Turned Out the Lights?

## Brief

Just before the town went black, McSkidy's SOC did one last useful thing. It recorded. Every message that crossed the network in those final minutes got saved to a file, a packet capture, sitting on the desktop in front of her right now.

### Goals

- Use a display filter to cut a busy capture down to only the traffic that matters.
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us.
- Spot an attacker's signature repeated across many packets.

### Clues Provided

Within the `artefacts` folder we find both `training.pcapng` and `blackout.pcapng`.

## Walkthrough

### Step 1: Open the capture

The machine's desktop lists the `artefacts` folder. Opening it and double-clicking `blackout.pcapng` opens it in Wireshark.

### Step 2: Filter to HTTP traffic

The short tutorial points us toward two things before we start: filtering by `HTTP` traffic, and searching for `<!-- fill in the exact term or string the tutorial gave here -->`.

Applying the `http` display filter immediately surfaces a packet with "blackout" in it. The packets surrounding it show an established conversation exchanged between two endpoints.

![Packets surrounding the 'blackout' packet](../images/AoC-15/standout.png)

### Step 3: Identify the attacker's signature

Reviewing the traffic in the preview pane shows a distinctive header: `User-Agent: GET-Bandits/1.0`.

![IP and User-Agent](../images/AoC-15/get-bandits-found.png)

### Step 4: Follow the HTTP stream

Packet 79 carries an `Authorization` header with the credentials `gridops:black0ut`. Following the HTTP stream for this `POST /admin/blackout HTTP/1.1` request reconstructs it in full and confirms the Wareville Power Grid's status changed to `OFFLINE`.

![Reconstructed blackout request](../images/AoC-15/blackout.png)

Between the User-Agent, the credentials, and the confirmed `OFFLINE` response, we can confidently tie this traffic to the GET Bandits and to the blackout itself.

### Step 5: Pivot to the repeated pattern

The flag isn't in this stream. Returning to the `http` filter and reviewing the surrounding traffic, a second pattern stands out after the blackout is initiated: a series of `checkin?id=#` requests matching the Bandits' IP.

![Second pattern of checkin requests](../images/AoC-15/sus.png)

### Step 6: Recover the flag

Following these individual streams one at a time surfaces the flag.

![Flag found](../images/AoC-15/flag.png)

## Lessons Learned

1. **A display filter turns a flood of packets into a short list.** Filtering to `http` alone cut an unmanageable capture down to the handful of conversations worth reading.
2. **Following a stream beats reading packets in isolation.** The individual packets only hinted at what was happening; following the full HTTP stream is what reconstructed the actual request and its reply.
3. **Plaintext HTTP has no secrets.** The admin credentials and the authorization header were sitting in the stream in the clear, the moment Wireshark decoded it for us.
4. **One indicator leads to the next.** The `GET-Bandits/1.0` User-Agent wasn't the end of the investigation; it became the thing to search for elsewhere in the capture, which is what surfaced the repeated `checkin` pattern.
5. **Repetition is itself a signature.** No single `checkin?id=#` request looked alarming on its own; it was the same request repeating against the same IP that marked it as attacker beaconing rather than normal traffic.
6. **Thoroughness and an open mind matter most when the traffic is unfamiliar.** Patience to review what looks abnormal, rather than stopping at the first promising packet, is what actually turned up the flag.