# FlapJax Series 3 — Q113 audit (2026-11-23 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-23 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0xb8f94ac3405be85b9c0b6bb820301c28866415ac1f9fffdb009ae52b23100235`.
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 11 transfers, 800,000 FLAPJAX, 8 distinct
recipients, 4 distinct first-BNB-funder(s) evidenced.
Uncovered tx:
`0xbed81e2e49535e8fb89a35962726f1ff2499c3c763034de992457129fc6ac5fb`.
