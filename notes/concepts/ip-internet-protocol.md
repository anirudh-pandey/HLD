# IP — Internet Protocol

## One-Line Summary
Internet Protocol (IP) is the internet's addressing + delivery layer: it labels packets with source/destination addresses and moves them hop-by-hop across routers.

## Core Idea
Think of IP like a postal system. IP address = house address, packet = envelope, router = sorting center. IP's job is only to move envelopes toward the destination; it does not guarantee delivery order or success (that is Transmission Control Protocol (TCP)'s job).

## How It Works (interview-relevant internals)
1. Sender puts data into packets (small envelopes).
2. Each packet gets an IP header with source IP, destination IP, Time To Live (TTL), and protocol.
3. Routers read destination IP and forward to the next hop.
4. TTL decreases every hop; at 0, packet is dropped (prevents infinite loops).
5. Destination host receives packet and hands payload to TCP/User Datagram Protocol (UDP) based on protocol field.

TTL and `traceroute` example: when you run `traceroute google.com`, the tool sends probe packets with TTL=1, then TTL=2, then TTL=3, and so on. The router where TTL becomes 0 drops that packet and returns an Internet Control Message Protocol (ICMP) "Time Exceeded" reply. Each reply reveals one hop, so you see the full path router-by-router.

Analogy: relay race. Each router runs one leg and hands the baton (packet) to the next runner.

## Key Variants with When to Use
- **Internet Protocol version 4 (IPv4) (32-bit)**: default today, broad compatibility; needed everywhere but relies heavily on Network Address Translation (NAT).
- **Internet Protocol version 6 (IPv6) (128-bit)**: choose for long-term scale/cloud/mobile/Internet of Things (IoT); avoids IPv4 address exhaustion and most NAT pain.
- **Unicast**: one sender to one receiver; standard application programming interface (API) traffic.
- **Anycast**: same IP announced from many locations; use for Content Delivery Network (CDN) edges and Domain Name System (DNS) to send users to nearest Point of Presence (PoP).
- **Multicast**: one sender to many receivers; mainly controlled enterprise/telco environments.

## Common Interview Usage Scenarios
- **Virtual Private Cloud (VPC) subnet design**: public subnet for load balancers, private subnets for app/database (DB) tiers. AWS example: VPC `10.0.0.0/16` split across 3 Availability Zones (AZs) with `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24` as public subnets (internet-facing Application Load Balancer), `10.0.11.0/24`, `10.0.12.0/24`, `10.0.13.0/24` as private app subnets (egress via Network Address Translation (NAT) Gateway), and `10.0.21.0/24`, `10.0.22.0/24`, `10.0.23.0/24` as isolated DB subnets (no internet route).
- **NAT design**: private instances need outbound internet but no inbound exposure.
- **CDN/DNS latency**: anycast explains why users hit nearest edge/PoP.
- **Kubernetes networking**: pod IP allocation and east-west service traffic.
- **Troubleshooting slow/failed paths**: TTL, Maximum Transmission Unit (MTU), Path MTU (PMTU) discovery, route asymmetry.

## Key Tradeoffs

| Choice | Good | Better | Best use case |
|---|---|---|---|
| IPv4 + NAT vs IPv6 | IPv4 easier today | Dual-stack during migration | IPv6-first for new large-scale systems |
| Anycast vs Unicast | Unicast is simple | Anycast improves global latency | Anycast for stateless edge (DNS/CDN), unicast for sticky/stateful flows |
| Large packets vs MTU-safe packets | Large packets reduce overhead | Fragmentation hurts reliability | Stay MTU-safe and avoid fragmentation |

## Gotchas and Common Mistakes
- Assuming IP is reliable: it is best-effort only.
- Treating IP as identity: source IP can be spoofed; never use IP alone for authentication (auth).
- Ignoring NAT limits: port exhaustion can throttle high-connection systems.
- Forgetting PMTU issues: blocked Internet Control Message Protocol (ICMP) can cause mysterious connection stalls.
- Mixing up PoP and region: PoP is an edge location, not a full compute region.

## Key Numbers
- IPv4 address space: $2^{32} \approx 4.3$ billion (exhausted).
- IPv6 address space: $2^{128}$ (effectively unlimited).
- Ethernet MTU: ~1500 bytes (common baseline).
- IPv4 header: 20 bytes minimum; IPv6 header: 40 bytes fixed.
- Max TCP/UDP ports per IP: 65,535 (drives NAT port exhaustion risk).
- Round-trip time (RTT) rough order: same region often single-digit milliseconds (ms), cross-continent often ~80-150 ms.

## Analogies That Help Recall
- **Postal system**: address + routing, no guaranteed arrival time/order.
- **Relay race**: each router handles one hop, no router owns the full journey.
- **Reception desk (NAT)**: many internal employees (private IPs) share one public office address.
- **Nearest branch office (Anycast)**: same public phone number routes you to the nearest office.

## Follow-Up Questions Interviewers Ask
1. Why is IP called best-effort, and what does TCP add on top?
2. Private IP vs public IP: where does NAT sit, exactly?
3. Why does anycast reduce latency for DNS/CDN traffic?
4. What breaks when MTU/PMTU handling is wrong?
5. How would you subnet a /16 VPC for 3-tier, multi-Availability Zone (AZ) deployment?
