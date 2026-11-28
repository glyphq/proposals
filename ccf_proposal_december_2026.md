# Glyph: Qubic wallet, mobile beta, and Teams, December 2026 to March 2027

## Request

Send **22,660,000,000 QUBIC** to **`PJWENKHXJMPMPFNHFVJADDUWJHTADMHKMVKCIRHJXEBARJOFZXUHATGELXDJ`** for four months of Glyph work, from **1 December 2026 through 31 March 2027**.

At the seven-day average of **$319.9223 per billion QUBIC** (CoinGecko daily closes, 20 to 26 November 2026, captured 28 November at 00:50 UTC), the request is worth **$7,249.44**, or about **$7,250**.

> **Option 0:** No transfer
>
> **Option 1:** Yes, transfer 22,660,000,000 QUBIC

December is the unfunded gap. The previous grant was 21,440,000,000 QUBIC. At the August reference of $443 per billion it was $9,500; at the current reference of $319.9223 it is about $6,859. The QUBIC was fully spent by late November. This request is not a second payment for December.

The request pays for 80 person-days across three product tracks and the maintenance behind them. The rate is below a commercial contract. None of it pays for work already delivered. This is not Glyph's first request. The previous window is reported below because the record is public, and it explains why this window can add products instead of rebuilding infrastructure. This request funds the next development window and builds the product base for a business around the stack. The aim is a self-sustaining project. That is not guaranteed in four months, but the products below are the path to it.

## What the last window delivered

From 1 September to 28 November, 597 changes reached the main branches across ten repositories. Another 285 changes were developed on a separate branch and merged as the 1.0 release.

| Area | Delivered | Status |
| --- | --- | --- |
| **Wallet** | 1.0.0 and 1.0.1 shipped on 26 November. The overhaul merged as +48,046/-23,952 across 468 files and 285 changes. Five installer formats, published checksums, and automated release checks. The release pages report 891 installer downloads across all releases since May 2026. | Delivered. |
| **dApp path** | Starter rebuilt around three wallet paths. Connect 4.1.0 is current. Relay is stable and required no changes. Request recovery is scheduled for the next release. | Delivered. |
| **Explorer** | Explorer v2 built and deployed to explorer.glyphq.org. Glyph API live. | Delivered. |
| **Operations** | New hosting for the site, API, Explorer, and analytics. Release tooling and automated checks. | Delivered. |

| Item | Value |
| --- | --- |
| Previous request | 1 September to 31 December 2026 |
| Reported delivery | 1 September to 28 November 2026 |
| Allocation | 21,440,000,000 QUBIC, reference $9,500 at $443 per billion |
| Value now | About $6,859 at $319.9223 per billion |
| Spent | Full allocation; closing balance 0 |
| December | Not funded; the FX shortfall this request covers |
| Code signing | Desktop code signing was outside the previous scope. The Apple and Google accounts cover mobile beta distribution only. |
| Records | Available to the CCF on request |

The API, Contracts, and Explorer v2 were built as the data and contract layer for the Wallet and Explorer, not as separately funded products. The website and analytics service support releases and reporting. They are part of the delivery, not a claim on new funds.

The remaining gaps are the Starter deployment and evidence of adoption. This window fixes the first and measures the second.

## What is Glyph today?

Glyph is a Qubic software stack maintained by Alez. It gives people a desktop wallet and gives applications a documented way to request wallet actions. The same stack includes a developer SDK, contract support, a verified data API, an explorer, and documentation.

The desktop wallet, Connect, Relay, API, Explorer, and Docs are live. Contracts is published. The window adds Mobile and Teams on the same layer.

```mermaid
flowchart LR
    subgraph Clients
        T["Teams"]
    end
    subgraph Wallets
        W["Desktop wallet"]
        M["Mobile wallet"]
        S["Local approval and signing"]
    end
    subgraph Shared
        A["Verified data API"]
        C["Connect requests"]
        K["Contract support"]
        R["Relay results"]
    end
    T --> C
    C --> S
    W --> S
    M --> S
    S --> R
    R --> C
    A --- W
    A --- M
    A --- T
    K --- C
    K --- S
```

Desktop and mobile wallets hold the keys and approve every action. Applications send typed requests through Connect. The API serves verified network data. Contracts describe the calls. Relay carries the results.

### What the API, Explorer, and Wallet already do

The API is not a proxy. It connects to Qubic peers over TCP, verifies quorum votes before writing a tick, and stores normalized history. It serves REST resources for ticks, transactions, events, identities, wallets, assets, epochs, prices, analytics, and search. It also publishes server-sent events and WebSocket streams for live ticks, transactions, identity activity, and asset transfers. Reads use cursor pagination, immutable point reads, typed errors, and an OpenAPI description. A status dashboard shows ingest lag, epoch coverage, and data freshness.

The Explorer is built on that API. It shows ticks, transactions, identities, assets, and contracts. It decodes contract inputs, shows transaction effects and counterparties, separates QU flow from balance, and follows live updates.

The Wallet follows the same lifecycle: broadcast, pending, confirmed, failed, or expired. The notification window reports each state as it changes. Multisig requests show owners, approvals, and release state before signing.

Cloudflare measured the last 30 days, 29 October to 28 November 2026:

| Service | Requests | Data served |
| --- | ---: | ---: |
| API | 98,480 | 9.6 GB |
| Explorer | 109,390 | 1.0 GB |

Googlebot and GoogleOther requests are excluded. The API and Explorer serve about 208,000 requests a month. Two integrations are live today: [useqpay.com](https://useqpay.com) and [qubicswap.com](https://qubicswap.com). The baseline is 891 installer downloads from GitHub release assets, 2 live integrations, and about 208,000 requests a month from Cloudflare zone analytics. The integration targets below are growth and retention on that base.

## Products and gates

| Product | What ships by 31 March 2027 | Gate |
| --- | --- | --- |
| **Desktop wallet** | Continuous maintenance and improvements from user feedback: release fixes, dependency updates, smoke-tested builds, and triaged feedback. | Smoke suite green; no open P1; feedback triaged within 7 days. |
| **Mobile wallet** | Published beta: setup, balances, send, receive, history. | Apple and Google accounts; secure storage on both platforms; device testing. |
| **Teams** | Published beta: a public HTTPS URL with create, deposit, release, and two-owner approval working end to end, plus an owner list and activity log. | Multisig vault support in Glyph Contracts; API reads for vault activity. |

Connect, Contracts, Relay, API, Explorer, Starter, and create-glyph-app maintenance is included in the budget but is not a product gate.

Out of scope: app store production releases and mobile dApp request approval. Also out of scope: a general Qubic CLI beyond create-glyph-app and a hosted API service level in this window. Any managed service after the window is optional; the public API and Explorer remain free. No Glyph service holds user keys.

### Priority and deferral

Priority is fixed. The contractual core is desktop wallet maintenance, mobile beta, and docs. Teams is planned and defers first; Mobile defers only after Teams. The desktop wallet, security work, maintenance, and docs are not deferred. The mobile security gate is not deferred. If a track is deferred, its unspent budget is not reallocated without CCF approval; it is returned or held for the deferred track with CCF approval. A deferred track is reported as deferred, not partially shipped. A late approval moves the calendar, not the priority order.

## Milestones

| Month | Work | Exit check |
| --- | --- | --- |
| **December 2026** | Desktop wallet: continuous improvements from feedback. Mobile shell and secure storage. Teams create and deposit. Docs refresh for Wallet and Connect. Contract support for multisig vaults. | Desktop smoke suite green; no open P1. Mobile builds on both platforms. A Teams vault is created and funded in staging. |
| **January 2027** | Mobile beta build. Teams owners, release, and approvals. Docs for Mobile and Teams. API retention beyond the current epoch. | Beta builds distributed. A Teams vault runs end to end. |
| **February 2027** | Security review completed. Mobile beta published after the review passes. Teams beta. Docs for Contracts and API. Contracts 1.0 with multisig vault coverage. Starter deployment and create-glyph-app 0.1.0. | Mobile beta is public. Teams beta is public. Review report and remediation status are published. |
| **March 2027** | Teams published. Desktop wallet continuous improvements. Docs final. Handover package and external reproduction. Final report. | The targets table is reported. Every gate is marked open, passed, or failed. Handover is reproduced by the external reviewer. |

A milestone is met only when its exit check passes and the artifact is linked in the monthly report. The March list is a ceiling, not a floor. A missed exit check triggers the deferral ladder and is not carried as debt.

## Targets

| Metric | Target by 31 March 2027 | Source |
| --- | --- | --- |
| Desktop installer downloads | At least 1,500 all-time cumulative, from 891 | Release download counts |
| Mobile beta installs | At least 150 | Apple and Google beta counts |
| Desktop maintenance | No open P1 at release; feedback triaged within 7 days | Monthly report |
| Active integrations, any request in last 30 days | 5 (2 live today) | Published integration list |
| Production integrations, active after 30 days | 3 (2 live today) | Published integration list |
| Monthly active Relay identities | At least 50; baseline in first report | Relay counts, no telemetry |
| Successful request rate | 90% | Relay session outcomes |
| Relay-approved transactions | At least 75 per month; baseline in first report | Relay counts |
| API uptime | 99.0% monthly | Monthly report |
| API response time | 95% under 500 ms | Monthly report |
| API data lag | 2 ticks or fewer | Monthly report |
| Docs coverage | By 31 March, every shipped product has a section; no stale version references remain | Docs checks |
| Handover reproduction | 1 external wallet build and 1 service deploy | Published report |
| Security | 0 open Critical or High issues in shipped features at release | Advisories page |

Downloads are cumulative installer counts, not unique users. Downloads and installs are reach, not adoption. Adoption is measured by active integrations, distinct Relay identities, and completed requests. Relay counts cover requests approved through Connect; direct wallet sends are outside that number. No user telemetry is collected. The two Relay targets are provisional until the first monthly baseline, then frozen. A missed target is reported with the actual number and the reason. Targets are not changed after the fact.

## Security and disclosure

Self-custody puts seed storage, signing, links, and the updater in the threat model. The window commits to the following.

| Area | Commitment |
| --- | --- |
| **Threat model** | Review seed storage, signing, links, the updater, internal app channels, and each new contract call before its mainnet release. |
| **Testing** | Unit and integration tests for signing, request matching, and approval display. Contract-call tests on the local Qubic testnet. Fuzz parsing and contract decoding. Dependency audit and published checksums. |
| **External review** | An independent, $550 focused review of mobile secure storage, signing, transaction-request parsing, approval display, the desktop updater, and deep-link paths before the mobile beta and Teams beta. The reviewer is engaged by 31 January 2027, and the name is published when engaged. If no reviewer is engaged by that date, the $550 returns to the CCF and the mobile and Teams betas do not ship. The report and remediation status are published. |
| **Reviewed scope** | External: mobile secure storage, signing, request parsing, approval display, desktop updater, deep-link paths. Internal: contract calls. The rest of the stack is not independently reviewed. |
| **Findings** | The review records the commit hashes and release versions under review. Publish severity, fix status, and unresolved risks before the mobile beta. Each release note lists reviewed areas and unresolved risks. A focused review is not a certification of the whole stack. |
| **Release gate** | No desktop release, mobile beta, or Teams beta ships with an open Critical or High finding in the reviewed paths. Critical fixes ship before the release that contains the affected feature. |
| **Release cadence** | After this window, the desktop wallet moves to weekly automatic releases. Each release carries published checksums and a short change note. The cadence shortens the time a security fix stays unreleased and reduces the chance of a known issue staying in use. |
| **Vulnerability handling** | Private contact, 72-hour triage, critical fix within 7 days, advisory within 7 days of a fix. If users are at risk, a mitigation note goes out within 72 hours, before the fix if needed. |
| **Disclosure** | A security policy page, an advisories page, and no silent fixes. |

## Why is this safe?

The seed list is encrypted on disk with AES-256-GCM. The encryption key is derived from the user's password with PBKDF2-HMAC-SHA256 at 600,000 iterations, a 32-byte random salt, and a 12-byte random nonce per encryption. The envelope stores the version, iteration count, salt, nonce, and ciphertext. Decryption rejects iteration counts below 100,000 or above 2,000,000; the current default is 600,000. The 600,000 setting is in line with [OWASP's PBKDF2-HMAC-SHA256 guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

Local app state, including contacts and notes, is encrypted with a separate AES-256-GCM key. That key is random, 256 bits, and kept in the OS credential store: macOS Keychain, Windows Credential Manager, or Linux Secret Service. On Linux, a copy is also kept in a file readable only by the user (0600), because Secret Service is not guaranteed. The seed encryption is independent of that key, so a metadata-key compromise does not expose the seed list.

How hard is it to break? A direct AES-256 key search is not practical. The realistic attack is guessing the password. Each guess costs 600,000 PBKDF2-HMAC-SHA256 iterations plus the AES-GCM work. At that cost, a high-end GPU tests thousands of candidate passwords per second, not billions. A five-word diceware passphrase has about 64 bits of entropy, which puts an offline search out of reach for a casual attacker. A short or reused password does not. The wallet cannot make a weak password strong.

GCM authenticates the ciphertext. A modified envelope fails decryption instead of returning altered data. A fresh salt and nonce are generated for every encryption and password change.

Unlocked seeds are held in native memory in zeroizing buffers and cleared on lock. Signing and seed copy run in the native process. The current release does not write the password to disk, and biometric unlock is disabled.

The implementation is public: [wallet envelope](https://github.com/glyphq/wallet/blob/main/src-tauri/src/wallet_crypto/crypto.rs), [local state encryption](https://github.com/glyphq/wallet/blob/main/src-tauri/src/store_crypto/encryption.rs), [key storage](https://github.com/glyphq/wallet/blob/main/src-tauri/src/store_crypto/key_storage.rs).

## Path to sustainability

## Sustainability without a paywall

Glyph is not proposing custody or a token, and it is not planning to paywall the public products. The Wallet, Connect, Contracts, API, Explorer, Docs, and Teams beta remain available without a paywall. Any paid work is optional managed service for teams that want it, not a gate on existing features.

- Managed Glyph API and Explorer for teams that need uptime, history, and no infrastructure work. The public instances remain free.
- A managed Teams workspace for organizations that need hosting and support. The Teams beta remains free; signing stays in the wallet.
- Integration support and custom work for Qubic projects.

Hosting currently costs $125 a month. The first goal is for optional managed or support revenue to cover that floor. The next is one paid maintainer day per week. Full independence is a longer horizon and is not claimed in this window. The March report publishes the run-rate, active integrations, and which optional service has paying demand.

## Continuity and handover

Glyph is maintained by [Alez](https://github.com/alez04). Over the past year Alez has delivered work in the official Qubic repositories:

| Work | Delivered |
| --- | --- |
| Official wallet extension | Onboarding, security hardening, dApp provider, pending transaction lifecycle, and UI fixes. 207 commits. [source](https://github.com/qubic/wallet-extension/commits?author=alez04) |
| qubic-typescript | Created and maintained the TypeScript SDK, the vault package, releases, and docs. 538 commits. [source](https://github.com/qubic/qubic-typescript/commits?author=alez04) |
| Explorer frontend | Contract input decoding, historical decoding, and contract decoder updates. 10 commits. [source](https://github.com/qubic/explorer-frontend/commits?author=alez04) |

Alez is committed to building on Qubic for as long as the ecosystem allows. The handover test below is the continuity check. The mitigation is public source, a handover package, and a clear stop rule.

| Scenario | Action |
| --- | --- |
| 7 to 14 days unavailable | Publish a status note. Work pauses. No funds are spent. |
| More than 30 days unavailable | Unspent funds return to the CCF contract (index 8) within 14 days. The handover package is published. Repositories remain public. |
| Permanent stop | The Wallet, Connect, and Contracts are MIT and can be forked. Release artifacts and docs remain. No service lock-in. |

By 31 March, publish a handover package with the architecture, build and release steps, release recovery, deployment runbooks, and incident contacts. An external reviewer then builds the desktop wallet from a clean checkout, deploys one service from the runbook, and signs one release checklist. The result is published. The reviewer and the package reduce the risk but do not remove it.

## Budget and workload

| Line | USD | Person-days | Coverage |
| --- | ---: | ---: | --- |
| Desktop wallet maintenance and continuous improvements | **$2,800** | 30 | Release maintenance, feedback-driven fixes, smoke suite, checksums, dependency work. |
| Mobile wallet beta | **$900** | 16 | Mobile app shell, secure storage on both platforms, device builds, Apple and Google beta setup. |
| Teams | **$1,250** | 20 | Vault management, approvals, activity, and beta support. |
| Docs and developer stack | **$1,126** | 11 | Product docs, API reference, docs checks, Connect 4.2, Contracts 1.0 with multisig vault coverage, Starter, create-glyph-app, API and Explorer maintenance. |
| Security review | **$550** | 3 | Reviewer stipend plus internal coordination and fixes. The 3 person-days are coordination, not the review fee. |
| Hosting and store accounts | **$624** | | $500 hosting ($125 a month for four months) plus $124 for Apple and Google accounts. |
| **Total** | **$7,250** | **80** | **22,660,000,000 QUBIC at $319.9223 per billion.** |

The labor envelope is $6,076 for 77 delivery days, about $79 per day. The security line is a separate review. The paid scope is 20 person-days a month. Those are paid hours, not the full workload. Alez works additional unpaid hours to cover the rest. Those hours and any overrun are not billed to the CCF.

| Measure | Previous request | This request | Change |
| --- | ---: | ---: | ---: |
| Total | $9,500 | $7,250 | -23.7% |
| Months | 4 | 4 | |
| All-in monthly | $2,375 | $1,813 | -23.7% |
| Labor monthly, excluding security and hosting | $2,125 | $1,519 | -28.5% |
| QUBIC | 21,440,000,000 | 22,660,000,000 | +5.7% |

The all-in monthly cost falls 23.7% because the total is $7,250 over the same four months, down from $9,500. Operations are $156 a month ($500 hosting for four months plus $124 accounts). The labor rate falls 28.5%. The QUBIC amount is 5.7% higher because the token price is lower. The dollar request is 23.7% smaller.

This request covers December through March. December is not a second payment for the same work.

## Price reference

Seven daily closes, 20 to 26 November 2026, using CoinGecko's 00:00 UTC snapshots. The 26 November close is the 27 November 00:00 snapshot.

| Date (UTC) | USD per billion QUBIC |
| --- | ---: |
| 20 November 2026 | 326.2097 |
| 21 November 2026 | 321.0569 |
| 22 November 2026 | 310.1086 |
| 23 November 2026 | 321.6627 |
| 24 November 2026 | 325.8705 |
| 25 November 2026 | 319.1800 |
| 26 November 2026 | 315.3675 |
| **Seven-day average** | **319.9223** |

The sum of the seven values divided by seven is $319.9223 per billion. 22,660,000,000 QUBIC times $319.9223 per billion is $7,249.44, stated as approximately $7,250. The QUBIC amount is fixed at submission. The CCF can reconfirm the reference value at the transfer date; the QUBIC amount does not change.

## QUBIC sale policy

Sell one quarter of the grant each month, 5,665,000,000 QUBIC, in ten clips of 566,500,000 QUBIC. The sale is QUBIC-denominated. The USD figures below are illustrations at the reference price, not caps on the QUBIC amount. There are two limits: the 0.5% trailing seven-day median daily volume participation cap, converted to QUBIC at execution, and a proceeds ceiling at 100% of the reference monthly value. Never sell more than 5% below the seven-day volume-weighted average price. This is a time-weighted average sale with a participation cap and a price floor. MDV7 and VWAP7 use CoinGecko's aggregate series, cross-checked against the four venues.

```
Q = 22,660,000,000 / 4 = 5,665,000,000 QUBIC per month
q = Q / 10 = 566,500,000 QUBIC per clip
M = 7,250 / 4 = 1,812.50 USD per month
V = 0.005 x MDV7
cap_q = V / execution_price
sell_q = min(q, cap_q)
floor = 0.95 x VWAP7
```

```mermaid
flowchart TD
    A["Monthly sale: 5,665,000,000 QUBIC"] --> B["10 clips of 566,500,000 QUBIC"]
    B --> C{"Price at or above 0.95x VWAP7?"}
    C -- Yes --> D["Limit order, at most 0.5 percent of MDV7"]
    D --> E["Fill recorded across two venues"]
    C -- No --> F["Carry clip to next day, up to 5 days"]
    F --> G{"Month blocked?"}
    G -- Yes --> H["Carry the sale forward and report it"]
    G -- No --> C
    E --> I["Monthly treasury note"]
    H --> I
```

Execute a clip only when the best limit price is at or above the floor. If the market is below the floor, carry the clip to the next trading day, up to five days, then into the next month. If the floor blocks a full month, the unsold amount carries forward and the treasury note says so. If `cap_q` is below `q`, sell `cap_q` and carry the remaining QUBIC to the next day. Route each clip across at least two of LBank, Gate, MEXC, and XT by trailing volume share. No market orders.

For 20 to 26 November, MDV7 was about **$863,674**. The seven daily volumes were $908,419, $955,635, $883,408, $761,591, $743,054, $748,049, and $863,674; the median is $863,674. The 0.5% volume cap is **$4,318**, about **13.5 billion QUBIC** at the reference price. The 566.5 million QUBIC clip is about **0.02% of MDV7** at that price. The full monthly sale is about **0.01% of monthly volume**. The cap is a guardrail for thin days. It does not bind at current liquidity.

If the month's 5,665,000,000 QUBIC would fetch more than $1,812.50, sell only enough QUBIC to raise $1,812.50 and hold the rest. If it would fetch $1,812.50 or less, sell the full 5,665,000,000 QUBIC and accept the lower USD. The retained QUBIC remains grant funds, not personal funds. It is reported monthly and at the end of the window is returned to the CCF or carried forward only with CCF approval. A lower price is not a claim for a top-up.

Publish a monthly treasury note with the date, QUBIC sold, USD received, average price, venues, and transaction hashes. The first sale happens no earlier than seven days after the funds arrive.

## Governance

- Funds go to `PJWENKHXJMPMPFNHFVJADDUWJHTADMHKMVKCIRHJXEBARJOFZXUHATGELXDJ`.
- The transfer is a single amount. Monthly reports, the refund obligation, and the release gate are the accountability checkpoints. The recipient will accept a CCF-controlled return address or second signer if the CCF requires one before transfer. Otherwise the return obligation sits with the maintainer.
- A monthly public update covers shipped work, slipped work, spending, targets, gates, and the treasury note, with links to releases and the actual adoption numbers.
- Monthly treasury notes are public. The CCF or an independent community reviewer can check them against the public address balance and request the underlying records.
- A final report on 31 March maps each target and deliverable to a release, package version, link, or change record.
- Unspent funds return to the CCF contract (index 8) within 14 days of the final report or a stop decision. The transaction hash is published. Carry-forward happens only with CCF approval.
- Source is public. Wallet, Connect, and Contracts are MIT licensed.
- Security reports go through the security policy page.

## References

- [Glyph Wallet 1.0.1](https://github.com/glyphq/wallet/releases/tag/v1.0.1)
- [CoinGecko Qubic market data](https://www.coingecko.com/en/coins/qubic)
- [Glyph Connect 4.1.0](https://github.com/glyphq/connect/releases/tag/v4.1.0)
- [Glyph Contracts](https://github.com/glyphq/contracts)
- [Glyph API status](https://api.glyphq.org/status)
- [Glyph Explorer](https://explorer.glyphq.org)
- [Glyph Docs](https://docs.glyphq.org)
