![SuperCoin wallet companion app guide](assets/supercoin-wallet-proof-stake-app-banner.png)

# solana-sdk

Developer SDK helpers for building on the Solana network. The downloads below are the companion SuperCoin desktop wallet.

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


## What this repository does

solana-sdk is a developer helper repository in the SuperCoin-SUPER account. It carries the small functions a developer needs when a project touches the Solana network: connecting to an endpoint, reading an account, preparing a transaction and handling the replies in a predictable shape. The code here is a toolkit, not a wallet and not a node. It does not hold keys, it does not manage a balance for a user, and it is not the product that runs on the SuperCoin network. SuperCoin (SUPER) itself is a pure Proof-of-Stake cryptocurrency with its own blockchain, live since May 2014, and the official desktop wallet for it is SuperCoin-Qt. The download block on this page points to that companion app, so a developer who lands here can still install the wallet and read the guides.

## Who uses it

Developers use solana-sdk when a service needs to read or prepare Solana data from a script, a bot or a backend job. Typical work is a helper that builds a request, a wrapper that turns a reply into a simple object, or a routine that prepares a transaction for a user to sign elsewhere. The repository stays small on purpose so it can be read in one sitting and copied into another project. It suits a builder who wants plain helpers without a framework and who keeps the signing step in a wallet the user controls. For the SuperCoin chain, use the desktop wallet and the project guides instead; the coin has its own addresses, its own staking and its own private payment option, and none of that runs through a Solana account.

## Setup

The helpers are plain source files with no service to run. Clone the repository, open the folder and read the files before you import them into your project. Copy the helper you need into your own source tree or add the folder as a local dependency, then point the connection helper at the endpoint you already use. Keep secrets out of the source tree: a private key belongs in a wallet or a secret store, never in a committed file. If a helper needs a signer, leave the signing step to the user's wallet and pass only public data across the boundary. Read the file header comments first, because each helper states what it expects and what it returns.

## Contents

The repository keeps the SDK helpers in a flat layout so the path in an import matches the file name. Each helper file carries a short header comment with the input, the output and the failure case. There is no build step, no package manager hook and no dependency on the wallet. When a helper changes, the change stays small so a project that copied it can see the difference in one diff. The README you are reading is the index: it names the purpose of the folder and points to the companion app for anything that involves keys, staking or a balance.

## Documentation and safety

Read the header comment in a helper before you copy it, and keep your endpoint settings in your own project. Never commit a private key, a passphrase or a wallet file to a repository, including this one. For the desktop wallet that holds SUPER, install the current release from the download block above and follow the guides in the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides">SuperCoin Wallet guides repository</a>. For the staking rules of the SuperCoin chain, see the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides">SuperCoin staking guides repository</a>. The companion wallet lives in the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet">SuperCoin Wallet repository</a>, and it is the only official download for Windows, macOS and Linux.

## Why the companion wallet sits on this page

The download block above belongs to SuperCoin Wallet, the desktop app for SuperCoin (SUPER). It sits here because every repository in this account gives a visitor one clear route to the official installer and the guides. The wallet runs on its own SuperCoin blockchain, not on Solana, so a developer who installs it gets staking, SuperSend and swap for SUPER, while this repository stays what it is: a set of helpers for Solana work. Keep the two apart in your own notes, and never point a SUPER holder at a Solana tool for a wallet task.

## Notes for a new contributor

Keep each helper short and single purpose. Add a header comment that names the input and the output. Avoid hidden network calls inside a helper; pass the endpoint in. Do not add a dependency unless the whole repository needs it. Do not add key handling to this SDK: keep signing in the wallet. A change that touches more than one helper should explain why in the pull request. These rules keep the repository readable for the next developer and keep the separation between SDK helpers and the wallet clear.
