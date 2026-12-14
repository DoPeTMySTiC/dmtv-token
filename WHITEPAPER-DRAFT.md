# DruiD MagicaL TokeN VisioN (DMTV) — Whitepaper Draft v2

**Status: DRAFT — published for transparency only, not a final whitepaper,
not for sale, no deploy before legal advice.**
Prepared 2026-12-12 from the design locked the same day. Legal review was
requested on 2026-12-14. Nothing in this draft is a promise of profit,
return, dividend or buyback.

---

## 1. Vision

DruiD MagicaL TribE was founded in Goa in 2016, with roots in the Greek party
and festival scene long before that. Its direction is festivals in its own
private space in Evia, Greece, and a self-sufficient natural community built
from scratch: non-hybrid seeds, solar power, its own food, care for animals,
music and art — "less money, more life". A way of living that should not be
"alternative", but basic.

DMTV is the tribe's own community token, so that independence does not stay
in words: our own coin, through crypto, for the tribe economy.

## 2. Token identity

- Name: **DruiD MagicaL TokeN VisioN** (case sensitive)
- Symbol: **DMTV** (DMT was dropped: Dream Machine Token and DarkMeta already
  use DMT on Gate; DMTV was not found there at the 2026-12-12 check)
- Total supply (design): **1,000,000 DMTV**
- Decimals (design): **18**
- Visual identity: the locked circular Tree-of-Life coin and the unified
  banner animation. These are final and are not to be redesigned.

### Platform question that must be answered before any deploy

Gate Fun was inspected on 2026-12-12. Its create-token form has **no supply
and no decimals fields** — those parameters are fixed by the platform and are
still unknown. The 1,000,000 / 18 design above therefore may not be
deployable as-is on Gate Fun. Before any deploy we must either confirm Gate
Fun's fixed parameters in the app and re-lock the design to them, or deploy
our own contract where supply and decimals are ours to set. The form also
warns that once created, token information cannot be modified, and its tax
and community-incentive options are immutable after creation — so those
choices are made once, after legal advice, not before.

## 3. Utility — what DMTV is for

- Event access and discounts, under the terms announced with each event
- Festival ticket use (access / discount / payment option under event terms)
- Merch and market perks
- Community perks and non-binding community voice
- NFT holder perks, where announced

Utility is access and participation. DMTV is not sold as an investment and
carries no promise of profit or return.

## 4. Allocation (locked 2026-12-12)

| Allocation | % | DMTV | Purpose |
|---|---:|---:|---|
| Community / Events | 40 | 400,000 | Event budgets and community rewards, approved in advance |
| Liquidity (locked) | 20 | 200,000 | Liquidity, locked minimum 12 months, proof published |
| Treasury | 15 | 150,000 | Tribe operations, multisig 2-of-3 when the entity is set, monthly report |
| Team (vesting) | 10 | 100,000 | 12-month cliff, then 24-month linear monthly release (~4,166.67/month, months 13–36) |
| Artists / Contributors | 10 | 100,000 | Releases per delivered contribution, max 25,000/quarter unless approved |
| Airdrops / Marketing | 5 | 50,000 | Small hot wallet, anti-sybil rules, refilled only from this allocation |

Percentages are of the design supply. If the platform's fixed supply differs,
the same percentages apply and the absolute numbers are recalculated and
re-locked before deploy — never silently.

## 5. Wallets and security

- A dedicated DMTV wallet was prepared on 2026-12-12, separate from
  personal wallets. Recovery material is held offline and never shared.
- Separate wallets per allocation; hardware wallet for treasury and team.
- Recovery backups held offline in two places.
- Small test transfer first; allocation addresses published after deploy.
- No initial buy amount has been decided — that decision comes after the
  lawyer, not before.

## 6. Roadmap

1. **Legal first:** written opinion on issuing and promoting
   DMTV in Greece/EU (MiCA classification, whitepaper/notification duties,
   tax treatment), together with Secret Sound and the non-profit setup.
2. **Issuer:** decide who issues — an individual or the non-profit legal
   entity once established — and align public wording with that reality.
3. **Platform:** confirm Gate Fun fixed parameters vs. own contract; lock
   tax / community-incentive choices; finalise this whitepaper with the
   lawyer's wording.
4. **Deploy:** only after 1–3. Publish contract address, allocation wallets
   and liquidity lock proof.
5. **Community use:** first event/merch utility under published event terms,
   monthly treasury reporting.

## 7. Risks and honest limits

- A community token can lose all value; liquidity may be thin or absent.
- Platform rules (Gate Fun) can change; immutable creation choices cannot be
  undone.
- Regulation in Greece/EU is evolving; classification decides what may be
  offered, to whom, and with what disclosures.
- Keys are responsibility: a lost seed is a lost wallet.
- Nothing here is investment advice, and no return is promised or implied.

## 8. Open questions for the lawyer

1. MiCA classification of DMTV as designed (utility/community token) and any
   whitepaper, notification or authorisation duty in Greece.
2. Who should be the issuer, and what public wording is safe before the
   non-profit entity exists?
3. Tax treatment of allocation, airdrops, event-ticket use and any initial
   buy; invoicing where DMTV is accepted for goods/tickets.
4. Gate Fun fixed supply/decimals and immutable tax/incentive settings —
   legal effect of each option, and whether an own contract is cleaner.
5. Marketing limits: what may be said publicly (announcement draft exists,
   unpublished) without creating an investment offer.
6. Interaction with Secret Sound and the NFT T-shirt threshold wording, so
   all three projects use one consistent legal line.

---

*Draft v2, 2026-12-12. Supersedes the 339-byte WHITEPAPER-DRAFT.md stub and
expands WHITEPAPER-OUTLINE.md. Do not publish before the lawyer's written
opinion.*

## 9. Safeguards — δικλείδες ασφαλείας

Researched 2026-12-14 from comparable community/social token practice and
MiCA whitepaper guidance. These are design commitments to be confirmed
with legal advice before any deploy. None of them is a promise of value.

### 9.1 Contract safeguards
- **Fixed, hard-capped supply in code**, not only in documents. No mint
  function after initial creation, or minting only by multisig/governance
  with a public cap. Any burn mechanic documented before deploy: when,
  by whom, and how it is recorded.
- **Audited libraries only** (for example OpenZeppelin AccessControl),
  verified source code published on the block explorer, and the contract
  code added to this repository before deploy for public inspection.
- **Privileged functions disclosed**: mint, burn, pause, tax/fee changes,
  blacklist, upgrade/proxy. If any exist, they sit behind multisig plus
  a timelock (48 hours is the common baseline), never a single key.
  Prefer a non-upgradeable contract; if upgradeable, the upgrade path
  and who can trigger it are published in advance.
- **Independent audit before public launch** where budget allows, and
  the whitepaper states whether the technology was audited and what the
  outcome was, as MiCA Annex I expects. An audit is a snapshot, so it
  is paired with monitoring below.
- **Continuous monitoring and circuit breakers**: on-chain alerts for
  anomalous transfers, sudden minting, or treasury movement, with a
  published incident-response contact and pause procedure.

### 9.2 Treasury and key safeguards
- **Multisig from day one** for treasury, community/events, and contract
  ownership: 2-of-3 minimum for a small tribe treasury, moving to
  3-of-5 as signers grow. Hardware wallets for all signers, no hot
  wallet holding treasury funds.
- **Public, labelled allocation wallets** published after deploy, with
  monthly treasury reporting. Obscurity is treated as a risk, not a
  feature.
- **Separation of duties**: the person proposing a spend is not the only
  person who can execute it. Airdrop/marketing hot wallet stays small
  and is refilled only from its own allocation, with anti-sybil rules.

### 9.3 Liquidity and anti-rug safeguards
- **Liquidity locked minimum 12 months** (24 preferred) in a recognised
  on-chain locker, 100% of initial liquidity unless a reason is
  published in advance, with the lock transaction linked here before
  launch. Consider burning a percentage of LP tokens for a permanent
  floor, only if legal advice confirms it fits the utility design.
- **No team unlock at launch**: team allocation keeps the 12-month
  cliff and 24-month linear vesting already locked, enforced by a
  vesting contract on-chain, not by promise. Initial circulating supply
  kept low (under ~15% is the common anti-dump baseline).
- **Anti-whale / anti-dump mechanics only if documented**: max wallet
  or max transaction limits, sell cooldowns, or transfer taxes reduce
  fungibility and can harm legitimate community use, so any such
  mechanic is published with its rationale and a removal timeline
  before deploy, never added silently. Broad distribution and vesting
  are preferred over hidden limits.
- **Governance friction**: quorum, voting delay, and timelocked
  execution for treasury decisions, so one large holder cannot drain
  funds in a single transaction.

### 9.4 Disclosure and MiCA safeguards
- **Whitepaper as regulated disclosure, not marketing**: offeror/issuer,
  project, offer, token rights and obligations, underlying technology
  (chain, standard, mint/burn/pause/upgrade, admin keys and holders),
  specific risks, and environmental impact of the consensus mechanism,
  following MiCA Article 6 / Annex I structure.
- **Notification before publication** if required: MiCA whitepapers are
  notified to the national competent authority at least 20 working days
  before publication; the regulator does not approve in advance but can
  require changes or suspend an offer. Whether an exemption applies
  (small offer, existing utility, limited network) is a legal question,
  not an assumption.
- **Marketing matches the whitepaper**: no claims about future value,
  no profit language, mandatory risk statements, and a 14-day
  withdrawal right where MiCA requires it for retail buyers.
- **Issuer is a legal person** before any public offer, which is why
  constituting the non-profit κολεκτίβα comes first in the roadmap.
- **Funds safeguarding** during any offer period, with a published
  refund path if an offer is cancelled, as MiCA requires.
- **Platform-parameter disclosure**: if a launch platform imposes its
  own supply, decimals, bonding curve, tax, or incentive settings, the
  final whitepaper states those parameters exactly and explains their
  effect on characterisation and issuer responsibility before deploy.

### 9.5 Community safeguards
- Utility terms published per event before tickets or merch are offered
  for DMTV; discounts and access are never implied beyond those terms.
- Clear support and incident channel, published allocation dashboard or
  explorer links, and regular reporting so holders can verify locks,
  vesting, and treasury balances themselves.
- Education first: every public announcement repeats that DMTV is a
  community utility token, can lose all value, and is not an investment.

*Sources consulted 2026-12-14: anti-rug / token launch safeguard guides
(multisig, liquidity lock 12–24 months, vesting cliff/linear, timelocks,
monitoring) and MiCA whitepaper guidance (Article 6 / Annex I,
20-working-day notification, liability for incomplete or misleading
disclosure). Final wording subject to legal advice.*

## 10. Real-life / RWA character

DMTV is designed as a **real-life community utility token with an RWA
(Real World Assets) character**: its intended use is tied to real
things and real participation — festival access under published event
terms, merch and market products, community perks, and the tribe's
real economy in Evia, Greece — not to screen speculation.

Careful wording matters here. Calling DMTV "RWA" in this draft
describes that real-life orientation only. It does **not** mean DMTV
represents ownership of land, a share in an asset, a security, a
financial instrument, or a claim on profits. Whether any future
feature would change the legal classification under MiCA or Greek law
is exactly what the requested legal opinion must confirm before any
deploy, offer, or public promotion.

## 11. Milestones / Roadmap

Design-phase milestones only. No dates are promised and no launch is
announced. Each milestone must be completed and publicly reported
before the next one begins.

- **M0 — Design locked (done, 2026-12-12):** name, symbol, supply,
  allocation, vesting draft, locked coin/banner visuals.
- **M1 — Community entity first:** constitute the DruiD MagicaL TribE
  collective as a non-profit legal entity in Greece, so the issuer,
  rights holder and tax treatment are clear.
- **M2 — Legal opinion:** written MiCA / Greek-law opinion on
  classification (community utility, real-life/RWA character),
  whitepaper, notification, tax/VAT and permitted public wording.
  No deploy or offer before this.
- **M3 — Final whitepaper:** lawyer-checked final version replacing
  this draft, with exact utility terms per event/product.
- **M4 — Contract and safeguards:** audited contract code published
  for inspection, multisig treasury, liquidity lock, vesting locks,
  labelled public wallets.
- **M5 — Testnet rehearsal:** full deploy/claim/utility rehearsal on
  testnet, community testing, no real value.
- **M6 — Controlled launch:** only if M1-M5 are complete and legal
  advice permits it, with published allocation wallets, lock proofs
  and anti-scam official-links page.
- **M7 — Real-life utility:** first festival/event and merch utility
  under published terms, then a public report on what was delivered.

No milestone promises profit, price appreciation, yield, dividends,
buybacks, or redemption rights.

![DMTV milestones rune crystals](assets/DMTV-milestones-rune-crystals.jpg)
