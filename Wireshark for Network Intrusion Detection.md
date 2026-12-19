# Wireshark for Network Intrusion Detection

## What is this project?

An intrusion is when something bad gets onto a network and starts talking to the attacker. In this project, I used **Wireshark** to look through a recorded network capture, find the infected computer, find the suspicious server it contacted, and read what it sent.

## Tools Used

- Kali Linux
- Wireshark
- Sample capture: "Lumma in the Room-ah!" (2026-01-31) from malware-traffic-analysis.net

## The Scenario

A security alert named **ET MALWARE Lumma Stealer Victim Fingerprinting Activity** fired on traffic from `153.92.1.49` over TCP port 80, on 2026-01-27 at 23:05 UTC. The task was to find the computer that triggered it and see what happened.

## Steps

1. **Opened the capture** (51,181 packets) in Wireshark.
2. **Checked the big picture:**
   - `Statistics > Protocol Hierarchy` showed that only 16 packets were plain HTTP. That is a small place to search.
   - `Statistics > Conversations` showed that almost all conversations came from `10.1.21.58`.
3. **Filtered all web traffic:**
   ```
   http
   ```
4. **Isolated the alert's traffic** by looking for requests to `153.92.1.49`.
5. **Read the packet details** (Ethernet, IP, TCP, and HTTP sections) for the suspicious requests.
6. **Followed the TCP stream** (right-click a packet, then `Follow > TCP Stream`) to read the full conversation.

## Results

| Item | Answer |
|------|--------|
| Infected computer's IP | `10.1.21.58` |
| MAC address | `00:21:5d:c8:0e:f2` |
| Suspicious IP and port | `153.92.1.49` on port `80` |
| Suspicious domain | `whitepepper.su` |
| Server software | nginx/1.29.1 |
| Time of the traffic | 2026-01-27 at about 23:05 UTC |

## What I Found in the Traffic

The infected computer made these requests to `whitepepper.su`:

| Packet | Time (seconds) | Request |
|--------|----------------|---------|
| 24500 | 95.3 | `GET /api/set_agent?id=...&token=...&agent=Chrome` |
| 24601 | 96.3 | `POST /api/set_agent?...&act=log` (about 8 KB sent) |
| 24614 | 96.5 | `GET /favicon.ico` (404 Not Found) |
| 25270 | 103.2 | `GET /api/set_agent?id=...&agent=Edge` |
| 25286 | 103.6 | `POST /api/set_agent?...&act=log` |
| 25298 | 103.8 | `GET /favicon.ico` (404 Not Found) |

Key points:

- **Registration.** The GET request sent an ID and a token in the URL, which looks like the computer registering itself with the server.
- **Fingerprint data sent out.** The POST body (8,023 bytes) held browser and system details: platform, Chrome version, language, CPU cores, graphics card, screen size, fonts, plugins, and a canvas fingerprint. This matches the alert name, "Victim Fingerprinting Activity." I did not see passwords or files in the data.
- **The same steps repeated** about 8 seconds later, using the same ID but with `agent=Edge` in the URL.
- **Not a normal website.** The `/api/set_agent` path is unusual, and `favicon.ico` returned 404.
- **Plain HTTP.** The traffic used port 80, so the content was readable without decrypting anything.

Other traffic in the capture, such as `connecttest.txt` and requests to `clients2.google.com`, was normal Windows and browser background activity.

## What I Learned

- How to find the infected computer by starting from a known suspicious IP.
- How `Statistics > Protocol Hierarchy` and `Conversations` narrow down a large capture quickly.
- How to separate normal background traffic from suspicious traffic.
- How Follow TCP Stream shows exactly what a computer sent out.
- Indicators of compromise (IOCs) from this case: the IP `153.92.1.49`, the domain `whitepepper.su`, the `/api/set_agent` path, and the repeated GET and POST pattern.

## Limitations

- I did not find the DNS lookup for `whitepepper.su`, so I do not know how the computer reached the site.
- I did not check the large transfer to `104.21.46.67`, so I can not say whether it is related.
- The alert name points to Lumma Stealer, but this capture alone only shows the fingerprinting activity.

## Safety

Malware captures can contain real malware. I used Kali Linux, and I did not run or open anything extracted from the capture.