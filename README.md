<p align="center">
  <a href="https://veinpool.fr/en"><img src="assets/banner.jpg" alt="VeinPool — 67 coins, PPLNS, SOLO and Squads, +5% small-miner bonus, own full nodes, EU" width="100%"></a>
</p>

<p align="center">
  <a href="https://veinpool.fr/en"><img src="https://img.shields.io/badge/website-veinpool.fr-f6c76e?style=for-the-badge" alt="website"></a>
  <img src="https://img.shields.io/badge/location-EU%20%F0%9F%87%AB%F0%9F%87%B7-2b6cb0?style=for-the-badge" alt="EU">
  <img src="https://img.shields.io/badge/modes-PPLNS%20%7C%20SOLO-28a745?style=for-the-badge" alt="modes">
  <img src="https://img.shields.io/badge/fee-1%25%20PPLNS%20%26%20SOLO-ff8f4f?style=for-the-badge" alt="fees">
  <img src="https://img.shields.io/badge/small--miner%20bonus-up%20to%20%2B5%25-58e3b8?style=for-the-badge" alt="small-miner bonus up to +5%">
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20FR-8a2be2?style=for-the-badge" alt="EN FR">
</p>

**VEIN** runs mining pools for small and new proof-of-work coins. Every pool sits on **its own full node** — no proxy, no rented hashrate — and gives you the choice between **PPLNS** (steady payouts, shared by merit) and **SOLO** (the whole block is yours).

<p align="center"><a href="https://veinpool.fr/en"><img src="assets/site-home.jpg" alt="veinpool.fr home: live hashrate gauges, most mined coins" width="92%"></a></p>

> ✅ **Now tracked on MiningBoard** (19 Nov): VeinPool is listed on [MiningBoard](https://miningboard.com/pools/veinpool.fr), the independent site that tracks mining pools, hardware and coin profitability. Every coin appears in PPLNS and SOLO side by side with our published fees and payout minimums, verified against our own API and per-coin feeds (refreshed every 2 min). Check our hashrate, fees and payouts independently: [miningboard.com/pools/veinpool.fr](https://miningboard.com/pools/veinpool.fr)

<p align="center"><a href="https://miningboard.com/pools/veinpool.fr?utm_source=veinpool.fr&utm_medium=referral&utm_campaign=tracked_on_miningboard"><img src="https://veinpool.fr/assets/partners/mb-badge-dark.svg" alt="Tracked on MiningBoard" height="44"></a></p>

> 🆕 **24 Nov — Rincoin (RIN) live**: CPU pool on RinHash (BLAKE3 + Argon2d + SHA3), `veinpool.fr:3930` (PPLNS) / `3932` (SOLO), 1 % fee, payouts from 1 RIN, `SRBMiner-MULTI --algorithm rinhash --disable-gpu --pool veinpool.fr:3930 --wallet R…` → [veinpool.fr/en/coin/rin](https://veinpool.fr/en/coin/rin)
>
> 🆕 **23 Nov — Ryo (RYO) live**: the coin that created CryptoNight-GPU, `veinpool.fr:3920` (PPLNS) / `3921` (farms) / `3922` (SOLO), TLS `13920` / `13922`, 1 % fee, payouts from 1 RYO. Tested with SRBMiner-Multi on an RTX 4090: `--algorithm cryptonight_gpu --gpu-intensity 1024`. → [veinpool.fr/en/coin/ryo](https://veinpool.fr/en/coin/ryo)
>
> 🆕 **23 Nov — Neural Engine Byte (NEB) live**: GPU pool for the coin where every hash trains a neural network, `veinpool.fr:3970` (PPLNS) / `3972` (SOLO), 1 % fee, payouts from 1 NEB, `ffgn --pool veinpool.fr:3970 --wallet neb1… --worker rig1` → [veinpool.fr/en/coin/neb](https://veinpool.fr/en/coin/neb)
>
> 🆕 **23 Nov — Tari C29 (GPU) + reliability update**: **Tari C29** (Cuckaroo29) pool on `veinpool.fr:3650` (PPLNS) / `3652` (SOLO), same Tari balance as the CPU pool, `lolMiner --coin TARI --pool veinpool.fr:3650 --user YOUR_TARI_ADDRESS.rig1` · [veinpool.fr/en/coin/xtmc](https://veinpool.fr/en/coin/xtmc). Epic Cash: no more stale shares, fresh block templates guaranteed, and your dashboard shows the EPIC waiting for your epicbox wallet. Salvium payouts sent as soon as funds unlock. Every block now shows its effort and the rig that found it. A patrol agent checks nodes, pools, payouts and the site every 10 minutes.

> 💎 **New — Pearl (PRL) pool** (18 Nov): proof-of-useful-work GPU coin (PearlHash), listed on Coinbase, Kraken and Gate. **PPLNS at 0.5 % fee** on `3740` (TLS `13740`), **SOLO at 1 %** on `3742` (TLS `13742`), own official Pearl node, every share verified with Pearl's own library. `SRBMiner-MULTI --algorithm pearlhash --pool veinpool.fr:3740 --wallet YOUR_PRL1P_ADDRESS.rig1` · [veinpool.fr/en/coin/prl](https://veinpool.fr/en/coin/prl)

> 📊 **New — pool leaderboard** (18 Nov): where are the miners? Every pool ranked live by miners, rigs, hashrate (valued in €/day so algorithms compare), network share, blocks and an interest score; filter GPU / CPU, search an algorithm · [veinpool.fr/en/classement](https://veinpool.fr/en/classement) · pools by algorithm: [veinpool.fr/en/algo](https://veinpool.fr/en/algo)

<p align="center"><a href="https://veinpool.fr/en/classement"><img src="assets/site-leaderboard.jpg" alt="VeinPool pool leaderboard: every pool ranked live by miners, rigs, hashrate, network share, daily output, blocks and interest" width="92%"></a></p>

> 📈 **New — block seismograph** (4 Nov): the home page now shows the last 24 h of the whole pool as a seismogram, one tremor per clock quarter hour, every coin in its own colour, with the rhythm (≈ one block every 1.4 min right now), the busiest hour and the last block; hover or use the arrow keys for the detail of each quarter hour. The *most mined* GPU and CPU boxes now follow the hardware the rigs really use, read from their mining software. → [veinpool.fr/en](https://veinpool.fr/en) · [all blocks](https://veinpool.fr/en/blocks)

<p align="center"><a href="https://veinpool.fr/en"><img src="assets/site-seismograph.jpg" alt="Block seismograph: the last hours of the whole pool, one tremor per quarter hour, every coin in its colour" width="92%"></a></p>


> 🔥 **Busiest pools right now** (6 Dec): **Nember** PPLNS `3541` / SOLO `3540` (450+ blocks, about half the network), **NEB** `3970` / `3972`, **Epic Cash** `3150` (ProgPow + RandomX), `3154` (Cuckatoo31), SOLO `3152`. New: Quantum Bitcoin PPLNS `3481`. → [changelog](CHANGELOG.md)


> 🔗 **New — Gemlink (GLINK)** (15 Dec): Equihash 144,5 (`sngemPoW`) GPU pool, PPLNS `4230` / `4231` (big rigs) and SOLO `4232` / `4233`, 1 % fee, a block every minute on a very small network.
> 🔷 **New — DigiByte (DGB)** (15 Dec): Scrypt ASIC pool `4290` / `4291` (ASIC), SOLO `4292` / `4293`, and SHA-256 pool for Bitaxe and ASICs `4300` / `4301`, SOLO `4302` / `4303`. 1 % fee, ~242 DGB per block.
> ⚡ **New — FewBit (FBIT)** (15 Dec): GhostRider CPU pool, PPLNS `4250` / `4251` (servers) and SOLO `4252` / `4253`, 1 % fee, a block every 2 min on a tiny network. SRBMiner `--algorithm ghostrider`. → [fbit](https://veinpool.fr/en/coin/fbit)

> ⚡ **New — BitcoinZ (BTCZ)** (15 Dec): Equihash 144,5 GPU pool, PPLNS `4270` / `4271` and SOLO `4272` / `4273`, 2,500 BTCZ per block. miniZ `--par=144,5 --pers=BitcoinZ`. → [btcz](https://veinpool.fr/en/coin/btcz)

> ⚡ **New — LitecoinZ (LTZ)** (15 Dec): Equihash 144,5 GPU pool, PPLNS `4260` / `4261` (big rigs) and SOLO `4262` / `4263`, 1 % fee, 25 LTZ per block, very few other pools. miniZ `--par=144,5 --pers=ZcashPoW`. → [ltz](https://veinpool.fr/en/coin/ltz)

> 🍀 **New — Luckycoin (LKY), Pepecoin (PEP), Dingocoin (DINGO)** (14 Dec): Scrypt ASIC pools on ports `4200`-`4223`. Luckycoin: Scrypt, PPLNS `4200` / `4201` (ASIC) and SOLO `4202` / `4203` (ASIC), 1 % fee, one block a minute. First coin on our new node server, with more Scrypt, Equihash, Kaspa and Ergo coins on the way. → [lky](https://veinpool.fr/en/coin/lky)

> 🧑‍🤝‍🧑 **New — Squads on PPLNS + SOLO coins** (31 Oct): mine solo as a team, share only the blocks your squad finds, by merit. Open squad for everyone: `VEIN-RZP3` (put `RZP3-` in front of your rig name). → [squads](https://veinpool.fr/en/escouades)

> ⛏️ **67 coins to mine** (16 Dec): GPU, CPU and ASIC, PPLNS or SOLO, every one on its own full node. Newest: **SealNet** (KawPow GPU, ports `4310`-`4313`), **TecnoCoin** (RandomX CPU, `4320`-`4323`), **CAMO** (RandomX CPU, `3990`-`3992`). → [all pools](https://veinpool.fr/en/pools)
>
> 🧑‍🤝‍🧑 **New — Squads (beta).** A third mode between PPLNS and SOLO: a small closed group mines solo together and shares **only the blocks the group finds**, by merit (window of 2 network difficulties). No account: add the squad code to your rig name (`7KQ2-rig1`) and use the squad port — Satoxcoin `3143`, Phicoin `3573`. Every block gets a public split statement with its SHA-256 fingerprint. → [create or join a squad](https://veinpool.fr/en/escouades)

<p align="center"><a href="https://veinpool.fr/en/pools"><img src="assets/40-coins.jpg" alt="50+ coins on VeinPool: GPU, CPU and ASIC" width="92%"></a></p>

> 🐕 **New — Dogecoin SOLO for Scrypt ASICs** (25 Oct): one block a minute, 10,000 DOGE per block; at today's network hashrate an Antminer L9 finds a whole block about every **4 months** on average (ports `3630` mini / `3632` ASIC, DOGE only). And **Epic Cash now takes CPUs too** (RandomX, `randomepic` on `3150`): mine Epic with your GPU and your CPU at the same time. → [doge](https://veinpool.fr/en/coin/doge) · [epic](https://veinpool.fr/en/coin/epic)
>
> ⚡ **New — Bitcoin Cash & Litecoin SOLO for ASICs.** Same SHA-256 ASIC, very different odds: a 200 TH/s S21 solo finds a block about every **97 years** on Bitcoin, about every **3.5 months** on Bitcoin Cash (ports `3610` NerdMiner · `3611` Bitaxe · `3612` ASIC). Litecoin for Scrypt ASICs: an Antminer L9 has about a **70 % chance per year** to hit a whole 6.25 LTC block (ports `3620` / `3622`, LTC only). Own full nodes, 1 % fee, no KYC. → [bch](https://veinpool.fr/en/coin/bch) · [ltc](https://veinpool.fr/en/coin/ltc) · 🎬 [BCH video](https://youtu.be/zVRQ4VzgS2I) · [LTC video](https://youtu.be/4ZqekUTB25o)

> ₿ **Bitcoin SOLO lottery for NerdMiner, Bitaxe & ASIC.** Our own Bitcoin Core node, ports `3600` (NerdMiner, tiny start difficulty) · `3601` (Bitaxe / NerdAxe) · `3602` (SHA-256 ASIC). Find a block and the whole 3.125 BTC + fees is yours (minus 1 %). Honest odds: a lottery ticket, but a real one. → [veinpool.fr/en/coin/btc](https://veinpool.fr/en/coin/btc) · 🎬 [video](https://youtu.be/1s79oCt-czA)

> 💚 **New — small-miner bonus, up to +5 % on every PPLNS pool.** If your address holds less than 10 % of a block's shares, your share of that block is raised by up to 5 %, **paid out of our 1 % fee — never out of the other miners**. The rate falls fairly as small miners multiply: rate = min(5 %, 1 % ÷ share of the block held by all small miners) → +5 % each while small miners are ≤ 20 % of a block, +2 % at 50 %, +1 % with 100 small miners. Why: so a single GPU or a home CPU gets a real chance next to the farms. [Details](https://veinpool.fr/en/faq#bonus)

- ⚡ **Realtime dashboard** — your rigs appear the second they connect, with alerts when one drops or finds a block
- 🎯 **PPLNS or SOLO** on the same coin, just switch port
- ₿ **ASIC too**: Bitcoin SOLO lottery for NerdMiner (port `3600`), Bitaxe (`3601`) and SHA-256 ASICs (`3602`); Bitcoin Cash (`3610`–`3612`) and Litecoin (`3620` / `3622`) and Dogecoin (`3630` / `3632`) SOLO for ASICs
- 🪙 **SOLO direct** on Warthog, Zycord and Lajkto Coin: our node builds the block template **for your own address**, the chain pays you directly — the pool never holds your funds (1 % fee, taken as 6 minutes of pool work every 10 hours)
- 🧮 **Pool vs solo calculator** and a live hardware ranking (GPUs and CPUs, net of electricity)
- 🔍 Every block the pool finds, with its rig, effort, confirmations and explorer link
- 📈 **New in V3 — live markets**: a TradingView-style candlestick chart on every coin page (15 min → 1 day, refreshed every 10 s from the coin's main exchange) and a live screener of all VEIN coins on the home page

### What's new in V3 (October 2026)

<p align="center"><a href="https://veinpool.fr/en/coin/rin"><img src="assets/site-coin-header.jpg" alt="Coin page: ports, payout mode, ready-to-paste miner command (Rincoin)" width="92%"></a></p>

- **Live price header** on each coin page: last trade, 24 h change, high / low, volume and sparkline, read from the coin's main exchange (MEXC, Binance, Gate, XT.com, BigONE or NonKYC)
- **Official links** for every coin: website, block explorer, GitHub, X, Discord, plus *Trade on …* and *Open on TradingView* where the pair is listed there
- **Candlestick chart** ([TradingView Lightweight Charts™](https://www.tradingview.com/lightweight-charts/), self-hosted, loaded only on coin pages) with volume bars, OHLC legend and 15 min / 1 h / 4 h / 1 day views
- **Live markets screener** on the home page, sortable by price, change or volume, with price flashes on every move
- **3× lighter while idle**: decorative animations rebuilt to run on the GPU compositor only — home page idle CPU down from ~34 % to ~10 % of a core, coin pages from ~10 % to under 1 %
- Coins CoinGecko doesn't list yet (CapStash, LuckyPepe…) now get their euro value from the exchange, so blocks, calculator and cards show what they are worth
- Fewer API calls per visitor (live feed every 8 s instead of 5 s) and a lighter server; all miners stayed connected during the upgrade

Full technical notes: **[CHANGELOG.md](CHANGELOG.md)**

<table>
  <tr>
    <td width="50%"><a href="https://veinpool.fr/en/coin/neb"><img src="assets/site-market-chart.jpg" alt="Live candlestick chart on each coin page"></a></td>
    <td width="50%"><a href="https://veinpool.fr/en"><img src="assets/site-live-markets.jpg" alt="Live markets screener on the home page"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Live candles from the coin's main exchange, every coin page</sub></td>
    <td align="center"><sub>Every VEIN coin's market, live, on the home page</sub></td>
  </tr>
</table>

### Live right now

<p align="center"><a href="https://veinpool.fr/en/coin/btc"><img src="assets/site-btc.jpg" width="49%" alt="Bitcoin SOLO lottery page: live BTC price, network stats and odds for a Bitaxe"></a> <a href="https://veinpool.fr/en/materiel"><img src="assets/site-hardware.jpg" width="49%" alt="Best mining hardware, ranked live by net earnings"></a></p>

**67 coins (GPU · CPU · ASIC)** (16 Dec 2026) · live stats: https://veinpool.fr/en/pools

### Coins

Every coin runs on its own full node. *SOLO direct*: the block template pays your own address, the pool never holds the coins.
**GPU** · 26 coins

| Coin | Algo | Mode |
|---|---|---|
| [Aurora Borealis](https://veinpool.fr/en/coin/abrs) · ABRS | KawPow | PPLNS · SOLO |
| [BitcoinZ](https://veinpool.fr/en/coin/btcz) · BTCZ | Equihash 144,5 | PPLNS · SOLO |
| [CapStash](https://veinpool.fr/en/coin/cap) · CAP | WhirlpoolX2 | PPLNS · SOLO |
| [Epic Cash](https://veinpool.fr/en/coin/epic) · EPIC | ProgPow | PPLNS · SOLO |
| [Firo](https://veinpool.fr/en/coin/firo) · FIRO | FiroPoW | PPLNS · SOLO |
| [Gemlink](https://veinpool.fr/en/coin/glink) · GLINK | Equihash 144,5 | PPLNS · SOLO |
| [Grin](https://veinpool.fr/en/coin/grin) · GRIN | Cuckatoo32 | PPLNS · SOLO |
| [Karlsen](https://veinpool.fr/en/coin/kls) · KLS | KarlsenHashV2 | PPLNS · SOLO |
| [Kerrigan](https://veinpool.fr/en/coin/krgneq) · KRGN | Equihash 192,7 | PPLNS · SOLO |
| [LitecoinZ](https://veinpool.fr/en/coin/ltz) · LTZ | Equihash 144,5 | PPLNS · SOLO |
| [Monacoin](https://veinpool.fr/en/coin/mona) · MONA | Lyra2REv2 | PPLNS · SOLO |
| [Nember](https://veinpool.fr/en/coin/nemb) · NEMB | EmberPow | PPLNS · SOLO |
| [Neoxa](https://veinpool.fr/en/coin/neox) · NEOX | KawPow | PPLNS · SOLO |
| [Neurai](https://veinpool.fr/en/coin/xna) · XNA | KawPow | PPLNS · SOLO |
| [Neural Engine Byte](https://veinpool.fr/en/coin/neb) · NEB | NebHash v2 | PPLNS · SOLO |
| [Nexa](https://veinpool.fr/en/coin/nexa) · NEXA | NexaPow | PPLNS · SOLO |
| [Pearl](https://veinpool.fr/en/coin/prl) · PRL | PearlHash | PPLNS · SOLO |
| [Phicoin](https://veinpool.fr/en/coin/phi) · PHI | PhiHash | PPLNS · SOLO · Squad |
| [Quantum Bitcoin](https://veinpool.fr/en/coin/qbtc) · QBTC | SHA-256 (QBTC) | PPLNS · SOLO |
| [Quantus](https://veinpool.fr/en/coin/qtc) · QTC | QPoW | PPLNS · SOLO |
| [Qubitcoin](https://veinpool.fr/en/coin/qubit) · QTC | Qhash | PPLNS · SOLO |
| [Ravencoin](https://veinpool.fr/en/coin/rvn) · RVN | KawPow | PPLNS · SOLO |
| [Satoxcoin](https://veinpool.fr/en/coin/satox) · SATOX | KawPow | PPLNS · SOLO · Squad |
| [SealNet](https://veinpool.fr/en/coin/slnt) · SLNT | KawPow | PPLNS · SOLO |
| [Tari C29](https://veinpool.fr/en/coin/xtmc) · XTM | Cuckaroo29 | PPLNS · SOLO |
| [Ycash](https://veinpool.fr/en/coin/yec) · YEC | Equihash 192,7 | PPLNS · SOLO |
| [Zero](https://veinpool.fr/en/coin/zer) · ZER | Equihash 192,7 | PPLNS · SOLO · Squad |

**CPU** · 30 coins

| Coin | Algo | Mode |
|---|---|---|
| [CAMO](https://veinpool.fr/en/coin/camo) · CAMO | RandomX | PPLNS · SOLO |
| [Cascoin](https://veinpool.fr/en/coin/cas) · CAS | MinotaurX | PPLNS · SOLO |
| [Conceal](https://veinpool.fr/en/coin/ccx) · CCX | CryptoNight-GPU | PPLNS · SOLO |
| [FewBit](https://veinpool.fr/en/coin/fbit) · FBIT | GhostRider | PPLNS · SOLO |
| [FortuneBlock](https://veinpool.fr/en/coin/fbx) · FBX | Mike | PPLNS · SOLO |
| [Garlicoin](https://veinpool.fr/en/coin/grlc) · GRLC | Allium | PPLNS · SOLO · Squad |
| [GoByte](https://veinpool.fr/en/coin/gbx) · GBX | NeoScrypt | PPLNS · SOLO |
| [Groestlcoin](https://veinpool.fr/en/coin/grs) · GRS | Groestl | PPLNS · SOLO |
| [GSP Coin](https://veinpool.fr/en/coin/gspc) · GSPC | GhostRider | PPLNS · SOLO · Squad |
| [Kylacoin](https://veinpool.fr/en/coin/kcn) · KCN | Flex | PPLNS · SOLO |
| [Lajkto Coin](https://veinpool.fr/en/coin/lkct) · LKCT | RandomX | PPLNS · SOLO |
| [LuckyPepe](https://veinpool.fr/en/coin/lpepe) · LPEPE | YescryptR32 | PPLNS · SOLO |
| [Opacra](https://veinpool.fr/en/coin/opca) · OPCA | RandomOPCA | SOLO direct |
| [Phoenixcoin](https://veinpool.fr/en/coin/pxc) · PXC | NeoScrypt | PPLNS · SOLO |
| [Qwertycoin](https://veinpool.fr/en/coin/qwc) · QWC | RandomX | PPLNS · SOLO |
| [RCPU](https://veinpool.fr/en/coin/rcpu) · RCPU | RandomX (RCPU) | PPLNS · SOLO |
| [Riecoin](https://veinpool.fr/en/coin/ric) · RIC | Stella (nombres premiers) | PPLNS |
| [Rincoin](https://veinpool.fr/en/coin/rin) · RIN | RinHash | PPLNS · SOLO |
| [Ryo](https://veinpool.fr/en/coin/ryo) · RYO | CryptoNight-GPU | PPLNS · SOLO |
| [Salvium](https://veinpool.fr/en/coin/sal) · SAL | RandomX | PPLNS · SOLO |
| [Satoshi Cash](https://veinpool.fr/en/coin/scash) · SCASH | RandomX (SCASH) | PPLNS · SOLO |
| [Tari](https://veinpool.fr/en/coin/xtm) · XTM | RandomXT | PPLNS · SOLO |
| [TecnoCoin](https://veinpool.fr/en/coin/tec) · TEC | RandomX | PPLNS · SOLO |
| [Tidecoin](https://veinpool.fr/en/coin/tdc) · TDC | YespowerTIDE | PPLNS · SOLO |
| [WAM Coin](https://veinpool.fr/en/coin/wam) · WAM | RandomX | PPLNS |
| [Warthog](https://veinpool.fr/en/coin/wart) · WART | Janushash | PPLNS · SOLO |
| [Xelis](https://veinpool.fr/en/coin/xel) · XEL | XelisHash v3 | PPLNS · SOLO |
| [Yerbas](https://veinpool.fr/en/coin/yerb) · YERB | Ghostrider | PPLNS · SOLO · Squad |
| [Zephyr](https://veinpool.fr/en/coin/zeph) · ZEPH | RandomX | PPLNS · SOLO |
| [Zycord](https://veinpool.fr/en/coin/zcd) · ZCD | RandomX v2 | SOLO direct |

**ASIC** · 11 coins

| Coin | Algo | Mode |
|---|---|---|
| [Bitcoin](https://veinpool.fr/en/coin/btc) · BTC | SHA-256 | SOLO |
| [Bitcoin Cash](https://veinpool.fr/en/coin/bch) · BCH | SHA-256 | SOLO |
| [Dash](https://veinpool.fr/en/coin/dash) · DASH | X11 | PPLNS · SOLO |
| [DigiByte](https://veinpool.fr/en/coin/dgb) · DGB | Scrypt | PPLNS · SOLO |
| [DigiByte SHA-256](https://veinpool.fr/en/coin/dgbsha) · DGB | SHA-256 | PPLNS · SOLO |
| [Dingocoin](https://veinpool.fr/en/coin/dingo) · DINGO | Scrypt | PPLNS · SOLO |
| [Dogecoin](https://veinpool.fr/en/coin/doge) · DOGE | Scrypt | SOLO |
| [Litecoin](https://veinpool.fr/en/coin/ltc) · LTC | Scrypt | SOLO |
| [Luckycoin](https://veinpool.fr/en/coin/lky) · LKY | Scrypt | PPLNS · SOLO |
| [Pepecoin](https://veinpool.fr/en/coin/pep) · PEP | Scrypt | PPLNS · SOLO |
| [Soqucoin](https://veinpool.fr/en/coin/soq) · SOQ | Scrypt | SOLO direct |
| [Vexta](https://veinpool.fr/en/coin/vtx) · VTX | SHA-256 | PPLNS · SOLO |

<table>
  <tr>
    <td width="50%"><a href="https://veinpool.fr/en/pools"><img src="assets/site-pools.jpg" alt="Pool cards with live stats and blocks found by VEIN"></a></td>
    <td width="50%"><a href="https://veinpool.fr/en/blocks"><img src="assets/site-blocks.jpg" alt="Every block found by VEIN, with rig, status and reward"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Every coin, with live hashrate and the blocks VEIN found on it</sub></td>
    <td align="center"><sub>Every block: rig, maturity, reward in coins and euros</sub></td>
  </tr>
</table>

### Quick start
```bash
# Warthog SOLO direct (GPU + CPU) — block paid straight to your address
bzminer -a warthog -w YOUR_ADDRESS.rig1 -p stratum+tcp://veinpool.fr:3340 --nvidia --amd --cpu


# Ravencoin (KawPow) — wallet address = login, no account
t-rex -a kawpow -o stratum+tcp://veinpool.fr:3080 -u YOUR_ADDRESS.rig1 -p x
```
👉 All ports and ready-made commands for Windows, Linux, HiveOS and MMPOS: **[veinpool/mining-configs](https://github.com/veinpool/mining-configs)** · or the wizard on each coin page.

### Open source
- **[miningcore-live-rigs](https://github.com/veinpool/miningcore-live-rigs)** — realtime rig connect/disconnect events for Miningcore pools
- **[mining-configs](https://github.com/veinpool/mining-configs)** — stratum ports and miner commands for every VEIN coin

🌍 **https://veinpool.fr/en** · en français : **https://veinpool.fr** · 📫 contact@veinpool.fr
