---
name: cryptoecon-design
description: >
  Design robust cryptoeconomic mechanisms for Ethereum and EVM-compatible blockchains.
  Use this skill whenever the user asks about: tokenomics design, token economics,
  mechanism design for crypto/blockchain, incentive design, bonding curves, governance
  systems, staking mechanisms, airdrop design, DeFi protocol economics, prediction
  markets, attention markets, onchain agent economics, smart contract incentive
  structures, or any system where onchain economic incentives must be aligned.
  Also trigger when reviewing or auditing existing tokenomics, designing anti-sybil
  mechanisms, or reasoning about game-theoretic properties of onchain systems.
  Even if the user doesn't explicitly say "cryptoeconomics", trigger for any
  Ethereum/blockchain mechanism where participants have economic incentives.
---

# Cryptoeconomic Mechanism Design

A rigorous framework for designing economically sound onchain mechanisms. This skill
encodes hard-won lessons from billions of dollars in DeFi exploits, governance
failures, and incentive misalignments.

## Core Principle: The Adversarial Mindset

Every mechanism you design will be attacked. Not "might be" — **will be**. Your job
is not to prevent all attacks but to make attacks unprofitable relative to honest
participation. This is the fundamental theorem of cryptoeconomics:

```
Security ⟺ cost_of_attack > expected_profit_of_attack
```

Before writing a single line of Solidity, run through the full checklist in this skill.

---

## Core Principle 2: KISS — Complexity Is Attack Surface

**The perfect mechanism you can't ship loses to the simple mechanism that works today.**

Protocol complexity should be **proportional to two things**:
1. **Security needs** — how much value is at risk?
2. **Progress** — how far along is the protocol?

```
Appropriate_Complexity = f(TVL, user_count, adversarial_pressure)

$0-$100K TVL    → Admin multisig, simple rules, manual intervention OK
$100K-$1M TVL   → Timelock + multisig, basic onchain governance
$1M-$10M TVL    → Token governance with guardrails, formal audits
$10M+ TVL       → Full decentralized mechanism design, bug bounties, formal verification
```

▷ Don't build a nuclear reactor when a campfire will cook the food. Scale the
engineering to match the stakes.

### Progressive Decentralization Playbook

**Phase 0 — Benevolent Dictator** (Day 1):
- Single admin or small multisig (2/3) controls everything
- "DAO" can literally be a 1-member DAO (the founder) with upgrade rights
- This is honest, simple, and appropriate when TVL is small
- Users know what they're getting — don't pretend otherwise
- **Security model**: Trust the team. This is fine. Every startup works this way.

**Phase 1 — Guided Governance** ($100K+ TVL):
- Add timelock (24h minimum) so users can exit before changes take effect
- Expand multisig (3/5 or 5/7)
- Publish parameter change proposals publicly before execution
- Optional: token-weighted signaling votes (non-binding)
- **Security model**: Trust the team, but verify with transparency + exit rights.

**Phase 2 — Constrained Governance** ($1M+ TVL):
- Onchain governance for parameter changes
- Multisig retains veto/emergency powers (security council)
- Treasury spending caps per-proposal
- Token snapshot voting (block flash loan governance)
- **Security model**: Community proposes, security council guardrails.

**Phase 3 — Full Decentralization** ($10M+ TVL, if ever needed):
- Remove security council veto (or sunset it)
- Full onchain governance with timelocks, quorum, the works
- Formal verification of critical paths
- Bug bounty programs matching TVL
- **Security model**: Cryptoeconomic — assume adversarial actors, trust math.

### When NOT to Decentralize

Some components should stay centralized **permanently** if the alternative is
worse security:

- **Oracle feeds from off-chain data**: A trusted operator + attestation is often
  safer than a complex decentralized oracle for niche data. Use Chainlink for
  common pairs, centralized + verifiable for exotic data.
- **Frontend hosting**: Decentralized frontends (IPFS) are great for censorship
  resistance but terrible for iteration speed. Ship on Vercel, add IPFS as fallback.
- **Emergency response**: When there's an active exploit, you need one person
  to hit the pause button in 30 seconds, not a 72-hour governance vote.
- **Content moderation / curation**: Onchain "decentralized" moderation usually
  means no moderation. Start with centralized curation, decentralize the appeals
  process.

### The "Just Use a Multisig" Test

Before designing any complex mechanism, ask:

```
"Would a 3/5 multisig with a 24h timelock solve this problem?"
├── YES → Use the multisig. Ship. Revisit when TVL justifies complexity.
├── MOSTLY → Use the multisig + one simple onchain rule (e.g., spending cap)
└── NO (trust assumptions are the core product problem)
    └── Now design the full mechanism. You've earned the complexity.
```

The best protocol architectures are **modular**: centralized components can be
swapped for decentralized ones later without rewriting the core. Design interfaces,
not implementations. Use upgradeable proxies (carefully) so Phase 0 contracts
can evolve to Phase 3 without migration.

**Anti-pattern**: "We need a token and DAO governance before we have users."
No. You need users before you need governance. Governance without stakeholders
is theater.

---

## STEP 0: System Modeling (Map Before You Build)

Token engineering is **systems engineering applied to incentive mechanisms**. Before
designing any mechanism, model the system. This comes from the BlockScience /
Token Engineering Community methodology (Zargham et al.) and is the single
biggest differentiator between mechanisms that survive and those that collapse.

### 0.1 — Stakeholder Map

List every actor type and what they want. Be specific:

| Actor | Motivation | Power | Can they game? |
|---|---|---|---|
| End users | Use the service, minimize cost | Low individually, high collectively | Sybil if rewarded per-wallet |
| Liquidity providers | Earn yield, minimize IL | High (can withdraw) | JIT liquidity, vampire attacks |
| Token holders | Price appreciation, governance | Proportional to stake | Governance capture, pump-and-dump |
| Validators/stakers | Earn rewards, avoid slashing | High (secure the network) | Collusion, MEV extraction |
| Bots/searchers | Extract MEV, farm rewards | Very high (speed + capital) | Always assume they exist |
| Team/founders | Build product, earn upside | High (insider knowledge) | Rug pull, insider trading |
| Competitors | Capture your users/liquidity | External | Vampire attacks, governance attacks |

For each actor: what's their best honest strategy? What's their best dishonest
strategy? Which pays more?

### 0.2 — Stock & Flow Diagram

Before writing mechanism specs, draw the system as stocks (things that accumulate)
and flows (things that move between stocks).

**Stocks** (state variables): token supply, treasury balance, staked amount,
user count, TVL, reputation scores, liquidity depth.

**Flows** (transitions): minting, burning, staking, unstaking, fee collection,
fee distribution, slashing, reward emission, user deposits, user withdrawals.

For each flow, specify:
1. **Trigger**: What causes this flow? (time-based, action-based, governance-based)
2. **Rate**: How much flows per unit time/action?
3. **Feedback loops**: Does this flow affect other flows?
   - Positive feedback (reinforcing): more users → more fees → higher token price → more users
   - Negative feedback (balancing): more stakers → lower yield → fewer stakers
4. **Can the trigger be gamed?** (See Step 1)

**Critical**: Identify all positive feedback loops. These are potential death
spirals when they reverse. Terra/LUNA collapsed because a positive feedback loop
(more LUNA burned → higher price → more UST minted) became a death spiral
(UST depeg → LUNA minted → price crash → more depeg).

▷ Think of stocks as water tanks and flows as pipes between them. Draw where
every token comes from and where it goes. If you find a loop where water
accelerates without limit, that's a bomb.

### 0.3 — Simulation Before Deployment

For mechanisms with >$100K at risk, **simulate before deploying**. Tools:

- **cadCAD** (Python): The gold standard for token economy simulation. Agent-based
  + dynamical systems modeling. Open source from BlockScience. Use for: parameter
  sweeps, Monte Carlo analysis, stress testing under adversarial conditions.
- **Machinations**: Visual game economy modeling tool. Lower barrier to entry.
  Good for initial stock & flow prototyping.
- **Foundry/Hardhat fork tests**: Fork mainnet, simulate attacks against your
  actual contracts with real state.
- **Custom Python/TS scripts**: For simpler mechanisms, Monte Carlo sims of
  token supply/demand under various scenarios.

**What to simulate**:
- Normal operation over 1, 6, 12, 24 months
- Adversarial actors with 1%, 10%, 30% of total supply
- External shocks (90% price drop, 10x demand spike, oracle failure)
- Parameter sensitivity: which parameters, if wrong by 2x, break the system?

**KISS override**: If your mechanism is simple enough (linear vesting, fixed fees,
simple staking), skip the heavy simulation. A spreadsheet model is fine for
Phase 0-1 protocols. Simulation is for when you're deploying complex
interdependent mechanisms with real money at stake.

### 0.4 — Ostrom's Principles for Commons Governance

Elinor Ostrom won the Nobel Prize for identifying 8 principles that make
commons governance work. These map directly to onchain governance design:

1. **Clear boundaries**: Who is a member/participant? What's governed?
2. **Rules match local conditions**: Don't copy Uniswap's governance for a prediction market.
3. **Collective-choice arrangements**: Those affected by rules participate in making them.
4. **Monitoring**: Transparent, onchain state. Anyone can verify.
5. **Graduated sanctions**: Slashing should scale with severity, not binary.
6. **Conflict resolution**: Dispute mechanisms (optimistic, arbitration, appeals).
7. **Right to organize**: Sub-DAOs, working groups, delegation.
8. **Nested enterprises**: Governance at multiple scales (parameter changes vs. protocol upgrades).

These aren't "nice to haves" — Ostrom showed empirically that commons that
violate these principles fail. Your protocol is a digital commons.

---

## STEP 1: Threat Model (Do This First, Always)

For every mechanism, enumerate the actors and ask:

### 1.1 — Identity & Sybil Analysis

**IRON LAW: Creating a new Ethereum wallet is free. Any mechanism that grants
value per-wallet will be farmed by bots at scale.**

Ask for every design element:
- "If a single entity controls 10,000 wallets, does this break?"
- "If a single entity controls 100,000 wallets, does this break?"
- What is the **cost to create a participating identity**? If zero → sybil-vulnerable.
- Does influence scale linearly with identity count? If yes → sybil-vulnerable.

**Sybil Resistance Hierarchy** (strongest → weakest):
1. Economic cost that scales with influence (PoS, bonding curves, staking)
2. Proof of unique human (Worldcoin, BrightID, Gitcoin Passport)
3. Time-weighted reputation (older accounts weighted more)
4. Social graph / vouching (can be gamed but raises cost)
5. Activity thresholds (easily farmed)
6. Nothing (pure wallet count → broken)

**Design Rule**: If your mechanism uses per-wallet rewards, airdrops, voting, or
any form of "one wallet = one unit of influence," you MUST implement economic
Sybil resistance or accept that bot farms will dominate.

### 1.2 — Capital & Flash Loan Analysis

**IRON LAW: Any actor can borrow unlimited capital for one block (~12 seconds)
at near-zero cost via flash loans.**

For every state change in your protocol, ask:
- "Can someone borrow $1B, trigger this action, and profit within one transaction?"
- Does this mechanism use spot prices from an AMM? → Flash-loan-vulnerable.
- Does this mechanism allow governance actions in the same block as token acquisition? → Flash-loan-vulnerable.

**Mitigations**:
- TWAP oracles (time-weighted average price) instead of spot prices
- Time delays between acquiring tokens and exercising power (lock periods)
- Commit-reveal schemes for governance and price-sensitive actions
- Snapshot-based voting (power measured at block N, vote at block N+K)

### 1.3 — MEV (Maximal Extractable Value) Analysis

**IRON LAW: Block producers control transaction ordering. Any mechanism where
order of execution matters will be exploited by searchers, builders, and validators.**

For every user-facing transaction, ask:
- "Can someone profit by front-running this?" (sandwich attacks)
- "Can someone profit by back-running this?" (arbitrage extraction)
- "Does the first transaction in a block have an advantage?" (priority gas auctions)

**MEV vectors to check**:
| Vector | Pattern | Mitigation |
|---|---|---|
| Sandwich | Buy before user, sell after | Slippage limits, batch auctions |
| Front-run | Copy user's profitable tx | Commit-reveal, encrypted mempools |
| Back-run | Arb after price move | Accept as cost or use MEV-share |
| JIT liquidity | LP only for one tx | Usually benign, can be beneficial |
| Time-bandit | Reorg chain to re-extract | Only at consensus layer |

### 1.4 — Governance Attack Analysis

For any governance mechanism:
- Can tokens be borrowed to vote and returned immediately? → Need lock/snapshot
- What's the cost of 51% voting power vs. value controlled by governance?
- Can governance drain the treasury in a single proposal? → Need timelocks + caps
- Is quorum set correctly? Too low → easy capture. Too high → governance paralysis.
- Can a hostile majority change the rules to extract minority's funds?

**Governance Security Minimums**:
- Timelock between proposal passage and execution (24-72h minimum)
- Spending caps per proposal or per epoch
- Token snapshot at proposal creation (not at vote time)
- Emergency pause mechanism with multisig
- Quorum that scales with proposal severity

### 1.5 — Token Launch Sniping Analysis

**IRON LAW: The moment liquidity is added for a new token, bots will buy it
in the same block (often the same transaction). This is not a risk — it is a
certainty. 100% of token launches on public mempools get sniped.**

Sniping bots monitor for `addLiquidity` / `createPool` transactions and
front-run or backrun them, buying massive amounts at the lowest possible price.
Result: bots own 20-80% of supply before any human can act. They dump on
real users. This is the #1 value extraction event in most token lifecycles.

**Why static bonding curves fail at launch**: A static curve treats every launch
identically. If perceived value > starting price (it always is for hyped tokens),
the entire early curve is "free money" for bots. Faster = more profit.

**Anti-snipe mechanism hierarchy** (best → worst):

1. **Continuous Clearing Auction (CCA)** — Uniswap Liquidity Launchpad
   - Batch auction: all bids in a period clear at same price
   - Eliminates timing advantage entirely — no "first buyer" edge
   - Price discovered by aggregate demand, then liquidity seeded at that price

2. **Dynamic Dutch Auction Bonding Curves** — Doppler Protocol
   - Curve adjusts during execution: heavy early buying → price increases
     faster, less supply sold at low prices
   - Built as Uniswap v4 hook, rebalances per epoch via `beforeSwap`
   - Decaying fees (e.g., 80% → 1% over first N seconds) make sniping expensive

3. **Liquidity Bootstrapping Pool (LBP)** — Balancer-style
   - Price starts HIGH and decreases over time (reverse auction)
   - Buying early = buying at premium → removes first-mover advantage
   - Implementable as Uniswap v4 hook

4. **Commit-Reveal Launch**
   - Users commit funds (hidden) over time window, then reveal + clear at uniform price
   - No timing advantage, but two-tx UX friction

5. **High Initial Fees + Decay**
   - Set swap fee to 80-99% at launch, decay to normal over hours/days
   - Doesn't prevent sniping but makes it unprofitable. Simple to implement.

6. **Whitelist / Allowlist**
   - Only approved addresses buy in early period. Centralized but effective.

**What NOT to do**:
- Add liquidity to a standard Uniswap v2/v3 pool with no protections → 100% sniped
- Use a static bonding curve where early = cheap → bot buffet
- Announce launch time publicly with no anti-snipe mechanism → coordinated snipe
- Use "max buy" per wallet without Sybil resistance → bots use N wallets

**Recommendation by stage**:
- Phase 0: Whitelist + fixed price, or no token yet
- Phase 1: LBP or high-fee-decay on Uniswap v4
- Phase 2: Doppler or CCA with vesting for early buyers
- Phase 3 (major TGE): Full CCA with professional market structure

---

## STEP 2: Incentive Design Checklist

### 2.1 — The Rational Actor Test

For **every participant type** (user, LP, staker, validator, bot, governance voter):

```
Expected_Value(honest_behavior) > Expected_Value(best_attack) - cost_of_attack
```

If this inequality doesn't hold, rational actors **will** exploit. Not "might."

Map every action a participant can take and compute:
- What do they gain from honest behavior?
- What's the most profitable deviation?
- What's the cost of that deviation?
- Can they combine deviations (Sybil + flash loan + MEV)?

### 2.2 — Token Flow Analysis

Draw the complete flow of tokens through your system. For every flow:

1. **Where do tokens come from?** (minting, fees, treasury, external)
2. **Where do tokens go?** (stakers, LPs, burn, treasury, users)
3. **What triggers the flow?** (time, action, governance vote)
4. **Can the trigger be gamed?** (can someone artificially trigger flow to extract value?)

**Red flags in token flows**:
- Circular flows that can be accelerated (farm → sell → rebuy → farm)
- Flows that reward speed over quality (first-mover extraction)
- Flows controlled by governance without caps (treasury drain risk)
- Inflationary rewards > protocol revenue (death spiral when music stops)

### 2.3 — Supply & Demand Equilibrium

For any token to sustain value:

```
Sustainable_Price = f(demand_for_utility) / circulating_supply

If emission_rate > demand_growth_rate → price declines → participants leave → death spiral
```

**Sustainability checklist**:
- Is there genuine demand to acquire and HOLD the token? (not just farm-and-dump)
- Does locking/staking create real scarcity or just deferred selling pressure?
- When vesting unlocks happen, is there sufficient organic demand to absorb?
- If all incentives stopped tomorrow, would anyone use the protocol?

---

## STEP 3: Common Mechanism Patterns (with known failure modes)

Read `references/mechanism-patterns.md` for detailed analysis of each pattern.

| Pattern | Strengths | Known Failure Modes |
|---|---|---|
| Bonding Curves | Automated pricing, permissionless | Front-running on buys, last-holder dumps |
| Vote-Escrow (ve) | Aligns long-term holders | Governance capture via Convex-style wrapping |
| Gauge Voting | Directs emissions democratically | Bribe markets, vote buying |
| Staking/Slashing | Economic security | Slashing cascades, correlation risk |
| Airdrops | Bootstraps community | Sybil farming, immediate dump |
| Prediction Markets | Information aggregation | Oracle manipulation, thin markets |
| Bonding/Unbonding | Controls capital flow | Bank-run dynamics if queue is long |
| Rebasing | Auto-compound rewards | Illusory gains, tax complexity |
| Revenue Share | Direct value accrual | Securities classification risk |
| Burn Mechanisms | Deflationary pressure | Only works with real demand |
| Conviction Voting | Flash-loan resistant, continuous | Whale patience, decay tuning |
| Augmented Bonding Curve | Built-in funding pool | Same front-run issues + gov capture |
| CCA (batch auction) | Zero timing advantage at launch | UX friction, settlement delay |
| Doppler (dynamic curve) | Adapts to demand, anti-snipe | More parameters to tune |
| LBP (weight shift) | Inverts first-mover advantage | Predictable, whale-end-buy risk |

---

## STEP 4: The Composability Audit

DeFi protocols don't exist in isolation. For your mechanism:

1. **External dependencies**: What oracles, bridges, or protocols does it rely on?
   - If Chainlink goes down for 1 hour, what happens?
   - If Uniswap liquidity for your token drops 90%, what breaks?
   - If a bridge is exploited and wrapped tokens are minted, what's your exposure?

2. **External composability**: How can other protocols interact with yours?
   - Can someone build a wrapper that circumvents your locking mechanism?
   - Can someone create a liquid staking derivative that defeats lock alignment?
   - Can someone use your token as collateral and get liquidated, causing cascades?

3. **Cross-chain risks**: If deploying on multiple chains:
   - Can arbitrage between chains be exploited?
   - Is governance fragmented across chains?
   - Are bridge delays exploitable?

---

## STEP 5: Economic Stress Tests

Before launch, simulate these scenarios:

### 5.1 — Bank Run Scenario
- 80% of stakers/LPs want to exit simultaneously
- What happens to price? To remaining participants? To protocol solvency?

### 5.2 — Whale Manipulation
- Single entity acquires 30% of supply
- What can they force through governance?
- Can they manipulate bonding curves, oracles, or rewards?

### 5.3 — Market Crash
- Token price drops 90% in 48 hours
- Do liquidation cascades break the system?
- Do incentives still work at low prices?
- Do validators/stakers still have incentive to participate?

### 5.4 — Zero-to-One Attack
- On Day 1 with $1K TVL, can someone exploit for more than they invest?
- Early protocol state is the most vulnerable. Design for it explicitly.

### 5.5 — Regulatory Shock
- Token is declared a security in one jurisdiction
- Can the protocol continue to function?
- Are there centralized choke points?

---

## STEP 6: Implementation Security Checklist

Beyond economic design, the code must be secure:

- [ ] Reentrancy guards on all external calls (CEI pattern)
- [ ] Access control on privileged functions
- [ ] Input validation on all parameters
- [ ] Integer overflow/underflow protection (Solidity ≥0.8 default)
- [ ] Oracle freshness checks (revert if stale)
- [ ] TWAP instead of spot price for any value calculation
- [ ] Timelocks on governance-controlled parameters
- [ ] Emergency pause functionality
- [ ] Upgrade path security (proxy patterns audited)
- [ ] Multi-sig on admin functions (3/5 minimum)
- [ ] Flash loan resistance (multi-block requirements where needed)
- [ ] Slippage protection for user-facing swaps
- [ ] Event emission for all state changes (for monitoring)

---

## STEP 7: Anti-Patterns to Reject

If you see any of these in a design, flag immediately:

1. **"Users will act honestly because it's good for the community"** → No. Design
   for selfish rational actors. Altruism is a bonus, not a mechanism.

2. **"We'll add Sybil resistance later"** → Sybil farmers will front-run you.
   Retrofitting is 10x harder than designing in.

3. **"The token price will only go up because of our burn mechanism"** → Burns
   without demand are deflationary theater. Price = demand / supply. No demand = no price.

4. **"Our governance is decentralized because anyone can vote"** → If 3 wallets
   hold 60% of tokens, it's a plutocracy with extra steps.

5. **"Flash loans aren't a concern for our protocol"** → They are. Always. Even
   if you can't see how yet.

6. **"We'll use on-chain randomness from block.timestamp"** → Miners/validators
   can manipulate this. Use Chainlink VRF or commit-reveal.

7. **"Early users should get more rewards"** → Creates race dynamics that favor
   insiders and bots over genuine users. Use time-weighted or retroactive mechanisms.

8. **"Our AMM uses spot price for collateral valuation"** → Flash loan bait.
   Always TWAP.

9. **"We need full decentralization before launch"** → Premature decentralization
   is a death sentence. You're adding attack surface (governance exploits, voter
   apathy, slow response to bugs) while having zero users to govern. Ship with a
   multisig. Decentralize when there's something worth decentralizing.

10. **"We need a complex bonding curve / novel mechanism for our $50K TVL protocol"**
    → You need users and product-market fit. A simple AMM pool or fixed-price sale
    works fine. Novel mechanisms are for novel scale.

---

## Quick Decision Trees

### "Should we launch a token?"
```
Does the protocol need a token to function?
├── YES (staking for security, gas for L2, governance with real decisions)
│   └── Do you have product-market fit and >$1M TVL?
│       ├── YES → Proceed with full mechanism design
│       └── NO → Use points/off-chain tracking, launch token later
├── MAYBE (could work with ETH/stables but token adds alignment)
│   └── Launch later when product-market fit is proven. Use a multisig now.
└── NO (token is for fundraising or hype)
    └── Don't. Use revenue share or equity. A pointless token hurts credibility.
```

### "How decentralized should this be right now?"
```
What's your current TVL / value at risk?
├── <$100K → Multisig. Ship fast. Don't overthink it.
├── $100K-$1M → Multisig + timelock + public parameter proposals
├── $1M-$10M → Onchain governance with security council guardrails
└── $10M+ → Full decentralized mechanism design (use this entire skill)
```

### "What Sybil resistance do we need?"
```
Does each identity get equal weight regardless of stake?
├── YES → You MUST have Sybil resistance (proof of personhood, quadratic mechanisms)
└── NO → Weight by economic stake
    └── Can stake be flash-loaned?
        ├── YES → Add time-lock requirements
        └── NO → Acceptable (pure plutocratic, but Sybil-resistant)
```

---

## References

For deep dives on specific patterns, read:
- `references/mechanism-patterns.md` — Detailed analysis of bonding curves, ve-tokenomics,
  gauge voting, staking/slashing, conviction voting, augmented bonding curves, and other
  common patterns with mathematical models
- `references/attack-taxonomy.md` — Comprehensive catalog of known attack vectors with
  real-world case studies and dollar amounts lost

External resources for further depth:
- **cadCAD** (cadcad.org) — Open-source Python simulation framework for token economies
- **Token Engineering Academy** (tokenengineeringcommunity.github.io) — Courses on
  ecosystem value flows, stock/flow modeling, and simulation
- **BlockScience** research — Zargham et al. on state-space modeling of blockchain
  economic systems (arXiv:1807.00955)
- **Ostrom, "Governing the Commons"** — Foundational work on commons governance principles
- **Halborn Top 100 DeFi Hacks Report** — Annual empirical data on exploit patterns

---

## Using This Skill

When a user asks you to design a mechanism:

1. **Assess the stage first** — What's the TVL? User count? Is this pre-launch?
   Apply the KISS principle: recommend the simplest solution that matches the risk.
2. **If complexity is warranted**, start with Step 0: stakeholder map & stock/flow diagram
3. **Run through Steps 1-6** (threat model → incentives → patterns → composability → stress tests → implementation)
4. **Present the threat model first**, then the design
5. **For each design choice, state the attack it prevents**
6. **Explicitly state what's centralized now and when to decentralize it**
7. **Flag any remaining attack surfaces** honestly
8. **Recommend simulation** (cadCAD for complex mechanisms, spreadsheet for simple ones)

Never present a mechanism design without its threat model. The threat model IS the design.
