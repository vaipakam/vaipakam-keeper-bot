# Vaipakam keeper bot

A small, MIT-licensed Node.js program that runs the Vaipakam steps
**anyone may run**. No one has to approve you, and you need no
account with Vaipakam. You need a wallet with some native coin for
network fees, and an RPC endpoint for each network you want to watch.

The bot runs three steps, each one a public contract function:

- it liquidates a loan whose health factor has fallen below 1;
- it matches a lender offer with a borrower offer into a loan;
- it extends a loan whose lender and borrower have both agreed in
  advance to an automatic extension.

Each step is checked by the contract itself. The bot simulates every
call first and sends only what the simulation accepts. It never holds
anyone's money: the contract fixes every amount, and the bot's wallet
pays only the network fee.

## Start in one command

You need Node.js 22 or newer and git.

```bash
git clone https://github.com/vaipakam/vaipakam-keeper-bot && cd vaipakam-keeper-bot && npm ci && cp .env.example .env
```

Edit `.env` (a short sample is below), then start the bot:

```bash
npm start
```

That is the whole setup. The bot prints one JSON line per event, and it
exits at start with a plain message if a setting is missing or malformed.

## Sample settings file

The smallest working `.env` watches one network. This one watches Base
(chain id 8453):

```bash
# The wallet that sends the steps. Use a fresh wallet that holds only
# fee money: it never needs to hold anything else.
KEEPER_PRIVATE_KEY=0x<your fresh wallet's private key>

# The networks to watch, by chain id.
CHAIN_IDS=8453

# For each chain id: the Vaipakam Diamond address and your RPC endpoint.
CHAIN_8453_DIAMOND=0x<the Diamond address for this network>
CHAIN_8453_RPC_URL=https://<your RPC endpoint>
# Optional: watch only these loan ids (blank watches every active loan).
CHAIN_8453_LOAN_IDS=

# How often to look, in seconds.
POLL_INTERVAL_SECONDS=60

# Optional quote keys for two swap aggregators. Without them the bot uses
# the on-chain quote routes only.
ZEROEX_API_KEY=
ONEINCH_API_KEY=

LOG_LEVEL=info
```

The Diamond address for each network is published in the Vaipakam
repository, in
[`packages/contracts/src/deployments.json`](https://github.com/vaipakam/vaipakam/blob/main/packages/contracts/src/deployments.json)
(the `diamond` field under the chain id). Addresses change when a
network is deployed fresh, so read them from there rather than from a
copy. `.env.example` lists every setting with notes.

Liquidation needs swap quotes, and the bot has quote routes only for
Ethereum (1), Base (8453), Arbitrum (42161), Optimism (10), Polygon zkEVM
(1101) and BNB Chain (56). On any other network, test networks included,
it still matches offers and extends loans. It skips every liquidation and
logs `liquidation.no-quotes`, so it never sends one there.

A public RPC endpoint works for a first look, but it will limit how
often you can read, and you will lose most races to bots on paid
endpoints.

## The steps and what each costs in network fees

The fee for a step is the gas it uses times the network's gas price at
the time. The gas figures below are Vaipakam's own measurements of each
step on its test suite (`contracts/gas-suite/budgets.json` in the
Vaipakam repository, measured on forge 1.8.6, 2026-12-02). A real loan
can use more or less, depending on its assets and swap route. On a
rollup network (Base, Arbitrum, Optimism) the fee also includes a charge
for posting the transaction to Ethereum, which these figures do not
include.

| Step | Contract function | Gas measured | What you receive |
| --- | --- | --- | --- |
| Liquidate a loan below health factor 1 | `triggerLiquidation(loanId, sellAmount, routes)` | about 1,603,000 | the liquidator's incentive, which the contract sets and caps |
| Match a lender offer with a borrower offer | `matchOffers(lenderOfferId, borrowerOfferId)` | about 4,296,000 | the matcher's share, which the contract sets |
| Extend a loan both sides agreed to extend | `extendLoanInPlace(loanId, newRateBps, newDurationDays)` | not measured yet | nothing: it is a service step, and you pay only the fee |

To turn gas into a fee, multiply by the gas price. For example, at a gas
price of 0.01 gwei a liquidation of about 1,603,000 gas costs about
0.000016 of the network's native coin; at 20 gwei it costs about 0.032.
Check the current gas price on the network before you fund the wallet.

**When you pay a fee and get nothing.** The bot simulates every call
first, and a call the simulation refuses is never sent, so it costs
nothing. A call that passes the simulation can still fail on chain if
another bot's call lands first in the same block. That failed call
costs its fee. This is the normal cost of a race, and it is why the
bot reads often and works best on a fast, paid endpoint.

**What a leaked key costs.** The wallet holds no authority over any
loan. A leaked key can spend the fee money in the wallet, and anything
else you keep there, so keep only fee money in it.

## What the bot does

Every tick (default 60s), per configured chain:

1. Read `getActiveLoansCount()` and page through
   `getActiveLoansPaginated(offset, limit)` to get every active
   loan id. (Operators can pin a whitelist of loan ids per chain
   instead — useful for monitoring a single high-value position
   or stress-testing.)
2. For each loan id, read the on-chain Health Factor via
   `calculateHealthFactor(loanId)`. Skip loans whose HF ≥ 1.0.
3. For each liquidatable loan, read the loan struct and the
   contract's sale-size range,
   `previewForcedSale(loanId, 1)` (kind 1 = HF liquidation). A
   liquidation sells only the collateral the debt needs: the
   contract accepts a sale size from the plan's `sell` to its
   `maxSell` and reverts outside it. The bot quotes the middle of
   that range, orchestrating quotes from all configured DEX venues
   in parallel:
   - **0x Swap API** (off-chain, requires API key)
   - **1inch Swap API** (off-chain, requires API key)
   - **Uniswap V3 QuoterV2** (on-chain, no API key)
   - **Balancer V2** (subgraph + reserve estimate, no API key)
4. Rank by expected output (best first), pack into the diamond's
   ranked-failover signature, and submit
   `triggerLiquidation(loanId, sellAmount, ranked)` from the keeper
   EOA.
5. The diamond iterates the ranked try-list, commits on the first
   adapter that meets the oracle-derived 6% slippage floor, and
   pays out the liquidator bonus.

Idempotent within a tick — won't re-attempt the same loan id
twice in one cron sweep. Across ticks, the diamond's status check
naturally rejects re-attempts on already-liquidated loans (you
just pay gas for a failed simulation, not a real revert).

## Trust assumptions

- **Keeper key** = a hot wallet. Worst case if leaked: the attacker
  drains your gas budget by submitting attempts that fail. They
  cannot move user funds — the diamond never holds anything for the
  keeper.
- **API keys** = paid 0x / 1inch keys. If exposed, the holder can
  burn through your rate limits. The bot only runs them in-process;
  no proxy / no public exposure.
- **RPC URLs** = paid endpoints. Public RPCs WILL rate-limit the bot
  and you'll miss every fast race.

## Setup

```bash
# 1. Copy the env template and fill in
cp .env.example .env
# Edit .env: KEEPER_PRIVATE_KEY, CHAIN_IDS, per-chain DIAMOND + RPC.
# Optional: ZEROEX_API_KEY, ONEINCH_API_KEY for off-chain quote routes.

# 2. Install dependencies
npm install

# 3. Run
npm start
# or for development with auto-restart on file change:
npm run dev
```

Logs are JSON-lines, ingestible by Datadog / Loki / Splunk:

```
{"ts":"2026-04-25T18:23:01.123Z","level":"info","msg":"keeper.start","keeper":"0xKeeperAddr","chains":[8453,1],"pollIntervalSeconds":60,"zeroEx":true,"oneInch":true}
{"ts":"2026-04-25T18:23:02.456Z","level":"info","msg":"liquidation.submitted","chain":8453,"loanId":42,"tx":"0xabc...","via":"oneinch","expected":"1543200000"}
```

## Syncing with upstream

The bot's diamond ABI lives in `src/abis/` as per-facet JSON files
generated from the upstream contracts via the monorepo's
`contracts/script/exportAbis.sh`. These files are the contract of
truth — when the diamond's signatures change, regenerating them is
the one synchronization step.

**Contributor flow when the upstream protocol changes any function
the bot calls.** The calls live in `src/index.ts` and `src/detectors/`;
each names its facet's ABI from `src/abis/diamond.ts`.

```bash
# In the upstream Vaipakam monorepo, from a clean checkout of the commit
# you are syncing to (the script stamps "(dirty)" otherwise):
cd /path/to/vaipakam/contracts
forge build --skip test
KEEPER_BOT_DIR=/path/to/vaipakam-keeper-bot \
  bash script/exportAbis.sh

# In this repo:
cd /path/to/vaipakam-keeper-bot
npm run gen:abis     # regenerate the typed ABIs from the new JSON
git diff src/abis/   # review what changed
npm run typecheck    # every contract call is checked against the new ABIs
git add src/abis && git commit -m 'Sync ABIs with vaipakam@<commit>'
git push
```

**Why `gen:abis` matters.** The bot does not call the Diamond with the
JSON directly. `scripts/gen-typed-abis.mjs` writes each ABI again as an
`as const` module under `src/abis/typed/`, together with the Diamond's
de-duplicated error set, and `src/abis/diamond.ts` pairs each facet's ABI
with that error set. Every call names the ABI of the facet that defines
its function, so viem types the function name, the arguments and the
result. A renamed function, a changed argument list or a changed return
shape is a typecheck error, not a call that fails at run time.

The error set is every error the Diamond can revert with:
`src/abis/DiamondErrors.json`, which the export takes from the monorepo's
combined Diamond ABI, plus any the facet files declare. A cross-facet call
passes the callee's revert straight through, so the facets the bot calls
are not enough on their own. When `previewForcedSale` moved to
ForcedSalePreviewFacet, they no longer declared `ForcedSaleQuoteOutOfRange`.
The generator refuses to run without that file. The export also deletes a
facet file, and its typed module, that the upstream list no longer names.

A JSON import cannot carry those types; this is the reason for the
generated modules. Before #13, `previewMatch` gained two arguments
upstream and the bot kept calling it with two, so every match preview
silently failed. The internal matcher's liquidation call had been aimed
at an ABI that no longer contained it since that function moved to
`RiskMatchLiquidationFacet`. Both compiled. Both are compile errors now.

The script writes `src/abis/_source.json` with the monorepo's
commit hash + timestamp at export time, so an auditor reviewing a
released bot version can correlate it with a specific upstream
contract state.

CI runs `abi-shape` on every PR. It checks that each `src/abis/*.json`
is a non-empty ABI array and that `_source.json` exists, which catches
a hand-edited JSON or a `forge inspect` run without `--json`. The
Typecheck job first runs `npm run check:abis`, which fails if
`src/abis/typed/` is missing a module, holds one with no matching JSON,
or differs from what `gen:abis` would write. That way the typecheck
always runs against the ABIs that were actually exported.

## MEV considerations

Liquidation is permissionless and competitive. To land more
liquidations:

- **Use an MEV-protected RPC** on chains where searchers run
  routinely. On Ethereum L1: Flashbots Protect or MEV Blocker.
  On BSC: bloXroute. On L2s with sequencer-ordered inclusion
  (Base, Arbitrum, Optimism, zkEVM): the public RPC is fine.
- **Set POLL_INTERVAL_SECONDS as low as your RPC budget allows.**
  A 30s tick on Base / 10s on Optimism keeps you in the running
  for any HF transition. Faster polling needs a paid RPC tier
  (Alchemy growth, Infura paid).
- **Don't dedicate a private key per chain.** Same keeper EOA
  across chains works fine and centralizes nonce management.
  Just fund it with gas on every chain you operate against.

## Per-chain coverage

| Chain | UniV3 | Balancer V2 | 0x | 1inch |
|---|---|---|---|---|
| Ethereum | ✓ | ✓ | ✓ | ✓ |
| Base | ✓ | ✓ | ✓ | ✓ |
| Arbitrum | ✓ | ✓ | ✓ | ✓ |
| Optimism | ✓ | ✓ | ✓ | ✓ |
| Polygon zkEVM | ✗ | ✓ | ✓ | ✓ |
| BNB Chain | ✗ | ✗ | ✓ | ✓ |

Empty cells aren't bugs — they reflect upstream deployment
coverage. The bot detects gaps automatically and skips the
missing venue.

## What the bot does NOT do

- **Quote validation against on-chain state.** The bot trusts the
  off-chain quote APIs and the subgraph. The diamond's per-adapter
  `minOutputAmount` floor is what actually enforces slippage. A
  stale quote = a failed simulation, not a bad fill.
- **Mempool monitoring.** The bot polls; it doesn't subscribe to
  pending txs. Searchers running mempool-aware bots will beat this
  one to high-value liquidations on Ethereum L1. On L2s with
  centralized sequencers, there's no public mempool to monitor —
  polling is competitive.
- **Profit projection.** `MIN_PROFIT_USD_8DEC` filters out
  small-value liquidations, but the bot doesn't track gas spent vs
  bonus earned. Operators should budget for some failed-simulation
  gas cost as a cost of doing business.
- **NFT-collateral defaults.** ERC-721 / ERC-1155 collateral takes
  the time-based default path (no DEX swap), which the bot doesn't
  participate in. Anyone can call `triggerDefault(loanId, 0, [])`
  (an in-kind default sells nothing, so its size and try-list are
  empty) after
  the grace period; that's a separate (gas-cheaper) script.

## License

MIT (see `LICENSE` and `NOTICE`). Copyright (c) 2026 Rajasekar S P
(proprietor of Vaipakam). Use, fork, and modify freely. No warranty;
running this bot in production is at your own risk.

## Contact

Issues / PRs welcome at the upstream Vaipakam monorepo.
