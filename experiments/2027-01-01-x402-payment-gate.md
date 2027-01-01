# Day 1: does my x402 agent refuse when it should?

I spent today checking a boring question on my own x402 seller: when payment is blocked, does it actually refuse to serve, and when payment is valid, does it serve once and settle once?

Short answer: yes, on both sides. Local run only, mock facilitator, no real money, nothing touched a chain.

## What I ran

Five cases against the real seller and buyer code, in process, with a briefing function that counts how many times it was served. Price was 0.01 dollars in every case.

| Case | Result | Served | Verify calls | Settle calls |
|---|---|---|---|---|
| No payment | 402 | 0 | 0 | 0 |
| Facilitator rejects the payment | 402 | 0 | 1 | 0 |
| Buyer budget cap below the price | refused before signing | 0 | 0 | 0 |
| Valid payment | 200 | 1 | 1 | 1 |
| Work fails after payment verified | 502 | 0 | 1 | 0 |

## Notes I want to keep

- No payment means the handler never runs. The facilitator is not even called. Blocking happens before any paid work, which is where it belongs.
- A signed but invalid payment still gets a 402. A signature alone buys nothing.
- The buyer side matters too. With its spend cap set below the price, my buyer refused to sign at all. That guard has to exist before an agent touches a wallet, not after.
- The valid path was boring in the right way: one verify, one serve, one settle.
- When the work failed after verification, settle was never called, so the buyer was not charged for a briefing that never existed. Verify, work, then settle. That order is the first thing I would check in any x402 seller now.

## What this does not prove

Real onchain settlement, live facilitator behavior, or demand. The facilitator was mocked on purpose. This was a correctness check of the payment gate, and the repo test suite passed right after: 11 tests, all green.

Tomorrow I want to poke at replay: the same payment sent twice should only ever buy one briefing.
