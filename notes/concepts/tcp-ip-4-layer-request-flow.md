# TCP/IP 4-Layer Request Flow (End-to-End)

## One-Line Summary
A request goes down four layers at the sender (encapsulation), across hops, then up four layers at the receiver (decapsulation).

## Core Idea
Each layer has a specific job: Application gives meaning, Transport gives delivery behavior, Internet gives routing, Link gives next-hop delivery. Routers mostly change only Link framing per hop and update a few Internet Protocol (IP) fields like Time To Live (TTL).

## How It Works (Source -> Hop 1 Router -> Destination)
### Example setup
- Source: phone requesting a web page
- Hop 1: home router
- Destination: web server
- Request type: Hypertext Transfer Protocol Secure (HTTPS)

### At Source (Sender)
1. **Application layer**: Browser creates request bytes (for example, HTTP GET).
2. **Transport layer (TCP)**: Adds source/destination port, sequence info, checksum.
3. **Internet layer (IP)**: Adds source/destination IP address, protocol field, TTL.
4. **Link layer (Wi-Fi/Ethernet)**: Adds local frame header with next-hop Media Access Control (MAC) address (router MAC), sends frame.

### At Hop 1 Router
1. **Link in**: Removes incoming link header/trailer.
2. **Internet (IP)**: Reads destination IP, decrements TTL, picks next hop from routing table.
3. **Link out**: Wraps the same IP packet in a new outgoing link frame for the next hop.
4. **Transport/Application**: Not processed for normal forwarding.

### At Destination (Receiver)
1. **Link layer**: Accepts frame addressed to its MAC, strips link header.
2. **Internet layer**: Destination IP matches local host, passes payload to TCP.
3. **Transport layer (TCP)**: Validates checksum, orders bytes, maps destination port to server process.
4. **Application layer**: Web server reads request and sends response.

### Return path
Response uses the same 4-layer logic in reverse direction.

## Common Interview Usage
- Explain why link headers change at every hop but destination IP stays end-to-end.
- Explain why routers do not normally process TCP sequence numbers.
- Explain where packet loss, reordering, or wrong-port issues are handled.

## Key Tradeoffs
| Layer | What It Optimizes | If Missing/Wrong |
|---|---|---|
| Application | Meaning and business logic | Request misunderstood |
| Transport | Reliability/ordering/ports | Data loss or wrong process delivery |
| Internet | End-to-end routing | Packet cannot reach destination network |
| Link | Next-hop transfer on local medium | Frame never reaches next router/host |

## Gotchas / Common Mistakes
- "IP sends directly to destination each hop": actually link sends to next hop each hop.
- "Router unwraps all layers": router usually only processes Link + IP for forwarding.
- "TCP and IP are the same job": TCP is end-to-end delivery behavior; IP is addressing/routing.
- Mixing destination IP and destination MAC: IP is end host identity, MAC is local-link neighbor identity.

## Key Numbers
- Typical Ethernet Maximum Transmission Unit (MTU): 1500 bytes
- Typical Internet Protocol version 4 (IPv4) base header: 20 bytes
- Typical Transmission Control Protocol (TCP) base header: 20 bytes
- Typical User Datagram Protocol (UDP) header: 8 bytes
- Time To Live (TTL) decreases by 1 per router hop

## Follow-Up Questions Interviewers Ask
1. What exactly changes at each router hop?
2. Why is destination MAC different from destination IP?
3. What is encapsulation vs decapsulation?
4. At what layer do retries happen for TCP?
5. Why can a packet reach host IP but still fail the request?
