Independent research on Solana infrastructure: RPC correctness and latency, transaction
decoding, fee markets, indexing under rate limits.

Most of this starts as a question the existing tools couldn't answer.

**Projects**

- [rpc-replay](https://github.com/systematiksx/rpc-replay): record JSON-RPC traffic, replay it against candidate nodes, compare responses and latency distributions
- [solana-tx-decoder](https://github.com/systematiksx/solana-tx-decoder): transaction breakdown without an SDK (message parsing, CPI tree, balance deltas, Anchor IDLs)
- [solana-tx-indexer](https://github.com/systematiksx/solana-tx-indexer): resumable backfill and live tail into Postgres, with a 429-aware scheduler
- [priority-fee-oracle](https://github.com/systematiksx/priority-fee-oracle): priority-fee percentiles per writable-account set, sampled from recent blocks
- [epoch-clock](https://github.com/systematiksx/epoch-clock): epoch progress, ETA and leader slots, served from the edge

**Notes**

- Two RPC providers agreeing is not the same as two RPC providers being right.
- `getRecentPrioritizationFees` mostly reports per-slot minimums. Sample blocks if you want real numbers.
- Public endpoints forget recent signatures sooner than you'd expect.

**Currently**

Version 1 transactions. Mainnet moved on; most tooling hasn't.

<sub>Findings are reproducible. Opinions are not financial advice.</sub>
