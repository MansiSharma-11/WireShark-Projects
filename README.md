# Analyzing HTTP Traffic with Wireshark

![Banner](Images/banner.png)

A hands-on SOC analyst project: capture live network traffic, filter it down to HTTP, inspect a request and its response, and examine the payload using Wireshark.

## Table of Contents

- [Introduction](#introduction)
- [Why Analyze HTTP Traffic?](#why-analyze-http-traffic)
- [Objectives](#objectives)
- [Prerequisites](#prerequisites)
- [Lab Setup and Tools](#lab-setup-and-tools)
- [Exercises](#exercises)
  - [Exercise 1: Capture HTTP Traffic](#exercise-1-capture-http-traffic)
  - [Exercise 2: Filter HTTP Traffic](#exercise-2-filter-http-traffic)
  - [Exercise 3: Analyze the HTTP Request](#exercise-3-analyze-the-http-request)
  - [Exercise 4: Analyze the HTTP Response](#exercise-4-analyze-the-http-response)
  - [Exercise 5: Extract and Examine Payload Data](#exercise-5-extract-and-examine-payload-data)
- [Findings: What a SOC Analyst Would Look For](#findings-what-a-soc-analyst-would-look-for)
- [Conclusion and Key Takeaways](#conclusion-and-key-takeaways)

## Introduction

As a SOC analyst, it's important to understand how packets flow across a network and how to investigate them using Wireshark.

In this project, I captured and analyzed HTTP traffic using Wireshark. I set up a packet capture, filtered for HTTP traffic, examined an HTTP request and response, and extracted the payload data. This analysis is crucial for understanding web communication, identifying potential security issues, and investigating anomalies in network traffic.

## Why Analyze HTTP Traffic?

HTTP is one of the most common protocols on any network, and it sends data in plain text. Anyone who can see the traffic, whether a network defender or an attacker, can read URLs, headers, form submissions, and even login credentials without needing to decrypt anything.

For a SOC analyst, HTTP analysis is a foundational skill because threats like command-and-control callbacks, suspicious downloads, and data exfiltration often leave visible traces in web traffic. Although most sites now use HTTPS, plain HTTP is still common in internal networks and legacy systems. Learning its request and response structure also helps you understand what HTTPS carries inside its encrypted tunnel.

## Objectives

- Capture live network traffic with Wireshark
- Filter the capture to show only HTTP traffic
- Analyze an HTTP request and its matching response
- Follow the TCP stream to examine the payload data

## Prerequisites

- Basic understanding of networking concepts
- Wireshark installed on your computer
- A web browser for generating HTTP traffic

## Lab Setup and Tools

I ran this project in a virtual lab on my own machine.

| Component | Details |
|---|---|
| **Operating System** | Kali Linux 2026.4 (VirtualBox VM) |
| **Wireshark Version** | 4.6.10 ([download](https://www.wireshark.org/download.html)) |
| **Network Interface** | `eth0` |
| **Web Browser** | Firefox 153.0 |

## Exercises

### Exercise 1: Capture HTTP Traffic

**Steps**

1. Opened Wireshark. The welcome screen listed the available interfaces.
2. Selected `eth0`, the interface connected to the internet.
3. Clicked the blue shark fin icon to start the capture.
4. Opened Firefox and browsed to `google.com` to generate traffic.
5. Let the page load, then clicked the red square icon to stop the capture.

**Result:** The capture collected 22,766 packets. Most of it was encrypted traffic (HTTPS, QUIC, and TLS), and only a handful of packets were plain HTTP.

![Wireshark welcome screen with eth0 selected](Images/01-welcome-screen.png)

![Live capture in progress](Images/02-live-capture.png)

---

### Exercise 2: Filter HTTP Traffic

**Steps**

1. Clicked the display filter bar at the top of Wireshark.
2. Entered the filter `http` and pressed Enter.

**Result:** Wireshark hid the noise and showed only 6 HTTP packets out of 22,766. These were three request and response pairs, so the conversations were easy to find.

![http filter applied](Images/03-http-filter.png)

---

### Exercise 3: Analyze the HTTP Request

**Steps**

1. Located a `GET` request (packet 3218) in the filtered list.
2. Clicked it to open the packet details pane.
3. Expanded the **Hypertext Transfer Protocol** section.

**What I observed**

- **Request line:** `GET /success.txt?ipv6 HTTP/1.1`
- **Host:** `detectportal.firefox.com`
- **User-Agent:** `Mozilla/5.0 (X11; Linux x86_64; rv:153.0) Gecko/20100101 Firefox/153.0`, which identifies the browser as Firefox on Linux
- **Other headers:** `Accept-Language: en-US`, `Accept-Encoding: gzip, deflate`, `Connection: keep-alive`, and `Cache-Control: no-cache`
- **Full request URI:** `http://detectportal.firefox.com/success.txt?ipv6`
- **Transport:** The request went over TCP to destination port 80, the standard HTTP port.

![Expanded GET request](Images/04-http-request.png)

*The HTTP layer shows the method, host, URL, and User-Agent, which tell an analyst who is talking to whom and what they asked for.*

---

### Exercise 4: Analyze the HTTP Response

**Steps**

1. Found the response that matched my request (packet 3229).
2. Clicked it and expanded the **Hypertext Transfer Protocol** section.

**What I observed**

- **Status line:** `HTTP/1.1 200 OK`, meaning the server accepted the request and returned the content
- **Content-Type:** `text/plain`
- **Content-Length:** 8 bytes
- **Server:** `Varnish`, a caching server commonly used in front of websites
- **Connection:** `close`, so the server closed the connection after replying
- **Date:** `Fri, 04 Dec 2026 11:41:22 GMT`
- **Cache headers:** `X-Cache: MISS`, `X-Cache-Hits: 0`, and `Cache-Control: public, must-revalidate, max-age=0, s-maxage=3600`
- **Payload:** 8 bytes of plain text, the word `success`
- **Response time:** The server replied 0.001271 seconds after the request (Wireshark's "Time since request" field).

I also saw a `301 Moved Permanently` response to my request for `google.com`. This is a redirect: the server told Firefox the page had moved and to request it at a new address, here the secure HTTPS version.

![Expanded HTTP response](Images/05-http-response.png)

*The response shows the status code, server details, and content type, which tell an analyst whether the request succeeded and what kind of data came back.*

---

### Exercise 5: Extract and Examine Payload Data

**Steps**

1. Selected the `200 OK` response (packet 3229).
2. Right-clicked it and chose **Follow > TCP Stream**.
3. Reviewed the stream window, which applied the filter `tcp.stream eq 9` and showed the request and response together as readable text.

**What I observed**

- **Color coding:** Red text is the client's request and blue text is the server's response. The footer showed 1 client packet and 1 server packet, 686 bytes in total.
- **Request (red):** `GET /success.txt?ipv6` to `detectportal.firefox.com`, with the Firefox User-Agent and `Accept` headers.
- **Response (blue):** `HTTP/1.1 200 OK` with the headers seen in Exercise 4.
- **Payload:** The body at the bottom was the single word `success`, the same 8 bytes noted in Exercise 4.

![Follow TCP Stream window](Images/06-follow-tcp-stream.png)

*Following the stream puts the whole request and response in one readable view, with the payload at the very bottom.*

Because this was plain HTTP, everything was readable without any decryption. If this had been a login form or a file download, the credentials or file contents would have been just as visible to anyone on the network.

## Findings: What a SOC Analyst Would Look For

The 6 HTTP packets in my capture were three request and response pairs:

- Two `GET /success.txt` requests (IPv6 and IPv4) from Firefox's captive portal check, both answered with `200 OK`
- One `GET /` request to `142.250.207.142`, a Google address, from my visit to `google.com`. It was answered with `301 Moved Permanently`, redirecting the browser to the HTTPS version of the site.

All of this was normal traffic. I found no credentials, POST requests, or file downloads. Only 6 of 22,766 packets (about 0.03%) were HTTP. The Google redirect shows why: once the browser was sent to HTTPS, everything after that was encrypted and unreadable in Wireshark.

In a real investigation, I would watch for:

- Unusual or tool-based user agents (such as `curl` or `python-requests`)
- Unexpected POST requests sending data out
- Credentials sent in cleartext
- Suspicious file downloads, such as `.exe`, `.zip`, or `.ps1` files
- Requests to unfamiliar hosts or unexpected content types

## Conclusion and Key Takeaways

By completing these exercises, I learned how to capture, filter, and analyze HTTP traffic with Wireshark. The main takeaways are:

- Display filters make large captures manageable
- Request and response headers show how a client and server communicate
- Following the TCP stream reveals the full conversation, including the payload
- Recognizing normal background traffic helps analysts focus on what is truly suspicious

These skills are essential for understanding web communication, troubleshooting network issues, and performing security investigations as a SOC analyst.

## Repository Structure
 
```
WireShark-Projects/
├── README.md
└── Images/
    ├── banner.png
    ├── 01-welcome-screen.png
    ├── 02-live-capture.png
    ├── 03-http-filter.png
    ├── 04-http-request.png
    ├── 05-http-response.png
    └── 06-follow-tcp-stream.png
```