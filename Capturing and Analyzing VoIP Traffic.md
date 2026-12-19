# Capturing and Analyzing VoIP Traffic with Wireshark

## What is this project?

VoIP (Voice over IP) means making phone calls over the internet. A VoIP call uses two kinds of packets:

- **SIP** sets up the call. It works like dialing, ringing, and hanging up (`INVITE`, `200 OK`, `BYE`).
- **RTP** carries the actual voice in many small packets.

In this project, I used **Wireshark** to find the SIP and RTP packets in a VoIP call, read their details, and play the call back.

## Tools Used

- Kali Linux
- Wireshark
- Sample capture: `SIP_CALL_RTP_G711` (from the Wireshark SampleCaptures wiki, "SIP and RTP" section)

## Steps

1. **Opened the sample capture** in Wireshark: `File > Open > SIP_CALL_RTP_G711`

2. **Filtered VoIP traffic** using:
   ```
   sip || rtp
   ```

3. **Looked at the SIP packets.** I found the `INVITE` packet and expanded **Session Initiation Protocol** to see who called whom and the call details.

4. **Looked at the RTP packets.** I used the filter `rtp`, clicked a packet, and expanded **Real-Time Transport Protocol**.

5. **Checked the calls list:** `Telephony > VoIP Calls`

6. **Played the call back:** selected the answered call and clicked **Play Streams**, then **Play**.

## Results

### RTP packet details (packet 499)

| Field | Value |
|-------|-------|
| Payload type (codec) | ITU-T G.711 PCMA (8) |
| Sequence number | 1 |
| Timestamp | 160 |
| SSRC (stream ID) | 0xd2bd4e3e |
| Source | 200.57.7.204 (port 8000) |
| Destination | 200.57.7.196 (port 40376) |
| Packet size | 214 bytes |

RTP packets flow between `200.57.7.204` and `200.57.7.196` in both directions. This means voice was sent both ways, so both people were talking.

### VoIP Calls window

Wireshark found 3 calls in the capture:

| Protocol | Duration | Packets | State | Meaning |
|----------|----------|---------|-------|---------|
| SIP | 0 sec | 3 | CALL SETUP | Call attempt that only reached the INVITE stage |
| MGCP | 15 sec | 18 | RINGING | A different protocol, only ringing |
| SIP | 8 sec | 5 | IN CALL | The answered call (INVITE, then 200 OK) |

The answered call shows **IN CALL** because the capture ends before a `BYE` message hangs up the call.

### Playback

I selected the answered call, clicked **Play Streams**, and pressed **Play**. The call audio played successfully. This shows that Wireshark can rebuild the voice from the RTP packets.

## What I Learned

- SIP sets up the call and RTP carries the voice.
- The `sip || rtp` filter shows only VoIP traffic.
- An RTP packet shows the codec, sequence number, timestamp, and stream ID.
- Sequence numbers go up by 1 for each packet, so a missing number means a lost packet.
- Wireshark's **VoIP Calls** window lists each call and its state, and can play the audio. The call played back successfully.

## Note

In a real network, you would look at **packet loss** and **jitter** (uneven packet timing) to judge call quality. Many lost packets or high jitter makes a call choppy.