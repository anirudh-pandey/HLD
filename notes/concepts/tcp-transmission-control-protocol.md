# TCP (Transmission Control Protocol)

## One-Line Summary
Guarantees reliable, in-order data delivery over unreliable networks by using sequence numbers, acknowledgments, and retransmission—sacrificing latency for certainty.

---

## Core Idea
IP (Internet Protocol) is unreliable (packets lost, duplicated, out-of-order). TCP wraps IP with three guarantees: **reliability** (all bytes arrive), **ordering** (correct sequence), **flow control** (no buffer overflow). Trades speed for certainty—why critical data uses it (payments, messages) vs. speed-sensitive apps use UDP (video, gaming).

---

## How It Works: The Three-Way Handshake

**Handshake goal:** Both endpoints confirm they can reach each other and are ready.

```
Client → SYN(seq=100)
         ← SYN-ACK(seq=300, ack=101)
         → ACK(seq=101, ack=301)
```

- **Client SYN:** "Hi, my starting sequence is 100."
- **Server SYN-ACK:** "Got your 100, mine is 300, confirming your 100."
- **Client ACK:** "Got your 300, we're connected."

**Why three-way?** Two-way doesn't confirm server's SYN-ACK reached the client—asymmetric risk. Three-way is symmetric: both know both got the other's initial handshake.

---

## Data Transmission & Reliability

| Component | Role | Interview Importance |
|-----------|------|----------------------|
| **Sequence numbers** | Each byte tagged with ID; receiver detects gaps (loss) and reorders out-of-order packets. | Candidates confuse with packet IDs—it's per-byte, enabling fine-grained loss detection. |
| **Checksums** | Detect corruption (bit flips). Corrupted packet dropped (doesn't retransmit corruption; retransmits loss). | Checksums ≠ prevent loss; they prevent **corrupted** packets. |
| **ACKs (cumulative)** | Receiver says "I got bytes 0-99, send me 100+." One ACK confirms multiple packets. | Most candidates think ACK = "this packet arrived." Actually cumulative—enables fast retransmit. |
| **Duplicate ACKs** | If receiver keeps saying "still waiting for byte 100" after getting 200, 300 bytes, packet was lost. Triggers fast retransmit (don't wait for timeout). | Shows loss detection without timeout—this is the "senior engineer" question. |
| **RTO (Retransmission Timeout)** | Sender waits this long for ACK before resending. Adapts to RTT (Round-Trip Time): RTO = SRTT + 4×RTTVAR. Doubles exponentially on retry (200ms → 400ms → 800ms...) to avoid hammering congested networks. | Why RTO adapts: network RTT varies. Why double: congestion avoidance. |

---

## How It Works: Congestion Control

TCP slows down when it detects packet loss = sign of network congestion.

**Congestion window (cwnd)** = max unacknowledged bytes in flight.

- Network healthy → cwnd grows → throughput increases
- Packet loss detected → cwnd shrinks (often by 50%) → throughput drops
- Why? Fewer packets per second = less queuing at routers = fewer drops

**Common algorithms:**
- **Reno:** Slow start (exponential growth), then linear. On loss: cut window 50%. Historical.
- **Cubic:** Smoother ramp-down than Reno. Default on modern Linux.
- **BBR (Google):** Measures bandwidth and delay, adapts faster. Better for high-loss networks (satellite, cellular).

**Interview example:** "Why does video quality degrade when many users join?" Answer: Shared bottleneck router fills queue → packets drop → TCP cwnd shrinks → throughput falls → adaptive bitrate switches to lower resolution.

---

## Key Variants & When to Use

| Variant | Use Case | Mechanism |
|---------|----------|-----------|
| **TCP Fast Open (TFO)** | Reduce handshake latency (e.g., Chrome, HTTPS) | Send data in SYN packet; skips one RTT; receiver verifies later. |
| **SACK (Selective ACK)** | Retransmit only missing packet, not all after gap | Receiver says "got 100-199 and 300-399, missing 200-299" instead of just "waiting for 200." |
| **Keep-Alive** | Detect dead connections; reuse connections | Periodic empty packets; close if no response. |
| **TCP_NODELAY** | Disable Nagle's algorithm; send small packets immediately | Default: small packets wait (Nagle's) to batch. Disable for low-latency needs (trading throughput). |

---

## Connection Termination: Four-Way Handshake

```
Client → FIN (I'm done)
         ← ACK (got it)
         ← FIN (I'm done too)
         → ACK (bye)
Client waits 2 min (TIME_WAIT) to catch delayed packets from old connection.
```

**TIME_WAIT why:** Prevents packets from old connection (same port, different process) being misinterpreted as new connection. Mitigates fragmented delayed packets still in flight.

---

## Common Interview Questions & Red Flags

**❌ Red flags (= you don't deeply understand TCP):**
- "ACK means one packet arrived" (Actually cumulative)
- "RTO is always 200ms" (Adapts to RTT)
- "Checksum prevents packet loss" (No; prevents corruption; loss is different)
- "TCP is just sending packets and retransmitting" (Ignores congestion control, cwnd adaptation)
- "Duplicate ACKs mean packet arrived twice" (Mean earlier packet likely lost)

**✓ Interview gold:**
- "Cumulative ACKs enable fast retransmit without waiting for timeout"
- "Loss = congestion signal; TCP shrinks cwnd to reduce load"
- "Three-way handshake is symmetric: both confirm both got the other's SYN"
- "Head-of-line blocking: missing packet 100 delays delivery of packets 101+ even though they've arrived" (why QUIC/UDP better for real-time)
- "RTO doubles on retransmit = congestion avoidance, not timeout bug"

---

## Real-World Usage

| System | TCP Use | Why |
|--------|---------|--------|
| **Netflix** | Recommendation engine, billing, metadata | Must not lose or corrupt transaction. Video uses QUIC (UDP-based) to avoid head-of-line blocking. |
| **Uber** | Ride matching, payment, driver assignment | Lost or duplicated ride request = disaster. Uses persistent TCP connections to amortize handshake cost. |
| **Google Search** | HTTPS (all queries) | TFO enabled to reduce latency. BBR congestion control for global performance. |
| **Stripe (payments)** | All payment transactions | Persistent HTTPS connections + idempotent keys (same request ID = same response, no double-charge even if TCP retransmits). |
| **YouTube** | Video streaming | Uses QUIC (not TCP) because TCP's head-of-line blocking causes jitter on out-of-order frames. |

---

## Key Tradeoffs

| Tradeoff | Benefit of TCP | Cost of TCP | When TCP Loses |
|----------|---|---|---|
| Reliability vs. Speed | Guaranteed delivery | Retransmissions add jitter | Real-time video (QUIC wins) |
| In-order delivery | App sees stream as sequential | Head-of-line blocking if packet lost | Video (frame 101 stalls waiting for frame 100 even though arrived) |
| Handshake overhead | Connection security/state setup | 1 RTT (~50ms); TLS adds 2 more | Short-lived connections (REST API calls) |
| Congestion control | Prevents network collapse | Reduces throughput when loss detected | High-loss networks (satellite); BBR / QUIC adapt faster |
| Per-connection state | Endpoint tracking, security | Memory per connection | Millions of opens (DDoS or bursty workloads) |

---

## Gotchas & Common Mistakes

1. **Confuse loss and corruption:** Checksums prevent corruption (packet dropped, retransmitted). Loss is different (packet never reached router)—sequence numbers + ACKs handle loss.

2. **Think ACKs are per-packet:** Cumulative ACKs. ACK 1000 = "got bytes 0-999"; covers many packets. Enables loss inference via duplicate ACKs.

3. **Assume RTO is independent of network:** RTO adapts to RTT + variance. Satellite (RTT ~500ms) has RTO ~2000ms. LAN (RTT ~1ms) has RTO ~10ms. Mismatch = unnecessary retransmissions or timeouts.

4. **Forget about window size:** cwnd = bottleneck. Link capacity = (cwnd × MSS) / RTT. If window is too small, you don't saturate the link. Slow start takes time to grow.

5. **Think "TCP is just for web":** Used for SSH, databases, VoIP signaling, anything needing reliability. HTTP/HTTPS ride on TCP.

6. **Assume persistent connections are always faster:** Yes, amortizes handshake. But long-lived connections risk stale state, require keepalive, consume server memory.

---

## Key Numbers (Memorize for Interviews)

| Metric | Typical Value | Context |
|--------|---|---|
| TCP header size | 20–60 bytes | Min 20; options (SACK, timestamips) add up to 40. |
| Handshake latency | 1 RTT | 50ms coast-to-coast US; 100-200ms intercontinental. |
| Slow start initial cwnd | 1–10 MSS (Max Segment Size) | Doubles every RTT until loss. ~20 RTTs to saturate 10 Gbps link. |
| Default RTO | 200ms initial | Doubles exponentially: 400ms, 800ms... Max ~60s. |
| Typical MSS | 1460 bytes | 1500 byte Ethernet frame − 20 byte IP − 20 byte TCP. |
| Bandwidth-delay product | BW × RTT = optimal window | Example: 1 Gbps × 100ms = 12.5 MB window size needed for full utilization. |
| Packet loss rate (LAN) | < 0.001% | Wired = very reliable. |
| Packet loss rate (WiFi) | 0.1–1% | More lossy; RTO triggers more often. |
| Packet loss rate (cellular) | 1–5% | Higher contention. |
| RTT amplification under loss | ~50% throughput drop per 1% loss | 1% loss on 1 Gbps → ~100 Mbps goodput. |

---

## Follow-Up Questions Interviewers Ask

1. **"Why not use TCP for video streaming?"** Answer: Head-of-line blocking. If frame 100 packet is lost, frame 101+ stall even after arriving. QUIC separates each frame into independent streams.

2. **"How do you design payment systems? TCP or UDP?"** Answer: TCP (reliability non-negotiable), but architecture matters: persistent connections (amortize handshake), idempotent keys (handle retransmissions), app-level retry logic (don't rely on TCP's 60s timeout).

3. **"What happens in high-loss networks (satellite, 20% loss)?"** Answer: TCP cwnd shrinks aggressively, throughput collapses. Slow start recovery is slow. BBR or custom algorithms adapt better.

4. **"How does connectionless UDP differ?"** Answer: UDP sends one-way, no handshake, no guaranteed delivery. Faster (no ACKs) but app must handle loss and order. Use for latency-critical apps (gaming) and broadcast (DNS).

5. **"Explain the impact of RTT on TCP."** Answer: Longer RTT = slower slow start recovery, larger RTO (more timeout delay), bigger window needed to saturate link. Satellite (500ms RTT) needs 5× larger window than LAN (1ms RTT) for same throughput.

6. **"What's the relationship between TCP and congestion control?"** Answer: Loss = congestion signal. TCP reduces cwnd to signal senders to back off. Prevents network collapse. Tradeoff: global stability vs. individual throughput.

---

## Interview Narrative (The Answer You'd Give)

*"TCP is TCP is the reliability layer on top of unreliable IP. It uses three mechanisms working together:*

1. *Sequence numbers let the receiver detect loss (missing gaps).* 
2. *ACKs (cumulative) tell the sender what's been received; receiver sends duplicate ACKs if packet is missing, enabling fast retransmit without waiting for timeout.*
3. *Congestion control: when packet loss happens, TCP interprets that as congestion and shrinks the send window. This prevents network collapse but reduces throughput.*

*The three-way handshake ensures both endpoints are ready. In-order delivery via sequence numbers simplifies the app layer. But this comes at a cost: head-of-line blocking (missing packet blocks later packets) and slow ramp-up (slow start).*

*For critical data (payments, messages), reliability is non-negotiable, so TCP. For real-time (video, gaming), latency matters more, so QUIC or UDP. The key is matching the protocol to the requirement."*
