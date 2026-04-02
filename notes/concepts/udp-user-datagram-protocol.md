# UDP (User Datagram Protocol)

## One-Line Summary
UDP sends data as fast as possible with zero guarantees—no delivery confirmation, no ordering, no retransmission—making it the go-to for real-time systems where speed matters more than perfection.

---

## 1. What It Is and Why It Exists

### The Problem It Solves
Imagine you're watching a live football match. If one video frame is lost, you don't want the stream to pause, go back, and re-fetch that frame. By the time it arrives, the game has moved on. You'd rather skip the lost frame and keep watching in real time.

That's exactly why UDP exists. TCP (Transmission Control Protocol) guarantees every byte arrives, in order, no matter what—but that reliability costs **time**. TCP pauses, retransmits, reorders. For applications where **freshness beats completeness**, TCP's reliability is actually a problem.

UDP is IP (Internet Protocol) with the thinnest possible wrapper: just source port, destination port, length, and an optional checksum. That's it. No handshake, no acknowledgments, no retransmission, no ordering. You fire packets into the network and hope for the best.

**Analogy:** TCP is like sending a registered letter—tracking, signature required, delivery confirmation. UDP is like shouting across a crowded room—fast, but no guarantee the other person heard you, and if you yell multiple things, they might hear them out of order.

**Why this matters in interviews:** Interviewers expect you to explain *why* UDP exists (not just that it's "faster than TCP"). The answer is: some applications need low latency more than guaranteed delivery, and TCP's reliability mechanisms actively hurt those use cases.

---

## 2. How It Works Internally

### The UDP Header (8 bytes total)
```
 0      7 8     15 16    23 24    31
+--------+--------+--------+--------+
| Source Port      | Dest Port       |
+--------+--------+--------+--------+
| Length           | Checksum        |
+--------+--------+--------+--------+
|              Data ...              |
+------------------------------------+
```

| Field | Size | Purpose |
|-------|------|---------|
| **Source Port** | 2 bytes | Identifies sender's application (so the receiver can reply) |
| **Destination Port** | 2 bytes | Identifies receiver's application |
| **Length** | 2 bytes | Total size of header + data (min 8 bytes = header only) |
| **Checksum** | 2 bytes | Detects corruption (bit flips). Optional in IPv4, mandatory in IPv6 |

That's the entire protocol. Compare: TCP's header is 20-60 bytes with sequence numbers, ACK numbers, window size, flags, options, etc.

### What Happens When You Send a UDP Packet
1. Application calls `sendto()` with data and a destination address+port.
2. OS wraps data in UDP header (8 bytes).
3. OS wraps UDP packet in IP header (source IP, dest IP, protocol=17 for UDP).
4. Packet goes out to the network.
5. Routers forward based on destination IP.
6. Destination host receives packet, reads IP header, sees protocol=17 → hands to UDP.
7. UDP reads destination port → delivers data to the application listening on that port.
8. **Done.** No response sent back, no "I got it," nothing.

### What UDP Does NOT Do (and why this matters)

| Feature | TCP | UDP | Why it matters |
|---------|-----|-----|----------------|
| **Connection setup** | 3-way handshake (1 RTT) | None (0 RTT) | UDP can send data immediately |
| **Reliable delivery** | Retransmits lost packets | No retransmission | Lost data stays lost |
| **Ordering** | Sequence numbers reorder packets | No ordering | Packets can arrive out of order |
| **Flow control** | Receiver advertises buffer space | None | Sender can overwhelm receiver |
| **Congestion control** | Slows down on network congestion | None | UDP can flood the network |
| **Head-of-line blocking** | Yes (lost packet blocks all behind it) | No | Each packet is independent |

**Head-of-line blocking** = when TCP loses packet #5, packets #6, #7, #8 (which already arrived) wait in a buffer until #5 is retransmitted and arrives. This is TCP's biggest latency killer for real-time apps.

**Why this matters in interviews:** When an interviewer asks "Why not just use TCP for everything?", the answer is head-of-line blocking. A single lost packet stalls the entire stream. UDP avoids this because each packet (called a **datagram**) is independent—the application can process whatever arrives immediately.

**Common confusion:** "UDP is unreliable, so it's bad." No—UDP is unreliable *by design*. The application decides what to do about lost data. For video, skip it. For DNS, retry the query. For games, use the latest state and ignore old updates. This is called **application-level reliability**—the app implements exactly the guarantees it needs, no more.

---

## 3. Key Variants and When Each Is Used

UDP itself doesn't have "variants" like TCP does (Reno, Cubic, BBR). Instead, there are **protocols built on top of UDP** that add specific features:

### 3a. Plain UDP
- **What:** Raw datagrams, no extras.
- **When:** DNS queries, NTP (Network Time Protocol), syslog, DHCP (Dynamic Host Configuration Protocol), simple health checks.
- **Why:** Message is tiny (fits in one packet), loss = just retry, latency matters.

### 3b. QUIC (Quick UDP Internet Connections)
- **What:** Google-designed protocol (now IETF standard) that runs over UDP but adds reliability, encryption (TLS 1.3 built in), multiplexed streams, and 0-RTT connection setup.
- **When:** HTTP/3 (all modern web), Google services, Cloudflare, Meta.
- **Why:** Gets TCP's reliability but avoids head-of-line blocking. Each stream is independent—one lost packet only stalls that stream, not all streams on the connection.
- **Key insight:** QUIC is what you get when you take UDP's speed and selectively add back TCP's features *in userspace* (application layer, not kernel). This means QUIC can iterate and deploy faster than TCP (kernel changes are slow).

**Why this matters in interviews:** If you mention QUIC when discussing "TCP vs UDP," you instantly signal senior-level understanding. The industry is moving to QUIC/HTTP/3 for web traffic. Google reported 30%+ reduction in search latency using QUIC.

### 3c. RTP (Real-time Transport Protocol)
- **What:** Protocol on top of UDP that adds sequence numbers and timestamps (but NOT retransmission).
- **When:** Voice calls (VoIP), video conferencing (Zoom, WebRTC), live streaming.
- **Why:** Sequence numbers let the receiver detect loss and reorder. Timestamps enable jitter buffers (smoothing out variable arrival times). But no retransmission—if a voice packet is late, it's useless.

### 3d. DTLS (Datagram Transport Layer Security)
- **What:** TLS (encryption) adapted for UDP datagrams.
- **When:** WebRTC (browser-to-browser video/voice), VPN tunnels, IoT.
- **Why:** You need encryption but can't use TLS (which requires TCP).

### 3e. UDP with Application-Level Reliability
- **What:** Custom reliability on top of UDP. Application implements its own ACKs, retransmission, ordering as needed.
- **When:** Online multiplayer games (Fortnite, Valorant), custom file transfer tools.
- **Why:** Game needs to retransmit critical state (player health, score) but skip stale updates (old position data). TCP can't distinguish "important" from "stale."

| Protocol | Reliability | Ordering | Encryption | Use Case |
|----------|-------------|----------|------------|----------|
| Plain UDP | None | None | None | DNS, NTP, DHCP |
| RTP | None (detection only) | Sequence numbers | Optional (SRTP) | Voice, video |
| DTLS | None | None | Yes | WebRTC, VPN |
| QUIC | Full (per-stream) | Per-stream | Built-in TLS 1.3 | HTTP/3, web |
| Custom | App decides | App decides | App decides | Games, trading |

---

## 4. Real-World Usage in Systems

### Netflix / YouTube (Video Streaming)
- **Adaptive Bitrate Streaming (ABR)** over HTTP (TCP) for on-demand video—uses TCP because buffering handles latency.
- **Live streaming** increasingly uses QUIC/HTTP/3 to reduce stall rates. Netflix uses QUIC for its Open Connect CDN.
- **Why not plain UDP for video?** Because HTTP/TCP with buffering works fine for on-demand. Live streaming is where UDP/QUIC shines (tighter latency budget).

### Zoom / Google Meet / Discord (Real-Time Communication)
- **Voice and video** use RTP over UDP (via WebRTC).
- Zoom has a custom protocol on UDP with selective retransmission: retransmit audio (critical) but skip lost video frames (less critical).
- **Jitter buffer:** Zoom buffers ~50-150ms of audio to smooth out packet arrival jitter. Too large = delay. Too small = choppy audio.

### Online Gaming (Fortnite, Valorant, Rocket League)
- Game state updates sent via UDP every 16-33ms (30-60 updates/second).
- **Dead reckoning:** Client predicts where other players are based on last known velocity. When server update arrives, client corrects. This hides latency.
- Critical events (kills, scoring) use application-level reliability (custom ACKs on UDP). Position updates are fire-and-forget—old positions are useless.

### DNS (Domain Name System)
- DNS queries are a single request-response, typically <512 bytes.
- UDP is perfect: no handshake overhead (saves 1 RTT), fits in one packet, if lost just retry after short timeout.
- **When DNS uses TCP:** Response >512 bytes (truncated in UDP) → client retries over TCP. Zone transfers (AXFR) between DNS servers always use TCP.

### Google / Cloudflare (QUIC / HTTP/3)
- Google Search, YouTube, Gmail all use QUIC.
- Cloudflare serves ~30% of web traffic, offering HTTP/3 (QUIC) by default.
- QUIC's 0-RTT resume: returning visitors can send data with the first packet (like TCP Fast Open but better—includes encryption).

### Uber / Lyft (Location Updates)
- Driver location pings sent every few seconds. If one is lost, the next update has newer location anyway.
- Not necessarily raw UDP (often over HTTP/WebSocket), but the design principle is the same: **latest-wins, old data is worthless.**

### Financial Trading (High-Frequency Trading)
- Market data feeds use UDP multicast: exchange sends once, all subscribers receive simultaneously.
- Latency is measured in **microseconds**. TCP's handshake and congestion control are unacceptable.
- Custom reliability: trading firms implement their own gap-fill protocols (detect missing sequence numbers, request retransmission from a recovery server).

**Why this matters in interviews:** When you're designing a system, naming the right transport for the right use case shows maturity. "I'd use UDP for the real-time location pings because stale data is useless, and TCP's retransmission would waste bandwidth on outdated positions" is an excellent interview answer.

---

## 5. Common Interview Questions — Good / Better / Best Answers

### Q1: "When would you choose UDP over TCP?"

**Good:** "When speed matters more than reliability, like video streaming and gaming."
→ Correct but vague. Doesn't explain *why* speed matters more.

**Better:** "When the application can tolerate packet loss and needs low latency. For example, in a video call, a lost frame isn't worth retransmitting because by the time it arrives, the conversation has moved on. UDP avoids TCP's retransmission delay."
→ Shows understanding of the tradeoff with a concrete example.

**Best:** "When data has a short shelf life—meaning old data becomes useless quickly. UDP avoids TCP's head-of-line blocking, where a single lost packet stalls all subsequent packets. For a video call, I'd use RTP over UDP with a jitter buffer to smooth out arrival times. For a web API, I'd consider QUIC which gives me UDP's latency benefits with per-stream reliability, avoiding the head-of-line blocking that HTTP/2 over TCP suffers from."
→ Names specific protocols, explains head-of-line blocking, shows awareness of modern alternatives.

---

### Q2: "If UDP doesn't guarantee delivery, how do you handle reliability?"

**Good:** "The application retries if it doesn't get a response."
→ Too simplistic.

**Better:** "You implement application-level reliability. For DNS, the client retries after a timeout. For games, critical events like scoring get custom ACKs while position updates are fire-and-forget since the next update replaces the old one."
→ Shows that different data types need different reliability strategies.

**Best:** "You build exactly the reliability you need at the application layer. For example, in a multiplayer game: position updates are unreliable (latest wins), but kill events get sequence-numbered and ACK'd. This selective reliability is impossible with TCP—it forces all-or-nothing reliability with head-of-line blocking. QUIC takes this further with independent streams: stream A's lost packet doesn't block stream B, giving you reliability without head-of-line blocking."
→ Contrasts with TCP's limitations, mentions QUIC, shows deep understanding.

---

### Q3: "You're designing a live streaming system. TCP or UDP? Why?"

**Good:** "UDP, because live streaming needs low latency."
→ Correct direction but no depth.

**Better:** "For live streaming, I'd use UDP-based protocols like RTP or QUIC. TCP's retransmission adds latency that breaks the real-time experience. If a video frame is lost, the next keyframe (I-frame) will recover the picture. I'd implement a jitter buffer of ~100-200ms to smooth out packet arrival times."
→ Shows knowledge of jitter buffers and keyframes.

**Best:** "It depends on the latency target. For ultra-low-latency live streaming (<1s, like live auctions or sports betting), I'd use WebRTC which runs RTP over UDP with selective NACK-based retransmission—retransmit if there's still time before the playout deadline, skip if it's too late. For 2-5s latency (Twitch-style), I'd use QUIC/HTTP/3 with chunked transfer—gives reliability for the control plane while keeping video latency low. For 10-30s latency (traditional HLS/DASH), TCP is actually fine because the buffer absorbs TCP's retransmission delays. The key insight is: UDP vs TCP isn't binary—it's about matching the transport to your latency budget."
→ Shows nuance, gives concrete latency numbers, mentions multiple approaches with clear decision criteria.

---

### Q4: "What are the security concerns with UDP?"

**Good:** "UDP is less secure because there's no connection state."
→ Vague.

**Better:** "UDP is vulnerable to amplification attacks: an attacker spoofs the victim's IP address and sends small queries to DNS/NTP servers, which respond with much larger replies flooding the victim. This works because UDP has no handshake to verify the sender's identity."
→ Names a specific attack with the mechanism.

**Best:** "Three main concerns. First, **amplification/reflection DDoS**: since UDP has no handshake, source IPs can be spoofed. Attackers send small requests to public servers (DNS, memcached, NTP) that generate large responses directed at the victim—amplification factors can be 50-500x. Mitigation: rate limiting, BCP38 ingress filtering, response rate limiting (RRL) on DNS servers. Second, **UDP flood attacks**: raw volume of UDP packets overwhelming network capacity. Mitigation: cloud-based DDoS scrubbing (Cloudflare, AWS Shield). Third, **lack of built-in encryption**: plain UDP has no confidentiality. Use DTLS or QUIC (which has TLS 1.3 built in) when you need encryption over UDP."
→ Three specific threats with mitigations and concrete numbers.

---

### Q5: "How does QUIC improve on TCP? Why is the industry moving to it?"

**Good:** "QUIC is faster because it runs on UDP and doesn't need a handshake."
→ Partially correct but misses the main points.

**Better:** "QUIC combines the TCP handshake and TLS handshake into one round trip (1-RTT) instead of TCP's 2-3 RTTs. It also eliminates head-of-line blocking by multiplexing independent streams. And it runs in userspace, so it can be updated without OS kernel changes."
→ Hits three key improvements.

**Best:** "QUIC solves four problems with TCP: (1) **Connection setup latency**: TCP needs 1 RTT for handshake + 1-2 RTT for TLS = 2-3 RTTs before data. QUIC does 1-RTT first connect, 0-RTT on reconnect. (2) **Head-of-line blocking**: HTTP/2 multiplexes streams over one TCP connection, but one lost packet blocks ALL streams. QUIC multiplexes streams independently—only the affected stream stalls. (3) **Ossification**: TCP is in the kernel, middleboxes (firewalls, NATs) inspect/modify TCP headers, so deploying TCP changes is nearly impossible. QUIC encrypts its headers and runs in userspace, so it can evolve freely. (4) **Connection migration**: TCP connections are identified by (src IP, src port, dst IP, dst port)—change any one (e.g., WiFi to cellular) and the connection breaks. QUIC uses a connection ID, so it survives network changes. Google reported ~30% latency reduction in search with QUIC."
→ Four concrete problems with mechanisms, explains ossification (a less-known but critical point), and includes a real metric.

---

## 6. Tradeoffs and Failure Modes

### TCP vs UDP Decision Framework

| Factor | Choose TCP | Choose UDP |
|--------|-----------|------------|
| Data must arrive completely | ✅ | ❌ |
| Order matters | ✅ | ❌ (or app handles it) |
| Real-time / low latency critical | ❌ | ✅ |
| Data has short shelf life | ❌ | ✅ |
| Small request-response | Either | ✅ (saves handshake RTT) |
| Need congestion control | ✅ (built in) | ❌ (must implement or accept) |
| Firewall-friendly | ✅ (well understood) | ⚠️ (some firewalls block UDP) |
| Multiplexed streams | ❌ (head-of-line) | ✅ (QUIC) |

### Failure Modes

**1. Packet loss with no recovery**
- **What happens:** Data silently disappears. No error, no notification.
- **Real example:** DNS query lost → client waits for timeout (usually 1-5 seconds) → retries. If all retries fail, DNS resolution fails.
- **Mitigation:** Application-level timeouts and retries with exponential backoff.

**2. Out-of-order delivery**
- **What happens:** Packet B arrives before Packet A.
- **Real example:** In a game, player moves right then left. Packets arrive in wrong order → player appears to move left then right (teleporting).
- **Mitigation:** Sequence numbers in the application protocol (like RTP does). Process only if newer than last processed.

**3. Duplicate packets**
- **What happens:** Network duplicates a packet (rare but possible). Application processes same data twice.
- **Real example:** Financial transaction processed twice.
- **Mitigation:** Idempotency keys or sequence-number-based deduplication.

**4. UDP flood / amplification attacks**
- **What happens:** No connection state means attackers can spoof source IPs and generate massive traffic.
- **Real example:** 2018 GitHub DDoS attack used memcached amplification over UDP (1.35 Tbps).
- **Mitigation:** Rate limiting, ingress filtering, disabling unnecessary UDP services (memcached should NOT be exposed over UDP).

**5. No congestion control → network collapse**
- **What happens:** UDP doesn't slow down when the network is congested. Many UDP senders can overwhelm routers, causing packet drops for everyone (including TCP traffic).
- **Real example:** Early 2000s P2P video apps caused "congestion collapse" on some ISPs.
- **Mitigation:** Implement congestion control in the application (QUIC does this). Or use rate limiting.

**6. Firewall/NAT traversal issues**
- **What happens:** Some corporate firewalls block UDP entirely. NAT mappings for UDP expire quickly (30-120 seconds) because there's no connection state.
- **Real example:** WebRTC call fails behind strict corporate firewall. Falls back to TURN relay over TCP.
- **Mitigation:** ICE/STUN/TURN protocols for NAT traversal. Fallback to TCP-based transport.

**7. MTU and fragmentation**
- **What happens:** UDP datagram > network MTU (typically 1500 bytes) gets fragmented at IP layer. If any fragment is lost, entire datagram is lost. Fragmentation also increases CPU overhead.
- **Real example:** Sending 8KB UDP datagrams → 6 fragments. 2% per-fragment loss rate → ~12% probability of losing the whole datagram.
- **Mitigation:** Keep datagrams under MTU (~1472 bytes for IPv4 considering IP+UDP headers). This is why DNS truncates at 512 bytes over UDP.

---

## 7. Key Numbers You Should Know

| Metric | Value | Why it matters |
|--------|-------|----------------|
| UDP header size | 8 bytes | vs TCP's 20-60 bytes. Less overhead per packet |
| TCP handshake cost | 1 RTT (+ 1-2 for TLS) | UDP saves this entirely. Matters for short-lived requests |
| QUIC first connection | 1 RTT (includes TLS) | QUIC reconnection: 0 RTT |
| Max UDP datagram size | 65,535 bytes (theoretical) | Practical limit: ~1472 bytes (MTU-safe) |
| DNS UDP limit | 512 bytes (traditional) / 4096 bytes (EDNS) | Larger → TCP fallback or EDNS |
| UDP NAT timeout | 30-120 seconds typical | Must send keepalives to maintain NAT mapping |
| Jitter buffer (voice) | 20-150ms | Too low = choppy, too high = noticeable delay |
| Game tick rate | 30-128 updates/sec | = 8-33ms between UDP packets |
| Amplification factor (DNS) | ~28-54x | Small query → large response |
| Amplification factor (memcached) | ~10,000-51,000x | Why memcached over UDP is disastrous |
| Typical packet loss (internet) | 0.1-2% | UDP apps must tolerate this |
| Voice tolerance for loss | Up to ~5% | Beyond 5%, quality degrades noticeably |
| Video tolerance for loss | Up to ~1-2% (with FEC) | FEC = Forward Error Correction, adds redundant data |
| GitHub DDoS (2018) | 1.35 Tbps | Memcached amplification. Largest at the time |

---

## Follow-Up Questions Interviewers Ask
1. "Why does DNS use UDP instead of TCP?" (Answer: small single-packet request-response, saves handshake RTT, retries are cheap)
2. "If you're building a chat app, would you use UDP or TCP?" (Answer: TCP—messages must arrive reliably and in order. But consider QUIC for mobile users who switch networks)
3. "How would you handle packet loss in a real-time multiplayer game?" (Answer: selective reliability—ACK critical events, fire-and-forget positions, dead reckoning for prediction)
4. "What is head-of-line blocking and how does UDP avoid it?" (Answer: TCP stalls all data behind a lost packet. UDP delivers each datagram independently. QUIC adds per-stream reliability without cross-stream blocking)
5. "Why can't we just add reliability to UDP and replace TCP?" (Answer: that's literally what QUIC is. But it's complex to implement correctly, especially congestion control. TCP works well for most use cases)
6. "How does a video call work over UDP?" (Answer: RTP for media + RTCP for quality stats + STUN/TURN for NAT traversal + DTLS for encryption, all over UDP. Jitter buffer smooths arrival. Lost audio frames → silence substitution. Lost video → wait for next keyframe)
