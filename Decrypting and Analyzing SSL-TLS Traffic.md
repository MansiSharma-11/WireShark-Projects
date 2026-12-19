# Decrypting SSL/TLS Traffic with Wireshark

## What is this project?

When you visit a website using HTTPS, the data between your browser and the website is **encrypted** (scrambled). Anyone watching the network can see the data moving, but cannot read it.

In this project, I used **Wireshark** to **unlock (decrypt)** a recorded HTTPS session using the website's **private key**. After that, I could read the actual requests and replies.

**Simple example:** Think of HTTPS as letters sent in locked boxes. The private key is the key to open the boxes. Wireshark uses that key to open them so I can read what is inside.

## Tools Used

- Kali Linux
- Wireshark
- Sample files: `rsasnakeoil2.cap` (the recording) and `rsasnakeoil2.key` (the private key)

## What I Did (Step by Step)

1. **Downloaded the sample files** and extracted them.
   ```bash
   mkdir -p ~/tls-lab && mv ~/Downloads/snakeoil2_070531.tgz ~/tls-lab/
   cd ~/tls-lab && tar -xzvf snakeoil2_070531.tgz
   chmod 644 rsasnakeoil2.key rsasnakeoil2.cap
   ```

2. **Opened the recording** in Wireshark (`File > Open`). At first, the data was unreadable.

3. **Found the server's IP address.** I used the filter `tls.handshake.type == 1` (this shows the Client Hello packet). The **Destination** is the server. Here it was `127.0.0.1` on port `443`.

4. **Added the private key** in Wireshark:
   `Edit > Preferences > Protocols > TLS > RSA keys list`

   | Field | Value |
   |-------|-------|
   | IP address | `127.0.0.1` |
   | Port | `443` |
   | Protocol | `http` |
   | Key file | `rsasnakeoil2.key` |

5. **Filtered the decrypted traffic** using `tls && http`.

6. **Followed the full conversation** using right-click, then `Follow > TLS Stream`.

## Results

Wireshark decrypted **22 out of 58 packets**. This gave me **11 readable HTTP requests and replies**.

| Page Requested | Server Reply | Meaning |
|----------------|--------------|---------|
| `/` | 200 OK | Page found |
| `/icons/jhe061.png` | 200 OK | Page found |
| `/icons/debian/openlogo-25.jpg` | 404 Not Found | File missing |
| `/icons/apache_pb.png` | 404 Not Found | File missing |
| `/favicon.ico` | 404 Not Found | File missing |
| `/test` | 301 Moved Permanently | Redirected to `/test/` |
| `/test/` | 200 OK | Page found |
| `/test2/` | 200 OK | Page found |
| `/icons/back.gif` | 200 OK | Page found |
| `/icons/blank.gif` | 200 OK | Page found |
| `/test3/` | 404 Not Found | File missing |

## What I Learned

- Encrypted traffic can be read if you have the correct private key.
- Wireshark can show the full request and reply inside an HTTPS session.
- HTTP status codes tell what happened: **200** = success, **301** = redirect, **404** = not found.
- Security analysts use this to troubleshoot problems and check what data is being sent.

## Problem I Faced and Fixed

Wireshark showed an error: *"File does not exist or access is denied."*

**Fix:** The key file had strict permissions. I ran `chmod 644` on the file and selected it using the **Browse** button instead of pasting the path.

## Limitation

This method works only for **older RSA key exchange** connections (`TLS_RSA_*`).

Modern connections (**TLS 1.3, ECDHE, DHE**) create a new temporary key for every session. This is called **forward secrecy**. The server's private key alone cannot decrypt them.

For those, you need the browser's session key file (`SSLKEYLOGFILE`). It goes in:
`Edit > Preferences > Protocols > TLS > (Pre)-Master-Secret log filename`