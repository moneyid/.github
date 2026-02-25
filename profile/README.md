# Paying with crypto shouldn't feel like defusing a bomb

You know the drill. Someone sends you a 42-character hex address. You copy it, paste it, triple-check it, pick the right network from a dropdown, pick the right token from another dropdown, manually type the amount, hold your breath, and hit send.

**One wrong character and your money is gone forever.**

Meanwhile, paying with a credit card is: tap.

---

## MoneyID fixes this

A MoneyID is a human-readable address -- like `alice@shop.co` -- that tells the wallet *everything*: what currencies the receiver accepts, on which chains, for how much, and where to send it. One scan, one tap, done.

```
  Before                              After
  ──────                              ─────
  0x7a250d5630B4cF539739dF2C...       alice@shop.co
  "Is this Ethereum or Base?"         Wallet already knows.
  "USDT or USDC?"                     Wallet already knows.
  "How much was it again?"            Wallet already knows.
  *copies address, prays*             Tap. Paid. Receipt.
```

---

## See it in action

```
Merchant terminal shows QR code:  moneyid:shop+order-42@merchant.co

Customer scans it. Wallet:
  1. Resolves the address  -->  finds USDT on Tron, USDC on Base, USDC on Solana
  2. Shows: "Pay $25.00 to CoffeeShop for Order #42"
  3. Customer picks USDC on Base, taps Pay
  4. Wallet sends to a fresh address with the exact amount
  5. Done. Terminal confirms. Receipt prints.
```

No copy-pasting. No manual amounts. No wrong network. No lost funds.

---

## How it works (it's embarrassingly simple)

```
1. Wallet sees        alice@shop.co
2. Wallet GETs        https://shop.co/.well-known/moneyid/alice
3. Server returns     supported currencies, chains, amount, metadata
4. User picks         10 USDC on Base
5. Wallet POSTs       {amount, currency, network, chainId}
6. Server returns     {address, amount, expiry}
7. Wallet sends       on-chain transfer
```

Plain HTTPS. Plain JSON. No bech32 encoding. No special tooling. If you can make an API call, you can implement MoneyID.

---

## Why not just use...

|  | LNURL | UMA | Raw Addresses | **MoneyID** |
|---|---|---|---|---|
| Docs you need to read to accept a payment | 9+ | 6 | N/A | **1** |
| Multi-chain | No | Partial | One chain per address | **Any chain** |
| Stablecoin native | No | Partial | Yes, but no discovery | **Yes** |
| Amount embedded in QR | Yes | Yes | No | **Yes** |
| Human-readable address | Yes | Yes | Partial | **Yes** |
| Fresh address per payment | Yes | Yes | No | **Yes** |
| Rich metadata | Scattered across 9 docs | Yes | No | **Yes** |
| Compliance overhead | None | Heavy | None | **None** |

---

## Works everywhere people pay

**Point of sale** -- Terminal shows QR. Customer scans. Amount is fixed. One tap. Receipt prints.

**Online invoices** -- Checkout page shows MoneyID. Wallet resolves amount, currency, memo. Pay and get confirmation.

**Donations and tips** -- Open amount. Supporter picks how much and in what currency. Creator gets paid on their preferred chain.

---

## Start building

The entire protocol is two documents. That's it.

| Spec | What it covers |
|------|---------------|
| [MIP-01: Protocol Foundation](https://github.com/moneyid/mips/blob/main/01.md) | Address format, URI scheme, URL resolution, transport rules |
| [MIP-02: Pay](https://github.com/moneyid/mips/blob/main/02.md) | Complete payment flow: discovery, currencies, chains, payment instructions, metadata, success actions |

You read one doc, you can implement the full payment flow. No chasing cross-references across a dozen specs.

---

**Open protocol. MIT licensed. Built for builders.**

[Read the specs](https://github.com/moneyid/mips) -- [Open an issue](https://github.com/moneyid/mips/issues) -- [Join the discussion](https://github.com/moneyid/mips/discussions)
