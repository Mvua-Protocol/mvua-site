---
title: "When the Network Raised Our Rent"
description: "On the last day of a 30 day test, the cost of one rain report went from almost nothing to about 2,800 test XLM. Here is what happened, how we fixed it, and the design mistake it exposed."
date: 2026-12-22
readingTime: 5 min read
tags: [Stellar, Soroban, Smart Contracts, Oracles, Lessons Learned, Build in Public]
coverImage: /blog/mvua-protocol-cover.png
coverImageAlt: "Mvua Protocol cover: a farmer in a maize field under storm clouds and rain, holding a phone that shows a raindrop, a green check and the words Payout sent."
---

We had one day left.

For 29 days, two Mvua publishers had reported rainfall to our oracle on Stellar testnet. One more report would complete the 30 day run we had set as the finish line for this phase.

Then both failed. The network wanted about 2,800 test XLM for a report that had cost 0.0007 the day before.

Test XLM has no real value, so nobody lost money. But on a live network, a bill like that could stop drought data from arriving. We wanted to understand it properly.

## You don't just deploy a contract. You keep it alive.

On Stellar, contract code and data have a time to live. Think of a prepaid phone line: you top it up, and if you stop, it goes quiet. The contract is archived, not deleted, and you can pay to bring it back.

That top-up is called rent. It keeps the network from filling up with things nobody uses.

The price depends on how full the network is. Below a target, rent is tiny. Above it, rent climbs steeply for everyone. On 22 December, testnet held about 7.16 GB against a target of 7 GB.

Our oracle is about 40 KB. We hadn't filled the network, and we couldn't empty it.

## The mistake was ours

A price jump explains why the fee rose. It doesn't explain why it stopped our rain reports. That was our design.

Every time a publisher sent a reading, the contract also renewed itself for another day. It looked like good housekeeping: as long as reports kept coming, the oracle could never expire.

When we priced each part separately, the picture was clear:

| Part of the fee | Test XLM |
| --- | --- |
| Renewing the oracle's code for a day | about 2,836 |
| Everything else, including the rain reading | about 8 |

The rain reading was never the expensive part. We had tied the most important thing our system does to a maintenance bill, and when the bill jumped, both stopped.

We knew about the time limits. We had tests for them. What we never asked was: what if this costs a million times more tomorrow?

## The fix took minutes

On Stellar, anyone can renew any contract. It needs no admin key and changes nothing about the code or data. So we paid for the oracle's renewal separately, in six payments small enough to send, for 1,932 test XLM in total.

With the code renewed, the reports had nothing left to top up except a few small records. They went through for 7.2 and 3.1 test XLM.

The reading was never at risk. The publisher saves each value before trying to send it, so the next run sent the same number. We built that for ordinary outages, and it worked for this one too.

## What the 30 days showed

Every day from 22 November to 21 December is on chain from both publishers. We also want to be plain about the limits:

- **It wasn't fully automatic.** The free scheduler we used skipped so many starts that we began 12 of the 30 days by hand.
- **We run both publishers.** Independent operators come later.
- **It never rained.** It is the dry season in Kano, so every reading was zero. That is correct, but it means we have tested the plumbing and not yet the storm.

## What we're changing

1. **Upkeep moves out of the rain report.** Data should never wait on maintenance.
2. **We renew months ahead, while it's cheap.** A price jump should leave us weeks to decide, not hours.
3. **We watch the clock and the price.** Every contract's remaining life and current fee get an alert.

If you build on Soroban, check one thing today: does your most important function also extend your contract's life? If it does, find out what it would cost on a bad day.

We'd much rather learn this on testnet, with free money and no farmer waiting, than in the middle of a real drought. That is what testnet is for.

*The full numbers and transactions are in our [storage rent docs](https://mvua-site.vercel.app/docs/reference/storage-rent). The code is at [github.com/Mvua-Protocol](https://github.com/Mvua-Protocol).*
