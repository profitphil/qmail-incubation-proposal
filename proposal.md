# QMail — Encrypted Email on Qubic

**Incubation Funding Proposal**

Project: QMail, a private inbox for Qubic wallets
Site: [qubicmail.com](https://qubicmail.com)
Request: $13,500 USD
Status: Proposed. Funding covers building QMail end to end — smart contract, premium features, and website.

---

## Contents

1. Overview
2. Features
3. Why it helps Qubic
4. Business model
5. Use cases
6. What we'll build
7. Architecture
8. How it works
9. Timeline
10. Milestones
11. Budget
12. Team

---

## 1. Overview

Email is everywhere, but it's not private or safe. Messages pass through servers that can read them, senders are easy to fake, and links are the most common way people get phished.

QMail will fix this for Qubic. It's designed as a normal inbox — read, write, organize — with four differences:

- Messages are encrypted in your browser. The server only ever holds ciphertext, so it can't read your mail.
- Messages are plain text with no clickable links. The most common phishing trick doesn't work here. URLs show as plain text, so you always see where they go.
- Every message is recorded on-chain. A hash of the message, plus the time it was sent, gives both sides a receipt no one can forge.
- Your wallet is your login. No passwords, no accounts to hack, no fake senders.

This proposal funds building QMail from the ground up: the smart contract, the web app, and the premium features.
---

## 2. Features

The finished app will include:

- **Browser-side encryption.** Subject and body are encrypted before they leave your device (NaCl Box / X25519).
- **No links, no tracking.** Plain-text messages only. URLs are shown, not clickable, so you can't be tricked into following a fake one.
- **On-chain receipts.** Each send stores a content hash plus epoch and tick. Anyone can check a message against the chain.
- **Wallet login.** Sign in by signing a challenge with your wallet. Nothing to phish.
- **Favorites and block list.** Save trusted addresses; block the ones you don't want.
- **Group send.** One message to up to 25 wallets.
- **Shareholder send.** Message every shareholder of a Qubic contract, pulled straight from the chain.
- **Payment alerts (Notifications+).** Get an email when your wallet is paid, showing who sent it and how much.
- **Connect any way.** WalletConnect, MetaMask Snap, vault file, or seed.
- **Verified official wallets.** Wallet addresses provided by the Qubic core team are whitelisted and marked as official, so recipients can tell a genuine core-team sender apart from every other wallet.
- **Core team access.** The Qubic core team gets every feature free, including an exclusive send-to-Computors broadcast.

---

## 3. Why it helps Qubic

- A useful app people open every day, and a real reason to make a wallet.
- Every send, group send, shareholder send, and alert subscription is paid in QU, so QU gets used.
- Fast, cheap ticks make Qubic a good fit for messaging in a way most chains can't match.
- Shareholder send gives every project a direct line to its holders — something no other chain offers.
- The contract and wallet-login code become open-source building blocks other Qubic teams can reuse.

---

## 4. Business model

Sending an email costs a flat 500 QU. That's nothing for a real user but enough to make mass spam pointless. Revenue comes from that fee at scale, plus three paid features, all priced in QU:

| Feature | Price |
| --- | --- |
| Send email | 500 QU per message |
| Group send (up to 25 wallets) | 10,000 QU per send |
| Shareholder send | 25,000 QU per send |
| Payment alerts (Notifications+) | 500,000 QU per month |

The paid features charge the users who get the most value — businesses, project teams, active traders.

Revenue is distributed as:

- 80% to shareholders
- 10% to the dev team (operating costs and updates)
- 5% burned
- 5% to charity

---

## 5. Use cases

- A project messages all its shareholders about a vote or an update, with proof it was delivered.
- A team sends one announcement to 25 members at once.
- A freelancer sends an invoice as a provable message and gets an alert when the client pays.
- A trader or treasury gets an email the moment funds arrive, instead of watching an explorer.
- A legal or contract notice where "I never got it" can be settled by the chain.

---

## 6. What we'll build

1. **QMail.h smart contract** — inbox registry, message anchoring (hash, epoch, tick), fees, and metering for the paid features.
2. **Qubic SDK integration** — wallet signature checks and key derivation.
3. **Web app** — inbox, compose, message view, settings, browser-side encryption, and all four wallet connect methods.
4. **Backend** — wallet login, inbox registration, ciphertext-only message store, content hashing, and a documented API.
5. **Premium features** — favorites/block, group send, shareholder send, and the Notifications+ alert service.
6. **Chain indexer** — watches the contract and wallets to confirm messages and trigger payment alerts.
7. **Launch** — testnet beta, fixes, then mainnet.

---

## 7. Architecture

```
Browser (React)
  encrypt/decrypt, wallet signing, plain-text render
        │  (only ciphertext + signatures leave the browser)
        ▼
Backend (NestJS)
  wallet login, message store, hashing,
  favorites/block, group + shareholder send, alerts
        │  (build / submit / index transactions)
        ▼
Qubic — QMail.h contract
  inbox registry, delivery proofs, shareholder lookup
```

Stack: React, TypeScript, Vite, NestJS, PostgreSQL, tweetnacl, qubic-ts, WalletConnect, MetaMask Snap.

---

## 8. How it works

1. Connect your wallet.
2. Register your inbox so others can reach you.
3. Write a plain-text message and pick a recipient, a group, or a contract's shareholders. Your browser encrypts it.
4. The backend stores the ciphertext, hashes it, and records it on-chain. You get a receipt.
5. The recipient's browser decrypts it. Notifications+ users get an email when their wallet is paid.
6. Anyone can check a message against the chain.

---

## 9. Timeline

Estimated duration: 4–6 weeks.

| Week | Milestone | Date |
| --- | --- | --- |
| 1 | UI mockups, contract architecture docs | Aug 1 – Aug 7 |
| 2 | Alpha prototype, wallet connect, basic messaging | Aug 8 – Aug 15 |
| 3–4 | Smart contract integration, premium features, testing | Aug 16 – Aug 30 |
| 5–6 | Audit and mainnet launch | Sep 1 – Sep 14 |

---

## 10. Milestones

**Milestone 1 (20%)**
- UI mockups (no logic)
- Smart contract architecture

**Milestone 2 (30%)**
- WalletConnect and other connect methods
- Core integrations
- Alpha prototype
- Contract v1

**Milestone 3 (20%)**
- Full integration
- Updated smart contract
- Premium features (group send, shareholder send, favorites, alerts)
- Testing

**Milestone 4 (30%)**
- Security audit
- Mainnet launch

---

## 11. Budget

Total: $13,500 USD

| Item | Cost |
| --- | --- |
| Smart contract | $9,600 |
| Frontend | $1,400 |
| Premium features and indexer | $2,000 |
| Infrastructure, 12 months | $500 |

Paid out M1 20%, M2 30%, M3 20%, M4 30%.

The QU prices for group send, shareholder send, and alerts are user fees, not development costs.

---

## 12. Team

- **Profitphil** — team lead 
- **Double-K** — lead developer
