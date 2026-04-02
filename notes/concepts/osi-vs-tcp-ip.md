# OSI vs TCP/IP

## One-Line Summary
OSI (Open Systems Interconnection) is a conceptual 7-layer teaching model; TCP/IP (Transmission Control Protocol/Internet Protocol) is the practical internet stack used in real systems.

## Core Idea
Use OSI to explain and debug by layer. Use TCP/IP to design real systems and choose real protocols. In interviews, strong answers use both: OSI for structure, TCP/IP for implementation reality.

## Key Variants / Types
- **OSI 7-layer model**: Best for learning, interview explanation, and layer-by-layer debugging.
- **TCP/IP 4-layer model**: Best for real internet architecture and practical protocol mapping.
- **TCP/IP 5-layer teaching view**: Splits Link into Data Link + Physical for classroom clarity.

## How It Works
### OSI layers
1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

### TCP/IP layers
1. Application
2. Transport
3. Internet
4. Link (Network Access)

### Common mapping
- OSI Application + Presentation + Session -> TCP/IP Application
- OSI Transport -> TCP/IP Transport
- OSI Network -> TCP/IP Internet
- OSI Data Link + Physical -> TCP/IP Link

## Common Interview Usage
- Explain where a failure happened: application bug vs transport loss vs routing issue.
- Justify protocol choice: Transmission Control Protocol (TCP) for reliability, User Datagram Protocol (UDP) for low latency.
- Explain why the same product may use mixed protocols (for example payments on TCP, live media on UDP/Quick UDP Internet Connections (QUIC)).

## Key Tradeoffs
| Model | Strength | Limitation | Best Use |
|---|---|---|---|
| OSI | Clear mental model | Less faithful to real implementation boundaries | Teaching and debugging language |
| TCP/IP | Matches deployed internet | Less granular than OSI | Production system design |

## Gotchas / Common Mistakes
- Treating OSI and TCP/IP as competitors instead of complementary tools.
- Assuming Transport Layer Security (TLS) always sits in exactly one layer in practice.
- Memorizing layer names without mapping incidents or design decisions to layers.

## Key Numbers
- OSI layers: 7
- TCP/IP layers: 4 (sometimes taught as 5)
- Transmission Control Protocol (TCP) base header: 20 bytes
- User Datagram Protocol (UDP) header: 8 bytes
- Internet Protocol version 4 (IPv4) base header: 20 bytes

## Follow-Up Questions Interviewers Ask
1. Why do engineers still use OSI if TCP/IP is what runs the internet?
2. Where does Transport Layer Security (TLS) fit: OSI or TCP/IP?
3. Give one real incident and classify it by layer.
4. When would you pick TCP vs UDP in one product?
