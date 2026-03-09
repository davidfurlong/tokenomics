# Mechanism Patterns: Detailed Analysis

## Table of Contents
1. Bonding Curves
2. Vote-Escrow (ve) Tokenomics
3. Gauge Voting & Emissions Directing
4. Staking & Slashing
5. Airdrops & Token Distribution
6. Prediction Markets
7. Automated Market Makers (AMMs)
8. Revenue Sharing & Fee Distribution
9. Rebasing Tokens
10. Attention & Social Token Markets
11. Onchain Agents & Micropayment Mechanisms
12. Dual-Token Models
13. Conviction Voting
14. Augmented Bonding Curves (ABC)
15. Token Launch & Price Discovery Mechanisms

---

## 1. Bonding Curves

### How It Works
A smart contract that mints tokens on buy and burns on sell, with price determined
by a mathematical function of supply.

**Common curve types**:
- Linear: `price = m * supply + b`
- Polynomial: `price = a * supply^n` (n typically 1-3)
- Sigmoid: S-curve that plateaus — good for bounded growth
- Exponential: `price = a * e^(k * supply)` — aggressive, early buyers rewarded heavily

### Known Failure Modes

**Front-running**: Because buys increase price, bots watch the mempool for large buys
and front-run them, extracting value from every user.
- *Mitigation*: Batch auctions, commit-reveal buys, MEV-protected RPC endpoints

**Last Holder Problem**: In a declining market, the last sellers get the worst price.
The curve guarantees this mathematically — someone holds the bag.
- *Mitigation*: Reserve ratio (Bancor model) — keep a percentage of ETH in reserve
  so there's always liquidity. Floor price mechanisms.

**Sandwich Attacks**: Buy before user → price rises → user buys at inflated price →
attacker sells immediately after.
- *Mitigation*: Max slippage parameters, batched settlement per block

**Artificial Scarcity**: Early insiders buy cheap, create hype, dump on latecomers.
This is structurally identical to a pump-and-dump.
- *Mitigation*: Fair launch (no pre-mine), vesting for early participants,
  price decay functions that penalize rapid selling

### Design Parameters to Set
- Reserve ratio (what % of ETH backs the curve)
- Curve steepness (how fast price rises with supply)
- Fee structure (buy fee, sell fee, spread)
- Whether selling burns tokens or just returns to curve
- Maximum supply cap (if any)

### When to Use
- Continuous token issuance without centralized listing
- Curation markets (tokens represent attention/endorsement)
- When you want price discovery without an orderbook

### When NOT to Use
- When stable pricing matters
- When front-running resistance is critical and you can't batch
- As a primary fundraising mechanism (looks like unregistered security)

---

## 2. Vote-Escrow (ve) Tokenomics

### How It Works
Users lock tokens for a duration (1 week to 4 years). Longer lock = more voting
power and reward share. Pioneered by Curve Finance (veCRV).

**Core formula**:
```
voting_power = tokens_locked * (time_remaining / max_lock_time)
```

Power decays linearly toward zero as the lock expires.

### Known Failure Modes

**Liquid Staking Wrappers**: Convex Finance wraps veCRV into cvxCRV, giving users
liquidity while maintaining voting power. This circumvents the lock-alignment mechanism.
At peak, Convex controlled >40% of all veCRV.
- *Implication*: Your ve-lock alignment can be arbitraged away by wrapper protocols
- *Mitigation*: Accept it as inevitable. Design for a world where wrappers exist.
  Consider "veNFT" models (Solidly/Velodrome) where lock positions are transferable
  by design, making wrapper protocols unnecessary.

**Governance Plutocracy**: Whales with long locks dominate governance permanently.
- *Mitigation*: Quadratic voting, delegate systems, conviction voting

**Capital Inefficiency**: Locked capital can't be used elsewhere. This is the point,
but it creates opportunity cost that discourages participation.
- *Mitigation*: Allow locked positions to be used as collateral in lending (careful —
  creates liquidation cascade risk)

**Unlock Cliff Dynamics**: Mass unlocks at popular lock durations cause sell pressure
spikes. If many users locked for exactly 1 year at the same time → simultaneous unlock.
- *Mitigation*: Continuous lock extension incentives, no "popular" default durations

### Design Parameters
- Maximum lock duration
- Decay function (linear, step, or other)
- Whether lock positions are transferable (NFT) or soulbound
- Boost multiplier for rewards
- What governance powers ve-holders have

---

## 3. Gauge Voting & Emissions Directing

### How It Works
Token holders vote on how new emissions (inflationary rewards) are distributed
across pools/vaults. Most common with ve-tokenomics.

### Known Failure Modes

**Bribe Markets**: External protocols (e.g., Votium, Hidden Hand) pay ve-holders
to direct emissions to specific pools. This is rational for ve-holders but means
emissions are directed by whoever pays the most bribes, not by protocol health.
- *Implication*: Emissions become a market for attention. This can be good
  (efficient allocation) or bad (emissions directed to wash-trading pools).
- *Mitigation*: Accept bribes as inevitable. Design so that bribe-optimized
  behavior aligns with protocol health. Require minimum TVL or real volume for
  gauge eligibility.

**Dead Gauges**: Emissions directed to abandoned or malicious pools waste inflation.
- *Mitigation*: Minimum activity thresholds, gauge kill switches via governance

**Governance Capture via Emission Control**: Whoever controls emissions controls
which assets have liquidity, making gauge voting a kingmaker mechanism.
- *Mitigation*: Cap max emissions per gauge, diversification requirements

---

## 4. Staking & Slashing

### How It Works
Participants lock tokens as collateral ("stake"). If they behave honestly, they earn
rewards. If they misbehave, a portion is destroyed ("slashed").

### Security Model

**For staking to be secure**:
```
stake_at_risk > maximum_extractable_value_from_misbehavior
```

If a validator can extract $10M by signing two conflicting blocks but only has
$1M staked, the system is insecure.

### Known Failure Modes

**Correlated Slashing**: If many validators use the same infrastructure (AWS, same
client software) and fail simultaneously, mass slashing creates cascading liquidations.
Ethereum's slashing formula amplifies penalties when many validators fail at once:
`penalty ∝ (validators_slashed / total_validators)^2`
- *Mitigation*: Encourage client diversity, geographic distribution

**Slashing Griefing**: In some designs, an attacker can trigger slashing of honest
participants by engineering ambiguous situations.
- *Mitigation*: Clear attribution, grace periods, dispute resolution

**Minimum Viable Stake**: If minimum stake is too high → centralizing.
If too low → Sybil risk (many small validators colluding).
- *Mitigation*: Delegation systems, liquid staking (with the caveats above)

**Unbonding Period Attacks**: If unbonding takes 21 days but governance can change
parameters in 7 days, an attacker can change rules while honest stakers can't exit.
- *Mitigation*: Governance timelock ≥ unbonding period

---

## 5. Airdrops & Token Distribution

### How It Works
Free token distribution to bootstrap community, reward early users, or decentralize
governance.

### Known Failure Modes

**Sybil Farming**: This is the #1 failure mode. Professional airdrop farmers run
thousands of wallets through qualifying criteria. LayerZero identified and removed
~800K sybil addresses before their airdrop.

**Criteria Gaming**: Whatever criteria you set, people will optimize for them.
If criteria = "bridge $100 to L2" → bots bridge $100 from 10,000 wallets.
If criteria = "use protocol 5 times" → bots make 5 minimum transactions each.

**Immediate Dump**: Recipients who didn't earn the token through usage have no
loyalty. ~50-70% of airdrop tokens are sold within the first week historically.

### Better Alternatives
- **Retroactive rewards** to genuine users with hard-to-fake activity patterns
- **Lock-drop**: Users lock ETH/stables, receive tokens proportional to lock
  duration (economic Sybil resistance)
- **Streaming airdrops**: Tokens vest over 6-12 months, claimable gradually
- **Usage mining**: Earn tokens through genuine protocol usage over time
- **Quadratic distribution**: reward ∝ √(activity) — diminishing returns
  for heavy farming

---

## 6. Prediction Markets

### How It Works
Users buy shares in outcomes. Price of a share reflects market's estimated
probability. Resolves via oracle or consensus.

### Known Failure Modes

**Oracle Manipulation**: If resolution depends on a single oracle, that oracle
can be bribed or manipulated.
- *Mitigation*: Decentralized oracle networks, dispute resolution, escalation games

**Thin Market Manipulation**: With low liquidity, a well-funded actor can move
prices to mislead or profit from correlated positions elsewhere.
- *Mitigation*: Subsidized liquidity, AMM-based markets, minimum liquidity thresholds

**Wash Trading for Incentives**: If the platform rewards trading volume, actors
will trade with themselves.
- *Mitigation*: Never reward raw volume. Reward correct predictions or LP provision.

**Last-Minute Manipulation**: Most information trading happens near resolution.
Actors with insider knowledge or oracle influence can wait until the last moment.
- *Mitigation*: Closing time randomization, LMSR with time-weighted positions

---

## 7. Automated Market Makers (AMMs)

### Core Formula (Constant Product)
```
x * y = k
where x, y are reserve quantities; k is the invariant
```

### Known Failure Modes

**Impermanent Loss**: LPs lose value relative to holding when prices move.
This is permanent for volatile pairs.
```
IL = 2 * √(price_ratio) / (1 + price_ratio) - 1
At 2x price move: IL ≈ 5.7%
At 5x price move: IL ≈ 25.5%
```

**Sandwich Attacks**: The dominant MEV vector for AMMs. Billions extracted annually.

**JIT (Just-In-Time) Liquidity**: Sophisticated LPs add liquidity for a single
block to capture fees, then remove. Extracts value from passive LPs.

**Toxic Order Flow**: Informed traders (arbitrageurs) trade against LPs
systematically. LPs are always on the wrong side of informed trades.

### Better AMM Designs
- Concentrated liquidity (Uniswap v3/v4) — but increases IL for passive LPs
- Batch auctions (CowSwap, CoW AMM) — eliminates sandwich attacks
- Oracle-based pricing (GMX) — eliminates IL but introduces oracle risk
- Dynamic fees — higher fees during volatile periods

---

## 8. Revenue Sharing & Fee Distribution

### Design Considerations
- **Securities risk**: Direct pro-rata fee distribution to token holders looks
  like a dividend → potential securities classification
- *Mitigation*: Require active participation (staking, voting, LP) for fee access.
  "Passive income from holding" is the reddest of red flags.

- **Fee accumulation**: Buy-and-burn vs. distribute vs. treasury
  - Buy-and-burn: Deflationary but doesn't directly reward holders
  - Distribute: Direct value but securities concern
  - Treasury: Flexible but governance-controlled (capture risk)

---

## 9. Rebasing Tokens

### How It Works
Token supply automatically adjusts (rebases) to target a price or distribute rewards.
All balances change proportionally.

### Known Failure Modes
- **Illusory gains**: Balance increases but so does everyone else's. No real value creation.
- **Tax nightmare**: Each rebase is potentially a taxable event in many jurisdictions.
- **Integration complexity**: DeFi protocols that don't account for rebasing will
  miscalculate balances. Many protocols wrap rebasing tokens (stETH → wstETH).
- **Negative rebases**: If price drops, balances decrease. Psychologically devastating
  for holders even when economically neutral.

---

## 10. Attention & Social Token Markets

### How It Works
Tokens represent attention to, endorsement of, or prediction about content, people,
or events. Price reflects collective belief about future attention/virality.

### Unique Failure Modes

**Speed Advantage**: If buying early on viral content is profitable, bots with
faster detection will dominate. Humans can't compete.
- *Mitigation*: Time-weighted returns, delayed reward distribution, TWAP-based
  profit calculation, price decay that resets advantage windows

**Pump-and-Dump Coordination**: Groups coordinate to pump a social token, dump on
latecomers. Indistinguishable from "genuine viral growth" on-chain.
- *Mitigation*: Symmetric bleed (sellers lose proportional to buy-sell time gap),
  holding period requirements, slashing for rapid exit

**Engagement Farming**: If rewards are based on engagement metrics, participants
will generate low-quality content optimized for metrics.
- *Mitigation*: Human curation layers, quadratic mechanisms, reputation gating

---

## 11. Onchain Agents & Micropayment Mechanisms

### How It Works
Users submit prompts/requests to smart contracts with micropayments. AI oracles
or other agents process and return results. Surplus/profits distributed to
token holders or stakers.

### Unique Failure Modes

**Prompt Injection via Payment**: Malicious inputs could manipulate the AI oracle
to return exploitable outputs.
- *Mitigation*: Input validation, sandboxed execution, output verification

**Race-to-Bottom Pricing**: If multiple agents compete, prices converge to
marginal cost (compute), leaving zero surplus for token holders.
- *Mitigation*: Differentiated quality, reputation systems, exclusive data/models

**Oracle Collusion**: If the AI oracle and a user collude, they can extract
value from the payment pool.
- *Mitigation*: Multiple independent oracles, dispute resolution, slashing

---

## 12. Dual-Token Models

### How It Works
Two tokens serve different functions — typically one for governance/value-capture
and one for utility/payments (e.g., AXS/SLP, LUNA/UST).

### Known Failure Modes

**Death Spiral (Terra/LUNA)**: If the utility token loses its peg, arbitrage
between the two tokens accelerates collapse instead of stabilizing.
```
price_drop → mint governance token → dilute → price drops more → repeat
```
$40B evaporated in the Terra collapse.

- *Mitigation*: Never use one token as the sole backing for the other.
  External collateral, circuit breakers, and maximum mint rates are essential.

**Value Leakage**: If the utility token can be earned and sold without holding
the governance token, value leaks from the system.
- *Mitigation*: Ensure utility token has genuine sink (burn on use, fee payment)
  that matches or exceeds emission rate.

---

## 13. Conviction Voting

### How It Works
Developed by Commons Stack / 1Hive (BlockScience research). Instead of
time-boxed votes, participants continuously signal preferences. Conviction
(voting weight) accumulates over time on a proposal:

```
conviction(t) = conviction(t-1) * decay + tokens_staked
```

A proposal passes when accumulated conviction exceeds a threshold determined
by the amount requested relative to available funds:

```
threshold = f(requested_amount / total_funds)
```

Requesting more money requires proportionally more conviction (time × tokens).

### Strengths
- **No last-minute vote flipping**: Conviction builds gradually, can't be flash-loaned
- **Continuous governance**: No proposal periods, no voter fatigue from discrete votes
- **Capital-efficient**: Tokens aren't locked — they're "staked" on preferences
  and can be moved, but moving resets conviction
- **Naturally Sybil-resistant**: Splitting across wallets doesn't increase total conviction

### Known Failure Modes

**Whale Dominance via Patience**: A whale can park conviction on a proposal and
wait. Smaller holders can't sustain long-term signaling.
- *Mitigation*: Quadratic conviction (conviction ∝ √tokens), max conviction cap

**Griefing**: Staking conviction on many proposals to block them all.
- *Mitigation*: Limited conviction budget per participant

**Decay Parameter Sensitivity**: Too fast → nothing passes. Too slow → stale
proposals clog the system.
- *Mitigation*: Tunable decay via meta-governance, simulation-tested parameters

### When to Use
- Treasury allocation / grant funding (Commons Stack's primary use case)
- Any governance where flash-loan resistance is critical
- Continuous prioritization over discrete voting

---

## 14. Augmented Bonding Curves (ABC)

### How It Works
Extension of bonding curves (from Commons Stack) that splits buy/sell into
separate mechanisms with a funding pool:

```
Buy:  payment → split → (reserve_pool, funding_pool)
Sell: burn token → receive from reserve_pool only
```

The funding pool is governed by the community (e.g., via conviction voting) and
funds public goods or protocol development. The reserve pool backs the token floor.

### Strengths
- Creates a sustainable funding mechanism from token trading activity
- Reserve ratio guarantees a price floor — you can always sell back
- Funding pool accrues value without requiring inflationary emissions

### Known Failure Modes
- Same front-running / sandwich issues as regular bonding curves
- Funding pool governance can be captured (see conviction voting mitigations)
- If reserve ratio is too low, sell-side liquidity is thin → bank run risk

---

## 15. Token Launch & Price Discovery Mechanisms

### The Problem

Every token launch is a race between bots and humans. When liquidity appears for
a new token on any AMM, sophisticated actors will:
1. Detect the `addLiquidity` / pool creation tx in the mempool
2. Bundle a buy tx in the same block (often same bundle via Flashbots)
3. Acquire 20-80% of available supply at the lowest prices
4. Dump on retail users over the following hours/days

This is not speculative — it's observable on-chain for virtually every token
launch on public mempools. On platforms like pump.fun, every single launch gets
sniped by the same set of bots.

### Mechanism: Continuous Clearing Auction (CCA)

Used by: Uniswap Liquidity Launchpad

**How it works**:
- Auction runs for a defined period (hours to days)
- Users place bids at various prices
- All bids clear at a single uniform price at auction end
- Raised funds + remaining tokens seed a Uniswap v4 pool at the discovered price

**Strengths**:
- Zero timing advantage — buying in second 1 vs second 3600 gets same price
- True price discovery via aggregate demand
- Strongest possible MEV protection for launches
- Seamless transition to AMM liquidity post-auction

**Weaknesses**:
- Users must wait for auction to settle (no instant gratification)
- Overbidding risk if demand is uncertain
- Requires users to understand auction mechanics (UX barrier)

### Mechanism: Doppler (Dynamic Dutch Auction via Uniswap v4 Hook)

Used by: Doppler Protocol (93% of Uniswap v4 pools on Base)

**How it works**:
- Token supply sold through a bonding curve, but the curve is NOT static
- Per-epoch rebalancing in `beforeSwap` hook: if sales are behind schedule,
  curve Dutch-auctions downward; if demand is high, curve steepens
- Key insight: curve sells LESS supply at lower prices, MORE at higher prices
  (inverts the typical bonding curve shape that rewards snipers)
- Optional decaying fees: start at 80%, decay to 1% over first N seconds

```
Epoch rebalance logic:
  if tokens_sold < expected_for_this_epoch:
    dutch_auction_curve_down(max_step = (end_tick - start_tick) / total_epochs)
  else:
    adjust_curve_to_market_demand()
```

**Strengths**:
- Adapts to demand in real-time (not static like pump.fun curves)
- Less supply available at snipe-friendly prices → bots can't buy as much early
- Decaying fees make same-block sniping directly unprofitable
- Composable: tokens tradeable on any Uniswap-integrated frontend from block 1
- Handles vesting, governance, fee routing end-to-end

**Weaknesses**:
- More complex than static curves (more parameters to tune)
- Still has some first-mover advantage (reduced, not eliminated)
- Epoch-based: if epochs are long, can still be gamed within an epoch

### Mechanism: Liquidity Bootstrapping Pool (LBP)

Used by: Balancer, various Uniswap v4 hooks

**How it works**:
- Pool starts with high token weight (e.g., 95/5 TOKEN/ETH)
- Over time, weights shift (e.g., to 50/50 or 5/95)
- Effect: price starts high and naturally decreases unless buying pressure sustains it
- Buying early = buying at a premium = no first-mover advantage

**Strengths**:
- Inverts the sniping incentive: waiting is rational, rushing is punished
- Well-tested mechanism (Balancer v1 era, widely used for IDOs 2020-2022)
- Simple to understand: "price goes down unless people buy"

**Weaknesses**:
- Predictable price trajectory can be gamed by sophisticated actors
  who model optimal entry points
- No natural transition to permanent liquidity (need migration step)
- Can feel counterintuitive to users ("why is price falling?")
- Whale can wait until end, buy most supply at lowest price

### Mechanism: Fee Decay (Simplest Anti-Snipe)

**How it works**:
- Launch with extremely high swap fees (50-99%)
- Fees decrease linearly or exponentially over a time window (minutes to hours)
- After decay period, normal fee structure takes over

**Strengths**:
- Trivial to implement (Uniswap v4 dynamic fee hook, or custom contract)
- No complex auction logic
- Composable with any AMM

**Weaknesses**:
- Doesn't prevent sniping, just makes it expensive
- Doesn't help price discovery
- Sophisticated bots will calculate break-even fee and wait until just profitable

### Comparison Matrix

| Mechanism | Timing Advantage | Price Discovery | UX Complexity | MEV Resistance |
|---|---|---|---|---|
| CCA (Uniswap) | None | Excellent | Medium | Strongest |
| Doppler | Reduced | Good | Low | Strong |
| LBP | Inverted | Good | Medium | Good |
| Fee Decay | Reduced | None | Low | Moderate |
| Whitelist | None (for listed) | None | Low | N/A |
| Static Curve | Maximum | Poor | Low | None |

### Design Decision

```
Are you launching a token?
├── Is timing fairness critical (real project, community trust matters)?
│   ├── YES, high stakes → CCA (Uniswap Liquidity Launchpad)
│   ├── YES, moderate stakes → Doppler or LBP
│   └── Sort of → Fee decay + vesting
├── Is this a small/experimental launch?
│   └── Whitelist or fixed-price allocation, skip the complexity
└── Do you not care about snipe protection?
    └── You should. But if truly indifferent → standard AMM pool
```
