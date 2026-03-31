# Key Numbers for System Design

> Update this as you learn. These numbers come up constantly in back-of-envelope estimation.

## Latency Numbers

| Operation | Latency |
|---|---|
| L1 cache reference | ~1 ns |
| L2 cache reference | ~4 ns |
| Main memory (RAM) reference | ~100 ns |
| SSD random read | ~16 μs |
| HDD random read | ~2-10 ms |
| Round trip within same datacenter | ~0.5 ms |
| Round trip US coast to coast | ~40 ms |
| Round trip US to Europe | ~80 ms |
| Round trip US to Asia | ~150 ms |

## Throughput Estimates

| System | Throughput |
|---|---|
| Redis (single node) | ~100K ops/sec |
| MySQL (single node, simple queries) | ~10-50K QPS |
| PostgreSQL (single node) | ~10-50K QPS |
| Kafka (single partition) | ~10K-100K msgs/sec |
| Cassandra (single node, writes) | ~10-50K writes/sec |

## Storage Rules of Thumb

| Estimate | Value |
|---|---|
| 1 char (ASCII) | 1 byte |
| 1 char (UTF-8 avg) | 2-3 bytes |
| Typical tweet/short message | ~300 bytes |
| Typical user profile row | ~1 KB |
| Typical photo (compressed) | ~200 KB |
| Typical video minute (compressed) | ~50 MB |
| 1 million (10^6) | M |
| 1 billion (10^9) | B |
| Seconds in a day | 86,400 (~10^5) |
| Seconds in a year | ~31.5M (~3 × 10^7) |

## Quick QPS Math

- 1M DAU, each makes 10 requests/day → ~100 QPS avg, ~500 QPS peak (5x)
- 100M DAU, each makes 5 requests/day → ~5,000 QPS avg, ~25,000 QPS peak
