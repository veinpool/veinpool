# Changelog — veinpool.fr

## 15 December 2026 — LitecoinZ, BitcoinZ, FewBit, DigiByte, Gemlink

- **Gemlink (GLINK)**, Equihash 144,5 (personalization `sngemPoW`) for GPUs: PPLNS `4230` / `4231` (big rigs), SOLO `4232` / `4233`, TLS on port + 10000. 1 % fee, payouts from 5 GLINK; masternode and project payments are built by the node.

- **DigiByte (DGB)**, two algos on one full node: Scrypt PPLNS `4290` / `4291` (ASIC), SOLO `4292` / `4293` (ASIC); SHA-256 PPLNS `4300` / `4301` (ASIC), SOLO `4302` / `4303` (ASIC). TLS on port + 10000, 1 % fee, payouts from 50 DGB.

- **Bellscoin (BELLS)** — closed the same day (no miners; disk space reused for more coins).
  Was:, Scrypt for ASICs: PPLNS `4280` / `4281` (ASIC), SOLO `4282` / `4283` (ASIC), TLS on port + 10000. 1 % fee, 2 BELLS per block every minute, BELLS mined alone (no merged mining), 240 confirmations, minimum payout 10 BELLS.
- **FewBit (FBIT)**, GhostRider (Raptoreum fork) for CPUs: PPLNS `4250` / `4251` (servers), SOLO `4252` / `4253`, TLS on port + 10000. 1 % fee, 0.625 FBIT to the miner per block (90 % smartnodes, 5 % founder, paid by the coinbase), no premine, minimum payout 10 FBIT. Miners: SRBMiner-MULTI, XMRig, cpuminer-opt.
- **BitcoinZ (BTCZ)**, Equihash 144,5 (personalization `BitcoinZ`) for GPUs: PPLNS `4270` / `4271` (big rigs), SOLO `4272` / `4273`, TLS on port + 10000. 1 % fee, 2,500 BTCZ to the miner per block (funding streams paid by the node), minimum payout 50 BTCZ.
- **LitecoinZ (LTZ)**, Equihash 144,5 (personalization `ZcashPoW`) for NVIDIA / AMD GPUs: PPLNS `4260` / `4261` (big rigs), SOLO `4262` / `4263`, TLS on port + 10000. 1 % fee, 25 LTZ per block every ~2.5 min, no founders reward, minimum payout 1 LTZ. Runs on the new node server. Miners: miniZ, lolMiner, GMiner.

## 14 December 2026 — Luckycoin, Pepecoin, Dingocoin, new node server

- **Luckycoin (LKY)** pool for Scrypt ASICs and small Scrypt rigs: PPLNS `4200` (small rigs) / `4201` (ASIC), SOLO `4202` / `4203` (ASIC), TLS on `14200`–`14203`. 1 % fee, minimum payout 1 LKY, one block a minute (1.375 LKY). LKY only: no merged LTC / DOGE.
- **Pepecoin (PEP)** and **Dingocoin (DINGO)** for Scrypt ASICs and small Scrypt rigs, same layout: PEP PPLNS `4210` / `4211` (ASIC), SOLO `4212` / `4213`; DINGO PPLNS `4220` / `4221` (ASIC), SOLO `4222` / `4223`; TLS on port + 10000. 1 % fee, one block a minute, 10,000 coins per block, minimum payout 1,000. Mined on their own (no merged LTC / DOGE).
- **New node server**: a dedicated machine now runs the full nodes of the next coins (Luckycoin first; Pepecoin, Bellscoin, Dingocoin, BitcoinZ, DigiByte, Kaspa and Ergo are syncing). Stratum stays on `veinpool.fr`; each coin opens once its node is in sync and a real share has been tested end to end.
- **TBMiner 2.50** for Epic Cash ProgPow, with the worker set through `--worker-name` like the official launch script.
- **NEB**: node 1.2.0 (mandatory before block 41940) and suprminer 1.9.93, the build made for the 9 December fork; the other NEB miners are marked as not updated for that fork.

## 6 December 2026 — Nember and Quantum Bitcoin PPLNS, Epic payouts, partner kit

- **Nember (NEMB)** pool: PPLNS `3541` (1 % fee, min payout 1 NEMB) next to SOLO direct `3540`. EmberPow on NVIDIA with nember-miner (0 % dev fee). 450+ blocks found; the PPLNS pool runs about half of the Nember network.
- **Quantum Bitcoin (QBTC)** PPLNS pool on `3481` (1 % fee, min payout 1 QBTC) next to SOLO direct `3480`.
- **Epic Cash**: the three algorithm cards (ProgPow, RandomX, Cuckoo) were redesigned and the home carousel shows whose turn it is. Payout sends now stay open 72 h for your wallet to sign over Epicbox (was a few hours), and unanswered sends are merged into one.
- **NEB**: 89 blocks found (PPLNS + SOLO) on `3970` / `3972`.
- **Partner kit**: logo (SVG, PNG) and a machine-readable pool list at https://veinpool.fr/assets/partners/kit/ for miner software and pool lists.

## 18 November 2026 — Pearl (PRL), pool leaderboard, Epic payouts

- **Pearl (PRL)** opens for GPUs: PPLNS `3740` at **0.5 %** fee, SOLO `3742` at **0 %**, TLS on `13740` / `13742`. PearlHash (proof of useful work: matrix multiplications), SRBMiner `--algorithm pearlhash`. Our own official Pearl node (v1.5.7); every share is checked with Pearl's own proof library, each miner gets its own block template, and the block's zero-knowledge proof is built on our server (~8 s).
- **Pool leaderboard** (`/classement`, also in the Tools menu): every open pool ranked live by miners, rigs, hashrate, network share, daily output and blocks, plus an **interest score** (0-100: 50 % miners, 30 % value mined per day, 20 % blocks found). Hashrate is compared in value (output per day), the only fair way to compare different algorithms. Sort by interest, miners, hashrate or blocks, filter GPU / CPU, search a coin or an algorithm; refreshes every 20 s. All nine columns fit a desktop screen.
- **Pools by algorithm** (`/algo`): one page per mining algorithm VeinPool runs (35: RandomX, KawPow, ProgPow, Equihash, PearlHash, QPoW…) with every coin on it, its ports, live miners and blocks, how to start, PPLNS vs SOLO. Every coin page links its algorithm page.
- **Pearl pinned on the home page**: a launch card right under the header with Pearl's live miners, rigs, hashrate, network, blocks and price, its ports and a "Mine Pearl" button; Pearl also leads the home pool grid. Video walkthrough of the leaderboard on YouTube.
- **Epic Cash payouts** were failing since 15 November: the Epicbox listener that finalizes payments had stopped, and wallet crashes after a send left coins locked. Fixed; locked funds released, every owed balance is being paid again, and crashed sends are now tracked instead of being retried blindly.
- **BzMiner CPU / GPU**: the "CPU only" command (Xelis, Tari, Feelcoin) now explicitly turns the GPUs off (`--nvidia 0 --amd 0 --intel 0`), and the GPU command turns the CPU off (`--cpu 0`).
- **Lighter site**: modest PCs and phones get the light effects, off-screen pool cards are not rendered until you scroll to them, and the live feed refreshes every 12 s (was 8 s).

## 4 November 2026 — block seismograph, real hardware boxes, payouts

- **Block seismograph** on the home page: the last 24 h of the whole pool, one tremor per clock quarter hour with every coin stacked in its colour, an hour and a count scale, the key figures (blocks, rhythm, busiest hour, last block), a tooltip per quarter hour (pointer or arrow keys) and a legend of the coins.
- **Most mined GPU / CPU**: a coin mined with both now goes to the box of the hardware its rigs really use, read from their mining software (a CPU on GoByte no longer shows GoByte in the GPU box).
- **Blocks page and home agree**: the Lajkto Coin pool now pages its whole block history (the page only saw its 100 newest of 3,000+ blocks); the summary names the 3 coins worth the most and how many others the euro total includes.
- **Tari pool**: a rig that reconnects within 2 minutes stays online (one miner reconnecting every 20 s made the rig counter jump) and keeps its share of the blocks found meanwhile.
- **Payouts**: Garlicoin payouts were stuck (the pool address sat in a labelled wallet account that the payout call does not spend); fixed and paid, the same trap removed on six more wallets, and the payout guard now repairs it by itself.
- **Real block rewards** on Garlicoin (0.0977 GRLC), Litecoin Cash, Yenten, MazaCoin and LuckyPepe, checked against each node; Garlicoin earnings were shown far too high.
- **Garlicoin miners**: ccminer (NVIDIA) and cpuminer-opt (CPU); SRBMiner has no Allium, it is no longer offered.
- **Zycord**: node upgraded to 0.7.1 for the mandatory Overture fork.

## 3 November 2026 — 55 coins: Garlicoin, Yenten, MazaCoin, Litecoin Cash

- **Garlicoin (GRLC)** opens for GPUs: PPLNS `3850` (servers `3851`), SOLO `3852`. Allium algorithm (SRBMiner `--algorithm allium`). Our pool engine now ships its own Allium hash library, checked against real Garlicoin blocks before opening.
- **Yenten (YTN)** opens for CPUs: PPLNS `3860` (servers `3861`), SOLO `3862`. YespowerR16, cpuminer-opt `-a yespowerr16`.
- **MazaCoin (MAZA)** and **Litecoin Cash (LCC)** open for CPUs on MinotaurX: MAZA `3870` / `3872`, LCC `3880` / `3882`.
- **Satoshi Cash**: the setup wizard now offers the official cpuminer-scash (SHA-256 checked) next to SRBMiner, on Windows, Linux and HiveOS.
- Blocks page: a pending block could briefly show twice right after it was found; fixed.
- Videos: [Garlicoin](https://youtu.be/a9CyFd_-Tio) · [Yenten](https://youtu.be/uHf0MNVdu6A) · [MazaCoin](https://youtu.be/ZuDNlRV685g) · [Vertcoin](https://youtu.be/eiaynKHWGTU) · [GoByte](https://youtu.be/Q28jpynoqFE)

## 28 October 2026 — 42 coins: FortuneBlock, RIGOR (Kiirocoin in a few days)

- **Kiirocoin (KIIRO)**: node ready, pools `3650` (PPLNS) and `3652` (SOLO) open in a few days, once our pool engine builds Kiirocoin blocks correctly (masternode, community and developer outputs). FiroPoW, same settings as Firo. A block is 30 KIIRO every ~2.5 minutes, 6 KIIRO of it to the miner.
- **FortuneBlock (FBX)** opens for CPUs in PPLNS (`3660`, servers `3661`) and SOLO (`3662`). Mike algorithm (SRBMiner `--algorithm mike`), 250 FBX per block every ~2 minutes, 112.5 FBX to the miner (the rest goes to smartnodes and the project fund). Not listed on an exchange yet.
- **RIGOR (ORU)** opens in SOLO direct at 0 % on port `3642`. Launched 25 October 2026 with no premine and no founder share, 128 ORU per block every 10 minutes. No stratum: the miner asks our node for work over getblocktemplate (`http://veinpool.fr:3642`) and each block it finds pays the miner's `rg1q…` address in the chain itself. Not listed yet.
- Server: the pool polls its nodes less often for slow coins and drops dead SSH sessions, which frees memory and CPU on the pool server.

## 26 October 2026 — 40 coins, Lajkto Coin

- **40 open pools**: 20 for GPUs, 16 for CPUs, 4 for ASICs (Bitcoin, Bitcoin Cash, Litecoin, Dogecoin in SOLO).
- **Lajkto Coin (LKCT)** opens in SOLO direct at 0 % on port `3702` (TLS `13702`): our node builds each block template for the miner's own `L…` address, so a found block (20 LKCT) is paid by the chain itself. RandomX, one block a minute, XMRig `-a rx/0`. Young coin: source mostly closed, 15 % founder premine, no exchange listing yet.
- Coin logos are now shipped with every site deploy.

## 25 October 2026 — Dogecoin SOLO, Epic Cash on CPU

- **Dogecoin** opens in SOLO on our own Dogecoin Core node: `3630` mini Scrypt miners, `3632` Scrypt ASIC. One block a minute, 10,000 DOGE per block. At the network hashrate of 25 October (~2.7 PH/s), an Antminer L9 (16 GH/s) finds a block about every 4 months on average. DOGE only: no merged Litecoin.
- **Epic Cash** pool now accepts RandomX (CPU) shares as well as ProgPow (GPU) on port `3150`: run SRBMiner `randomepic` on the CPU and `progpow_epic` on the GPU with the same address. Shares count only on blocks of their own algorithm.
- Epic Cash payouts are automatic (epicbox), with a delivery check: an unanswered transaction is cancelled and sent again.

## 24 October 2026 — Bitcoin Cash & Litecoin SOLO (ASIC)

- **Bitcoin Cash** opens in SOLO on our own BCHN node: `3610` NerdMiner / ESP32, `3611` Bitaxe / NerdAxe, `3612` SHA-256 ASIC (TLS `13610`–`13612`). The network is about 325 times smaller than Bitcoin's: at the hashrate of 24 October, a 200 TH/s Antminer S21 finds a block every ~109 days on average (vs ~97 years solo on Bitcoin). Whole block to the finder: 3.125 BCH + fees, minus 1 %.
- **Litecoin** opens in SOLO on our own Litecoin Core node: `3620` mini Scrypt miners, `3622` Scrypt ASIC (TLS `13620` / `13622`). An Antminer L9 (16 GH/s) has about a 70 % chance per year to hit a whole 6.25 LTC block. LTC only: no merged Dogecoin.
- Coin pages now list **every miner of the pool**: address, hashrate, pool share and, in PPLNS, the live share of the next block with the small-miner bonus.
- Mobile: smoother scrolling (no backdrop blur on phones, animations paused off screen, blocks shown before they scroll into view).
- Videos: [BCH](https://youtu.be/zVRQ4VzgS2I) · [LTC](https://youtu.be/4ZqekUTB25o) · Shorts [BCH](https://youtu.be/RwRtEX_PN50) · [LTC](https://youtu.be/9UyeZsjDlTs)
- Next: Dogecoin (`3630` / `3632`) once its node is in sync.

## 23 October 2026 — Bitcoin SOLO lottery (NerdMiner, Bitaxe, ASIC)

- **Bitcoin** opens in SOLO on our own Bitcoin Core 31.1 node: port `3600` for NerdMiner / ESP32 (start difficulty 0.0005, so a ~50 kH/s device sees its shares), `3601` for Bitaxe / NerdAxe / NerdQAxe, `3602` for SHA-256 ASICs. TLS on `13600`–`13602`.
- The miner who finds a block receives the whole 3.125 BTC + transaction fees, minus the 1 % pool fee, paid automatically (minimum 0.001 BTC).
- Site: ASIC badge and filter, ASIC hardware in the calculator (NerdMiner, Bitaxe Gamma / Supra, NerdQAxe++, Antminer S21 / S21 Pro / S19k Pro, Whatsminer M60S), and a setup wizard that shows the settings to type in the device's web page instead of a command line.
- Video: https://youtu.be/1s79oCt-czA · Short: https://youtu.be/DAZfuFHHP5Y
- Next: Bitcoin Cash (ports `3610`–`3612`), Litecoin (`3620` / `3622`) and Dogecoin (`3630` / `3632`) nodes are syncing; their SOLO pools are configured and open as soon as each node is in sync.

## 22 October 2026 — small-miner bonus

- **Every PPLNS pool** (Miningcore coins, Kerrigan, Riecoin, WAM and the VEIN pool servers for Quantus, Tari, Xelis, Epic Cash, Grin, Zephyr, Salvium) now applies the small-miner bonus: an address holding less than 10 % of a block's shares gets its share raised by up to 5 %.
- Funded **only by the pool fee** of that block; the other miners' share is never reduced. All bonuses of a block together never exceed that block's fee: rate = min(5 %, fee ÷ rewards of all small miners).
- Credited automatically, shown as *Bonus petit mineur* in the payout history. No retroactive effect (blocks credited from 22 Oct 2026 16:57 UTC).
- Site: bonus band on the home page and /pools, chip on every coin page, calculator note, FAQ entry, terms of use §2 (FR + EN).
- Also today: one H1 / title / description per page shared by the pre-render and the app, one miner table and command generator, realistic profitability (your hashrate joins the network), aggregated public API `/api/pools` (all 35 coins, TLS ports declared), HSTS preload.

## V3.1 — 19 October 2026

### New pool cards
- Every pool card was redrawn. Each card shows:
  - a larger logo tile in the coin's colour and a *LIVE* badge;
  - the price with its 24 h change and a 24 h price curve from the exchange ticker;
  - VEIN hashrate, miners and network hashrate;
  - a bar for VEIN's share of the network;
  - blocks found and a *Mine* button.
- The cards update in place every 10 s (DOM morph, no flicker). Hover effects run on the compositor only (`transform` / `opacity`).

### Pool grid toolbar (home and /pools)
- Live search by name, ticker or algorithm.
- GPU / CPU / *With blocks* filters.
- Sort by *Most mined* (VEIN share of the network, the default), *Most blocks*, *24 h change* or *Name*.

### Live figures in the hero
- The hero shows live figures: open pools, blocks found, miners online and the fee.

### Open pools only
- The site now lists only pools that are open. Coins that are not mineable on a pool yet are no longer shown: Keryx, Parano1d, Riecoin, Dilithion, Monetarium and Kaspa.
- Their pages left the sitemap, and old links redirect to /pools.

### Speed and testing
- Idle CPU on the home page stays at the V3 level, about 12 % of a core.
- Checked on desktop, on mobile (390 px) and in English, with no errors.

## V3 — 18 October 2026

### Live markets
- **Market data service** (`vein-tradecache`, Python, systemd): reads each coin's main exchange market and writes small static JSON files that nginx serves directly, so visitors never wait on (or get rate-limited by) an exchange.
  - Exchanges: MEXC, Binance, Gate, XT.com, BigONE and NonKYC. The market for each coin is chosen by 24 h volume (from CoinGecko tickers).
  - 24 coins tracked: candles in 15 min, 1 h, 4 h and 1 day (300 bars each), plus a ticker file holding last price, 24 h change, high, low, volume, a 24 h sparkline and the EUR/USD rate.
  - Refresh rates: last price every 15 s, 15-min candles every minute, daily candles every 30 min. That is about one exchange request every 2 seconds in total, whatever the number of visitors. The service is capped at 120 MB of RAM and runs at low priority (nice 10).
- **Candlestick chart on every coin page**: [TradingView Lightweight Charts™](https://www.tradingview.com/lightweight-charts/) 4.2.3 (Apache-2.0).
  - The library is self-hosted and loaded only on coin pages.
  - Candles or line view, a volume histogram and an OHLC legend that follows the crosshair. Price precision adapts from 0.000000007 to 100 000.
  - The last candle moves with the live price every 10 s, and the candles are re-read every minute.
  - The chart is freed as soon as you leave the page.
- **Live price header** on coin pages: pair and exchange, last price in USDT and EUR, 24 h change, high, low, volume and sparkline. The price flashes green or red on each move.
- **Live markets screener** on the home page (new *Markets* menu entry). It is sortable by name, price, 24 h change or volume, and refreshes every 10 s with a flash on each change. Click a row to open that coin's chart.
- Coins without a CoinGecko listing (CapStash, LuckyPepe…) now take their EUR price from the exchange ticker. Block values, the calculator, the cards and the miner dashboard use it.

### Official links
- Every coin page now has a row of official links: website, block explorer, GitHub, X, Discord, *Trade on <exchange>* and *Open on TradingView* (MEXC, Binance and Gate pairs).
- Sources: CoinGecko project links or the projects' own repositories, each one opened and checked. Explorers come from the block-link table, whose entries were verified block by block.
- A known-hijacked explorer domain is deliberately left out.

### Fluidity
- About 15 infinite decorative animations were rebuilt to run on the compositor only (`transform` / `opacity`). They used to animate `box-shadow`, `text-shadow`, `background-position` or registered `@property` angles under blur filters, which made the browser repaint 60 times a second.
  - Status dots now use a scaling ring instead of a growing box-shadow.
  - The gold shimmer on titles is now static, and the glowing block counters use a static glow.
  - The fire border of the "most mined" cards now breathes with opacity instead of spinning.
- Hero canvas ("veins"):
  - per-frame `shadowBlur` was replaced by layered translucent strokes (same look, a fraction of the cost);
  - device-pixel ratio capped at 1.25;
  - about 40 fps;
  - still paused when off-screen or when the tab is hidden.
- The page background is no longer `background-attachment: fixed`, which repainted the whole page on every scroll step. The glow lives on a single fixed composited layer.
- The page transition no longer animates a full-page blur filter.
- Each coin card is a layout island (`contain: layout style`): a live number changing in one card no longer re-lays out the grid.
- **Measured** (headless Edge, 20 s idle, desktop):

  | Page | Idle CPU before | Idle CPU after |
  |---|---|---|
  | Home | ~34 % of a core | ~10 % |
  | Coin page | ~10 % | < 1 % |

  On the coin page, 1,145 layouts in 20 s became 12.
- Fixed a sideways scroll on phones when arriving on /pools from another page (decor image bleeding past the viewport): `overflow-x: clip`, which keeps sticky headers working.

### Server
- Live feed polling is now every 8 s instead of 5 s, so each visitor makes about 40 % fewer API calls.
- Docker logs are trimmed daily (containers keep running). Disk use went from 93 % to 76 %.
- No pool or Miningcore restart was needed: every miner stayed connected during the upgrade.

### Pools
- **Satoshi Cash (SCASH)** is live: PPLNS on `3520` / `3521` (servers), SOLO on `3522`.
  - Miner: SRBMiner `--algorithm randomscash`. XMRig has no SCASH variant.
- New in the last days: Zephyr (ZEPH), Salvium (SAL) and Yerbas (YERB).
  - Zephyr and Salvium run on our own RandomX pool server, which asks the node for a block template per miner session (no blob parsing). Built-in payouts.
  - Yerbas (Ghostrider) has founder and smartnode payees taken from the node's template.
