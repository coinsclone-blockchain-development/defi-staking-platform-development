# DeFi Staking Platform Development: Reference Guide

DeFi staking platform development means building the contracts that take deposits, track the rewards each depositor earns over time, and pay back principal plus rewards on exit, plus the dashboard on top. The code that fails most often is the reward accounting, and the question that decides survival is where the yield comes from.

Maintained by Coinsclone. For a scoped build with a yield model review and audit plan, see [DeFi staking platform development from Coinsclone](https://www.coinsclone.com/defi-staking-platform-development/?utm_source=github&utm_medium=parasite&utm_campaign=coinsclone-dec26&utm_content=day08-i).

> Documentation only. This repo holds no commercial code and no deployable contracts. Snippets are simplified for learning.

## Table of contents

1. [Where the yield comes from](#where-the-yield-comes-from)
2. [Architecture](#architecture)
3. [Reward-per-token accounting](#reward-per-token-accounting)
4. [Worked example](#worked-example)
5. [Withdrawal queues](#withdrawal-queues)
6. [Liquid staking and vault shares](#liquid-staking-and-vault-shares)
7. [Invariants to test](#invariants-to-test)
8. [Revenue models](#revenue-models)
9. [Timelines](#timelines)
10. [Licence](#licence)

## Where the yield comes from

Every advertised APY has a source. Name it before you write code.

| Source | Example | Sustainable? | What to watch |
|---|---|---|---|
| Validator rewards | Native chain staking | Yes, while the chain pays them | Slashing, unbonding periods |
| Protocol fees | Share of swap or trading fees | Yes, scales with real usage | Falls when volume falls |
| Lending interest | Supplying assets to borrowers | Yes, within market rates | Bad debt, liquidity crunches |
| Token emissions | Newly minted reward tokens | Only short term | Dilution; rate drops as deposits grow |

Emissions are not yield. They are dilution paid on a schedule. If deposits grow ten times, a fixed emission budget pays a tenth of the rate per token. Model that curve before launch.

## Architecture

```mermaid
flowchart LR
    U[User wallet] -->|deposit| S[Staking contract]
    S --> A[Accounting: rewardPerToken and rewardDebt]
    Y1[Validator rewards] --> R[Reward source]
    Y2[Protocol fees] --> R
    Y3[Emissions, capped] --> R
    R -->|notify reward amount| A
    U -->|withdraw| Q{Liquid buffer enough?}
    Q -->|yes| P[Pay principal and rewards]
    Q -->|no| W[Withdrawal queue]
    W --> P
    A --> D[Dashboard: positions, real yield, queue depth]
```

## Reward-per-token accounting

Looping over every staker each time rewards arrive does not scale. The standard pattern keeps one global number, rewards per staked token, and a checkpoint per user. It was popularised by open-source contracts such as SushiSwap's [MasterChef](https://github.com/sushiswap/sushiswap/blob/archieve/canary/contracts/MasterChef.sol).

```solidity
// Simplified accumulator pattern, for learning only
uint256 public rewardPerTokenStored;   // scaled by 1e18
uint256 public lastUpdate;
uint256 public rewardRate;             // reward tokens per second
uint256 public totalStaked;
mapping(address => uint256) public balance;
mapping(address => uint256) public userRewardPerTokenPaid;
mapping(address => uint256) public rewards;

function rewardPerToken() public view returns (uint256) {
    if (totalStaked == 0) return rewardPerTokenStored;
    return rewardPerTokenStored +
        (block.timestamp - lastUpdate) * rewardRate * 1e18 / totalStaked;
}

function earned(address a) public view returns (uint256) {
    return balance[a] * (rewardPerToken() - userRewardPerTokenPaid[a]) / 1e18
        + rewards[a];
}

modifier updateReward(address a) {
    rewardPerTokenStored = rewardPerToken();
    lastUpdate = block.timestamp;
    rewards[a] = earned(a);
    userRewardPerTokenPaid[a] = rewardPerTokenStored;
    _;
}
```

Every stake, withdraw and claim runs `updateReward` first. Get the order wrong and users are paid twice or not at all.

## Worked example

Illustration with round numbers. The pool pays 100 reward tokens a day.

```text
Day 0   Alice stakes 1,000           totalStaked = 1,000
Day 10  rewardPerToken = 100 x 10 / 1,000         = 1.0
        Bob stakes 1,000             totalStaked = 2,000
        Bob's checkpoint = 1.0
Day 20  rewardPerToken = 1.0 + 100 x 10 / 2,000   = 1.5

Alice earned = 1,000 x (1.5 - 0.0) = 1,500
Bob earned   = 1,000 x (1.5 - 1.0) =   500
Total paid   = 2,000 = 100 a day x 20 days
```

The totals match the rewards that went in. That match is your first invariant.

## Withdrawal queues

If principal is staked with validators or lent out, it is not all liquid. You need a buffer and a queue, sized for a bad day, not an average one.

Illustration:

```text
Total deposits            10,000,000
Liquid buffer (5%)           500,000
Bad-day exits (15%)        1,500,000
Shortfall to queue         1,000,000
```

Show queue position and expected wait in the dashboard before users deposit, not after they try to leave.

## Liquid staking and vault shares

Liquid staking gives depositors a receipt token they can trade or use as collateral while their principal earns.

| Design | How value accrues | Integration impact |
|---|---|---|
| Exchange-rate token | Each share is worth more underlying over time | Works with most DeFi; balances stay fixed |
| Rebasing token | Balances grow in every wallet | Breaks contracts that cache balances |
| ERC-4626 vault shares | Standard deposit, mint, withdraw and redeem interface | Easiest for other protocols to integrate |

[ERC-4626](https://eips.ethereum.org/EIPS/eip-4626) (Final) defines tokenized vaults that issue ERC-20 shares backed by one underlying token. If your receipt token should plug into lending markets, start here.

## Invariants to test

- [ ] Rewards accounted never exceed rewards received
- [ ] Sum of user balances equals `totalStaked`
- [ ] A user can always withdraw principal in withdrawal-only mode
- [ ] Rounding never favours the user over the pool
- [ ] Reward rate changes only through a timelocked admin path
- [ ] First depositor cannot inflate share price to steal from the next one
- [ ] Fee-on-transfer and rebasing tokens are rejected or handled explicitly
- [ ] Fuzz tests run random deposit, withdraw and claim sequences against all of the above

## Revenue models

| Model | How it works |
|---|---|
| Performance fee | A percentage of rewards earned for depositors |
| Management fee | An annual rate on assets staked |
| Early exit fee | A charge for leaving a locked position early |
| Liquid staking spread | A cut of the yield on the receipt token |
| Integration fees | Charged to protocols that use your receipt token |
| Treasury staking | Protocol-owned assets earn alongside users |

Fees are public on-chain, so users compare them. Make each one a governable setting.

## Timelines

Coinsclone publishes these delivery ranges:

| Scope | Coinsclone timeline | Includes |
|---|---|---|
| Standard staking platform | 6 to 9 weeks | Single-asset pools, accounting, audit, dashboard |
| Platform with vaults | 10 to 14 weeks | Auto-compounding, multi-reward pools, vote-escrow |
| Liquid staking platform | 4 to 7 months | Receipt token, redemption queue, peg mechanics |
| Multi-chain staking suite | 7 to 11 months | Several chains, cross-chain accounting, governance |

Audit of the accounting paths and the yield model review take the most care. Coinsclone does not publish a price; scope sets the quote.

## Maintained by Coinsclone

Coinsclone has built crypto products since 2018 and delivered 350+ platforms for 200+ clients across 20 industries. To have your yield model stress-tested and get a build plan, read about [DeFi staking platform development at Coinsclone](https://www.coinsclone.com/defi-staking-platform-development/?utm_source=github&utm_medium=parasite&utm_campaign=coinsclone-dec26&utm_content=day08-i).

Coinsclone is not affiliated with SushiSwap. MasterChef is cited only as a public reference for the accounting pattern.

## Licence

This README is published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Code snippets are simplified examples for learning, not production code.
