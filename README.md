# eurobuddha

Apps, MiniDapps and infrastructure for the [Minima](https://minima.global) blockchain — a chain where every user runs a full node on their phone.

**Stores:** [PandaApps](https://github.com/eurobuddha/minima-core-apks) (native Android APK catalog) · [PandaDapps](https://eurobuddha.com) (MiniDapp store)

---

## 💬 Parlons — private chat, powered by Maxima

| Repo | What it is |
|---|---|
| [maxima](https://github.com/eurobuddha/maxima) | **Parlons** (Android) + the wire-compatible Maxima reimplementation: shared JVM core, headless relay server, desktop client. Private P2P chat with an in-chat Minima wallet — no servers, no accounts. |

## 📱 Native Android — minimaCore companions

Native apps that talk to the [minimaCore node](https://github.com/eurobuddha/minima-core-android) over IPC. Installable via the [PandaApps store](https://github.com/eurobuddha/minima-core-apks).

| Repo | App |
|---|---|
| [minima-core-android-pandaapps](https://github.com/eurobuddha/minima-core-android-pandaapps) | **PandaApps** — the app store itself (+ PandaGet) |
| [minima-core-android-atomix](https://github.com/eurobuddha/minima-core-android-atomix) | **AtomiX** — trustless cross-chain atomic swaps (MINIMA/mxUSDT ↔ Ethereum USDT) |
| [minima-core-android-salon](https://github.com/eurobuddha/minima-core-android-salon) | **The Salon** — social: identity, profiles, DMs |
| [minima-core-android-pandapools](https://github.com/eurobuddha/minima-core-android-pandapools) | **PandaPools** — AMM: pools, swaps, liquidity |
| [minima-core-android-pandadex](https://github.com/eurobuddha/minima-core-android-pandadex) | **PandaDEX** — on-chain limit-order exchange |
| [minima-core-android-wallet](https://github.com/eurobuddha/minima-core-android-wallet) · [-utxo](https://github.com/eurobuddha/minima-core-android-utxo) · [-nftwallet](https://github.com/eurobuddha/minima-core-android-nftwallet) | Wallets — standard, explicit UTXO selection, NFTs |
| [minima-core-android-history](https://github.com/eurobuddha/minima-core-android-history) · [-blockexplorer](https://github.com/eurobuddha/minima-core-android-blockexplorer) | Transaction history mirror · chain explorer |
| [minima-core-android-mail](https://github.com/eurobuddha/minima-core-android-mail) | **Minima Mail** — encrypted on-chain mail |
| [minima-core-android-casino](https://github.com/eurobuddha/minima-core-android-casino) · [openly](https://github.com/eurobuddha/openly) | **Zero Edge Casino** · **Openly** p2p proposition betting |
| [minima-core-android-merchshop](https://github.com/eurobuddha/minima-core-android-merchshop) · [-merchinbox](https://github.com/eurobuddha/minima-core-android-merchinbox) · [-merchstudio](https://github.com/eurobuddha/minima-core-android-merchstudio) | **miniMall** — on-chain storefronts (shop / vendor inbox / authoring studio) |
| [statenft-suite](https://github.com/eurobuddha/statenft-suite) | **Atelier** — State NFT collections: one tokenid, many consensus-enforced identities |
| [minima-core-android-expert](https://github.com/eurobuddha/minima-core-android-expert) | **Minima Expert** — offline on-device RAG Q&A over the Minima corpus |
| [minima-core-android-futurecash](https://github.com/eurobuddha/minima-core-android-futurecash) · [-vestr](https://github.com/eurobuddha/minima-core-android-vestr) | Time-locked payments · token vesting |
| [minima-core-android-terminal](https://github.com/eurobuddha/minima-core-android-terminal) · [-terminalide](https://github.com/eurobuddha/minima-core-android-terminalide) | Node terminals (basic · IDE with full autocomplete) |
| [minima-core-android-brainwallet](https://github.com/eurobuddha/minima-core-android-brainwallet) · [-entropy](https://github.com/eurobuddha/minima-core-android-entropy) · [-keyreuses](https://github.com/eurobuddha/minima-core-android-keyreuses) | Key tools — brain wallet, provably-fair seed generation, signature-reuse audit |
| [minima-core-android-ethwallet](https://github.com/eurobuddha/minima-core-android-ethwallet) · [-faucet](https://github.com/eurobuddha/minima-core-android-faucet) · [-filez](https://github.com/eurobuddha/minima-core-android-filez) · [-limit](https://github.com/eurobuddha/minima-core-android-limit) | ETH wallet · faucet · node file area · limit-order DEX |
| [freezepeach](https://github.com/eurobuddha/freezepeach) | **FreezePeach** — self-custodial, censorship-resistant chat + wallet |

## 🧩 MiniDapps (run inside any Minima node)

[PocketWeb](https://github.com/eurobuddha/PocketWeb) (decentralized web browser + file system) · [Limit](https://github.com/eurobuddha/Limit) (on-chain limit-order DEX) · [utxoWallet](https://github.com/eurobuddha/utxoWallet) · [Wager](https://github.com/eurobuddha/Wager) (prediction markets) · [pandadex-mds](https://github.com/eurobuddha/pandadex-mds) · [pandapools-mds](https://github.com/eurobuddha/pandapools-mds) · [atomix-mds](https://github.com/eurobuddha/atomix-mds) · [thunder](https://github.com/eurobuddha/thunder) (L2 casino) · [universal-casino](https://github.com/eurobuddha/universal-casino) · [entropy](https://github.com/eurobuddha/entropy) · [AnyPhraseRecovery](https://github.com/eurobuddha/AnyPhraseRecovery) (webwallet seed sweeps) · [myHistory](https://github.com/eurobuddha/myHistory) · [keyuses](https://github.com/eurobuddha/keyuses) · [futurecash-next](https://github.com/eurobuddha/futurecash-next) · [terminal-ide-mds](https://github.com/eurobuddha/terminal-ide-mds) · [LinternetPlaza](https://github.com/eurobuddha/LinternetPlaza) · [miniMerch](https://github.com/eurobuddha/miniMerch) / [multiMerch](https://github.com/eurobuddha/multiMerch) / [pocketShop](https://github.com/eurobuddha/pocketShop) (shops) · [minimafaucetminidapp](https://github.com/eurobuddha/minimafaucetminidapp) · [Linsta](https://github.com/eurobuddha/Linsta) · [asteroids](https://github.com/eurobuddha/asteroids)

## 🖥️ Desktop

| Repo | What it is |
|---|---|
| [minimacore-desktop](https://github.com/eurobuddha/minimacore-desktop) | **minimaCore Desktop** — macOS/Windows/Linux node wrapper with wallet, Terminal, History, Faucet, minimaMail |
| [maxima](https://github.com/eurobuddha/maxima) (desktop module) | **Parlons desktop** — full chat client, releases tagged `desktop-v*` |
| [minimall-core](https://github.com/eurobuddha/minimall-core) | miniMall Studio desktop builds + native shop/inbox APK builder |
| [miniMerch](https://github.com/eurobuddha/miniMerch) | Multi-product shop builder (desktop + CLI) |

## 🏪 Stores & distribution

| Repo | What it is |
|---|---|
| [minima-core-apks](https://github.com/eurobuddha/minima-core-apks) | **PandaApps catalog** — `apks.json` manifest; every APK is served from its app's own GitHub Releases |
| [dappstore](https://github.com/eurobuddha/dappstore) | **PandaDapps** MiniDapp store manifests + front-ends (eurobuddha.com) |
| [minimacore-appstore](https://github.com/eurobuddha/minimacore-appstore) | MDS MiniDapp mirroring the PandaApps catalog into MiniHub |

## 🛠️ Tools & infrastructure

[minima-installer](https://github.com/eurobuddha/minima-installer) (one-command node install) · [minima-skill](https://github.com/eurobuddha/minima-skill) (AI knowledge pack for building on Minima) · [raspberry](https://github.com/eurobuddha/raspberry) (Minima OS Pi image) · [minima-faucet](https://github.com/eurobuddha/minima-faucet) (faucet backend) · [filtr](https://github.com/eurobuddha/filtr) (retro effects studio, WebGL2) · [minimaXTorderOverlay](https://github.com/eurobuddha/minimaXTorderOverlay) (market-making overlay)
