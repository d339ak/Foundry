# Foundry Commands

## Project setup

**forge init**

- `forge init --no-git` — new Foundry project (inside ~/Foundry, always use --no-git)

---

<br>

**forge install**

- `forge install <repo> --no-git` — add a library (e.g. Chainlink, OpenZeppelin)
  - `forge install smartcontractkit/chainlink-brownie-contracts --no-git` Example (Chainlink)
  - `forge install OpenZeppelin/openzeppelin-contracts --no-git` Example (OpenZeppelin)
  - Run it from inside the project folder (where foundry.toml is), so it goes into that project's lib/

---

<br>

**Foundry version**

- `forge --version` — shows which Foundry is active (normal or zkSync, see the zkSync section)

<br>

## Build / Compile

- `forge build` — compile contracts (skips if no files changed)
- `forge compile` — compile contracts (same as `forge build`, just another name)
- `forge build --zksync` — compile for zkSync, output goes into `zkout/` (not `out/`). Needs the zkSync Foundry active. The first run downloads the zkSync compiler (zksolc), so it can look stuck for a minute or two.

<br>

## Formatting

- `forge fmt` — formats all the .sol files in the project (spacing, indentation)
- `forge fmt --check` — only shows what would change, does not change anything
- VS Code (Nomic Solidity extension) already formats on save, so `forge fmt` usually finds nothing to fix.

<br>

## Local blockchain

**Starting Anvil**

- `anvil` — start local chain (chain ID 31337, RPC http://127.0.0.1:8545)
- `anvil --version` — check the Anvil version

---

<br>

**What Anvil shows**

- Anvil gives test accounts with fake ETH and their test private keys. These are public, never use them on a real chain.
- Keep Anvil running in its own terminal. In it you can see each transaction hash, contract address, gas used and block time (in UTC).

---

<br>

**Starting anvil-zksync (local zkSync chain)**

- `anvil-zksync` — start local zkSync chain (chain ID 260, RPC http://127.0.0.1:8011)
  - "Listening on 0.0.0.0:8011" means it listens everywhere, so use `http://127.0.0.1:8011` or `http://localhost:8011`
- `anvil-zksync --version` — check the anvil-zksync version
- It comes with `foundryup-zksync`. Normal `anvil` stays as it is, both work side by side with different names.
- Like Anvil it shows rich test accounts, private keys and a mnemonic. The "disabled" items in its config (EVM interpreter, health check, L1 etc.) are optional extras, not needed.
- `Ctrl + C` — stop Anvil or anvil-zksync. Both are in-memory, so all deployed contracts are gone after stopping.

<br>

## Deploy

**Using forge create**

- `forge create src/SimpleStorage.sol:SimpleStorage --interactive --broadcast` — deploy one contract
- `forge create src/SimpleStorage.sol:SimpleStorage --rpc-url http://127.0.0.1:8545 --private-key <anvil-key> --broadcast` — deploy one contract

**To zksync (only forge create, script doesn't work that well with zksync)**

- `forge create src/SimpleStorage.sol:SimpleStorage --rpc-url $ZK_RPC_URL --account zksyncKey --broadcast -vvvv --zksync` — deploy to anvil-zksync
  - `zksyncKey` = keystore made from one of the anvil-zksync rich account keys
  - `forge create` always needs `<path>:<ContractName>`, because one .sol file can have many contracts. Without it: "contract source info format must be `<path>:<contractname>`"
  - `--zksync` is needed, otherwise it is sent the normal EVM way
  - `--legacy` (shown in the video) is not needed with the new foundry-zksync
  - Flag order does not matter, `--zksync` can go at the end
  - Output: "Deployer" = the account that sent it (the zksyncKey address), "Deployed to" = the new contract address
- Update 14 Dec 2026: `forge script` with `--zksync` also worked (see the zkSync section)

---

<br>

**Using Script**

- `forge script script/DeploySimpleStorage.s.sol` — deploy using a script to an internal simulated blockchain (nothing is sent anywhere, safe to run any time)
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545` — simulation to deploy using a script on an anvil chain. Without "--broadcast" it is only a dry run
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --private-key <key>` — deploy using a script

---

<br>

**Using Script (in DEV, with .env)**

- To not use private key in forge script, you can do the below, but only in DEV env, never PROD
  - Create ".env" file in your project folder. Don't make this file in PRODUCTION.
  - Make sure .env is in your parent git project's ".gitignore" file
  - Add lines such as PRIVATE_KEY=your private key and RPC_URL=http://127.0.0.1:8545
  - Then in your terminal do run `source .env` which will add the env variables into our shell
  - Then do `echo $PRIVATE_KEY` which will show your private key there.
  - Now you can run forge script as below, for PROD use `--interactive` instead.
- `forge script script/DeploySimpleStorage.s.sol --rpc-url $RPC_URL --broadcast --private-key $PRIVATE_KEY` — deploy using a script with environment variables. Only for DEV.

---

<br>

**Using Script (in PROD, with --interactive)**

- Use a Password Encrypted Keystore. Other method below for info purposes.
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --interactives 1` — deploy using a script. Ok for PROD. (1 will ask for one private key)
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --interactive` — deploy using a script. Ok for PROD. (this by default will ask for only one private key)

---

<br>

**Using Script (in PROD, with password encrypted keystore)**

- `cast wallet import defaultKey --interactive` — Imports a private key interactively and encrypts it with a password, then it saves it as 'keystore account' with name 'defaultKey'. Returns the 'Address' of the 'keystore account' which you will need to use later each time you use this keystore account, now optional in the new Foundry version.
- `cast wallet list` — List all saved keystore accounts by name (no keys or passwords shown or asked)
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://localhost:8545 --account defaultKey --sender <address of defaultKey> --broadcast -vvvv` — Deploy on Anvil using the encrypted "defaultKey" keystore (asks for its password) and show full detail (-vvvv).
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://localhost:8545 --account defaultKey --broadcast -vvvv` — Not using the address of the keyStore, as its optional in the new Foundry version.
- The keystore file is saved in Ubuntu (WSL) at `~/.foundry/keystores/`
  - `cd ~/.foundry/keystores/` then `ls` — see the keystore files

---

<br>

**Using Script (Sepolia testnet, with keystore)**

- `cast wallet import sepoliaKey --interactive` — saves the MetaMask test account's private key as keystore 'sepoliaKey' (one key per keystore, so a new name, not 'defaultKey')
- `cast wallet address --account sepoliaKey` — shows the address again (asks for the password). It is the same address as the MetaMask account (one private key = one address, on every EVM chain).
- `forge script script/DeploySimpleStorage.s.sol --rpc-url $SEPOLIA_RPC_URL_PUBLIC --account sepoliaKey --broadcast` — deploy to Sepolia
- RPC URL: free public one, `https://ethereum-sepolia-rpc.publicnode.com` (in .env as `SEPOLIA_RPC_URL_PUBLIC`)
  - Alchemy sign up said "Sign up not available" (14 Dec 2026), even with Google
  - MetaMask's own Sepolia RPC URL hides its Infura key, so it can't be copied for Foundry
  - Copilot suggests placeholder Infura / mainnet URLs inside .env, don't accept them
  - Infura and Alchemy are both node providers, a "node" is just the door to the network (Sepolia)

---

<br>

**Extra Information about the Deploy script (script/DeploySimpleStorage.s.sol)**

- import {Script} from "forge-std/Script.sol"; -> contract is Script, gives us vm
- vm.startBroadcast(); ... vm.stopBroadcast(); -> only lines in between become real transactions
- new SimpleStorage(); -> the deploy itself, inside the broadcast block
- The script contract (DeploySimpleStorage) itself is never deployed, it only runs on my computer. Only the `new SimpleStorage()` inside the broadcast block goes on chain.

**Run on Anvil:**

- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --interactives 1`

<br>

## Cast

- `cast --help` — list everything Cast can do
- `cast --to-base <hex> dec` — convert a hex value to a normal number
  - `cast --to-base 0xb296a dec` → 731498 (the `gas` field in our SimpleStorage deploy)
- `cast chain-id --rpc-url <url>` — asks the node which chain it is (`chain-id` is a cast command, not a variable)
  - `cast chain-id --rpc-url $ZK_RPC_URL` → 260 (anvil-zksync)
  - If you get 31337 by mistake, the variable was empty (run `source .env`) and cast asked the local Anvil instead

---

<br>

**Cast - Saving a private key safely (keystore)**

- `cast wallet import defaultKey --interactive` — imports a private key, encrypts it with a password and saves it as a keystore account named 'defaultKey'. Shows its address (giving the address later is now optional in the new Foundry version).
- `cast wallet list` — list all saved keystore accounts by name (no keys or passwords shown or asked)

---

<br>

**Cast - Interacting with Contracts**

**Before you start**

- Anvil must be running in its own terminal. "Connection refused" = Anvil is not running.
- Anvil starts empty every time, so deploy the contract again first.
- In every new terminal: cd into the project folder, then `source .env` (otherwise: "a value is required for '--rpc-url' but none was supplied")
- Contract address: `broadcast/DeploySimpleStorage.s.sol/31337/run-latest.json` → `contractAddress` (only `forge script` writes this file, `forge create` only prints the address in the terminal)

**Help**

- `cast send --help` — to view help about send
- `cast call --help` — to view help about call

**Send and read**

- `cast send <contract address> "function(datatypesOfParams)" <values> --rpc-url $RPC_URL --account defaultKey` — sends a transaction (changes state, costs gas). Asks for the keystore password.
  - `cast send 0x5fbdb2315678afecb367f032d93f642f64180aa3 "store(uint256)" 123 --rpc-url $RPC_URL --account defaultKey` — example
- `cast call <contract address> "function()" --rpc-url $RPC_URL` — only reads, free, no transaction. Returns the value in hex.
  - `cast call 0x5fbdb2315678afecb367f032d93f642f64180aa3 "retrieve()" --rpc-url $RPC_URL` — example, returns 0x...7b
- `cast --to-base <hex> dec` — turn the hex result into a normal number
  - `cast --to-base 0x000000000000000000000000000000000000000000000000000000000000007b dec` → 123

**Checking a transaction**

- `cast receipt <tx hash> --rpc-url $RPC_URL` — shows `status` (1 = success) and `to` (the address it went to)
- ⚠️ A send to an address with no contract still shows status 1 (success), because there is no code there to fail. Make sure `to` is the same address you use in `cast call`.

<br>

## zkSync

**Switching Foundry versions (normal and zkSync)**

- `curl -L https://raw.githubusercontent.com/matter-labs/foundry-zksync/main/install-foundry-zksync | bash` — one time only, installs the `foundryup-zksync` installer
  - The whole line is one command. Without `| bash` it only prints the script on screen and installs nothing.
  - No need to clone the matter-labs repo like in the video, the curl way does the same and is the official way
  - Run from any folder, it installs into `~/.foundry` (hidden, small f, tools + keystores), not into `~/Foundry` (my work folder)
- `foundryup-zksync` — switch to the zkSync forge and cast (also installs `anvil-zksync`)
  - `forge --version` → forge Version 1.3.5, foundry-zksync 0.1.10 (zkSync one)
  - Telemetry question ("help us improve") → answered No, no difference
- `foundryup` — switch back to normal ("vanilla") Foundry, `forge --version` → 1.10.x
- Each switch downloads the tools again (a minute or two). Projects and keystores are not touched, only `~/.foundry/bin` changes. Do all the zkSync work together, then switch back once.
- Not all L2s need this. Arbitrum, Optimism, Base work with normal Foundry. zkSync has its own virtual machine, so only zkSync needs it.

---

<br>

**Deploy and interact on anvil-zksync**

- `forge create ... --zksync` — see Deploy → To zksync
- `forge script script/DeploySimpleStorage.s.sol --rpc-url $ZK_RPC_URL --account zksyncKey --broadcast -vvvv --zksync` — deploy with the script
  - After ":" `forge script` needs the **script** contract name (`:DeploySimpleStorage`), or leave it out (only one script contract in the file). `:SimpleStorage` gives "Could not find target contract".
  - Saves into `broadcast/DeploySimpleStorage.s.sol/260/run-latest.json`
- `cast send 0x6B828bcb33305478cd7d27eB323F5C5B7b4aFdbe "store(uint256)" 777 --rpc-url $ZK_RPC_URL --account zksyncKey` — example
- `cast call 0x6B828bcb33305478cd7d27eB323F5C5B7b4aFdbe "retrieve()" --rpc-url $ZK_RPC_URL` — example, returns 0x...309
- `cast --to-base 0x0000000000000000000000000000000000000000000000000000000000000309 dec` → 777

---

<br>

**ZKsync Era Testnet (chain ID 312)**

- ⚠️ The video says ZKsync Sepolia = chain ID 300. That is the old testnet. ZKsync now uses chain ID 312, called "ZKsync Era Testnet".
- In .env: `ZK_SEPOLIA_RPC_URL=https://rpc.zksync-era-testnet.zksync.dev` (official URL from the ZKsync docs. The old `https://sepolia.era.zksync.dev` also returns 312 now.)
- `cast chain-id --rpc-url $ZK_SEPOLIA_RPC_URL` → 312
- MetaMask → Add a custom network: Network name `ZKsync Era Testnet`, RPC URL as above, Chain ID `312`, Currency symbol `ETH`. Custom networks show under "Custom networks", not "Test networks" (can't move them).
- My old zkSync ETH is on the old 300 network, it does not show on 312.

---

<br>

**Getting test ETH on ZKsync Era Testnet (312)**

- The zkSync Portal bridge and faucets (QuickNode etc.) only showed the old 300 network, so I bridged with zksync-cli
- MetaMask "Send" only sends on the same chain, it does not bridge
- Bridge from Ethereum Sepolia only (not Linea Sepolia, that is a different L2)
- `npx zksync-cli bridge deposit --help` — see the options (`--chain` list has zksync-era-testnet)
- `npx zksync-cli bridge deposit --chain zksync-era-testnet --amount 0.1 --l1-rpc https://ethereum-sepolia-rpc.publicnode.com --rpc https://rpc.zksync-era-testnet.zksync.dev` — bridge 0.1 Sepolia ETH to 312
  - Without `--l1-rpc` and `--rpc` it failed with "could not decode result data (BAD_DATA)" and nothing was sent
  - "from" is not asked, it comes from the private key. Deposit always goes from Sepolia (L1).
  - Asks "private key of the sender" (testnet account only). Recipient on L2 = same address by default, just press Enter.
  - Sepolia balance went 1.357 → 1.256 (0.1 + gas). Arrived on 312 after some minutes.

---

<br>

**Not needed / old video stuff**

- Docker and `npx zksync-cli dev config` (zkSync local node) — not needed, `anvil-zksync` does the same
- `forge console` — does not exist in the current Foundry ("unrecognized subcommand")
- `which npm npx node` — showed `/mnt/c/Program Files/nodejs/...` = the Windows npm, used by WSL. Ubuntu has no Node of its own. Install Node in Ubuntu with nvm before the Full-Stack Web3 course.

<br>

## Foundry output files (broadcast folder)

**Where the files are**

- Foundry saves every forge script run in `broadcast/DeploySimpleStorage.s.sol/<chain ID>/` inside the project
  - Folder name = chain ID. 31337 = Anvil (local). 11155111 = Sepolia. 260 = anvil-zksync (local). 312 = ZKsync Era Testnet.
  - `dry-run/` — runs done without --broadcast (simulations)
  - `run-latest.json` — the most recent run. The `run-<timestamp>.json` files are older copies, no need to read them.

---

<br>

**Fields in `run-latest.json` → `transactions` → `transaction`**

- `from` — the address that signed the transaction
- `to` — null when deploying a new contract
- `gas` — gas amount, in hex
- `value` — ETH sent, `0x0` for a deploy
- `input` — the deployment code (the data field)
- `nonce` — counter of transactions from that account, goes up by one each time
- `chainId` — in hex. `0x7a69` = 31337
- In the new Foundry version there is no `rpc`, `type` or `accessList` inside the transaction. The transaction type is in `receipts` (`0x2` = the standard EIP-1559 type). `accessList` is an optional gas saving list, mostly empty, ignore for now.
- At the bottom: `timestamp`, `chain` and `commit`

---

<br>

**Transaction types**

- `transactionType` (CALL / CREATE) is only a Foundry label: is it calling a contract or making a new one. It is not the real tx type.
- The real type is in `receipts` → `type`
  - Anvil and Sepolia: `transactionType` CREATE, `type` `0x2`
  - zkSync: `transactionType` CALL (to zkSync's ContractDeployer system contract) and CREATE inside `additionalContracts`, `type` `0x71` (= 113, the zkSync type)
- Type 0 = legacy (one gas price, `--legacy` sends this). Type 2 = base fee + priority tip (today's default). Type 113 = zkSync (paymasters, account abstraction).
- Auditor angle: the tx type rarely changes the contract. Changing the chain can (tx.gasprice used for refunds, tx.origin assumptions, CREATE / CREATE2 addresses are calculated differently on zkSync).

---

<br>

**How to check a run is fresh**

- look at `timestamp` (Unix time in UTC, Brisbane is UTC + 10)
- or look at the transaction hash and block time in the Anvil terminal
- The hash is `null` in a dry run, a real hash only comes with --broadcast.
- A fresh Anvil with the same deploy gives the same hash and contract address, so do not use the hash alone to check freshness.

<br>

## Terminal

**History**

- `history` — list the commands you ran before (each one has a line number)
- `history 100` — show only the last 100 commands (simplest)
  - `history tail -100` does not work ("numeric argument required")
- `history > history.txt` — save the history into a file (easier to copy from VS Code)
- `history | tail -n 100` — show only the last 100 commands
- Check history for any real private key before sharing it anywhere.

**Deleting commands from history**

- `history -d 152` — delete line 152
- `history -d 150-152` — delete lines 150 to 152 (a range, only for lines next to each other)
- Lines in different places: delete one by one, biggest number first (deleting a smaller one first moves all the numbers after it down by one)
- `history -w` — save the change to the history file (~/.bash_history)
- Run these in the same terminal where the command was typed. Another open terminal keeps its own copy and adds it back when it closes.
- Many lines to delete: close all other terminals, then `code ~/.bash_history` and delete the lines in VS Code

---

<br>

**Moving around**

- `cd` — go to home folder. `cd ..` — go up one folder. `ls` — list files.

<br>

## Safety

**Keys**

- Never put a real wallet private key in a command (it is saved in terminal history)
- The Anvil keys are only for testing. Real money keys only in an encrypted keystore, with a password.
- After copying a private key from MetaMask, clear the clipboard (copy something else) so the key does not stay there.

---

<br>

**Files**

- `.env` must be in `.gitignore`. Check with `git status`, if `.env` does not show up it is ignored.
- Do not keep a `.env.example` with real values in the git repo.
- Etherscan API key is not a money key, but still keep it in `.env` as `ETHERSCAN_API_KEY`, not on GitHub.

---

<br>

**Backup**

- A keystore is just a file, back it up on two USB drives in different places. Keep the password separate from the USB.

<br>

## Git

**One-time setup**

- `git --version` — check Git is installed
  - `git --version` → git version 2.43.0 - example

- `git config --global user.name "<name>"` — set your name
  - `git config --global user.name "abc"` — example

- `git config --global user.email "<email>"` — set your GitHub email
  - `git config --global user.email "abc@abc.com"` — example

- `git config --global --list` — check name and email

---

<br>

**Getting a repo**

- `git clone <url> .` — clone into the current folder (the dot = this folder)
  - `cd ~/Foundry` then `git clone https://github.com/d339ak/Foundry.git .`

---

<br>

**Daily work (run from ~/Foundry)**

- `Ctrl + Shift + G` — VS Code Source Control shortcut: does git add, git commit and git push together (write message → Commit → Sync Changes)

- `git status` — see what changed (green = new, red = not staged)

- `git add .` — stage all changes
  - `git add Simple-Storage/src/SimpleStorage.sol` — stage just one file

- `git commit -m "<message>"` — save a snapshot
  - `git commit -m "Added SimpleStorage deploy script"`

- `git push` — send commits to GitHub

- `git pull` — get latest from GitHub (use in the D drive copy)

---

<br>

**Fixing mistakes**

- `git rm -r --cached <folder>` — stop tracking on GitHub, keep on laptop
  - `git rm -r --cached Simple-Storage/lib`
- 00-Audits/ added to ~/Foundry/.gitignore — whole folder ignored (shows grey in VS Code)

---

<br>

**.gitignore lines for Foundry (in ~/Foundry/.gitignore)**

- `zkout/` — zkSync build output, same as `out/`
- `**/broadcast/*/31337/` — local Anvil runs
- `**/broadcast/*/260/` — local anvil-zksync runs
- `**/broadcast/**/dry-run/` — simulations on real networks (nothing was sent)
- Real testnet runs (11155111 Sepolia, 312 ZKsync Era Testnet) are not ignored on purpose. They are the deploy record (no private keys inside), good for the portfolio.

<br>

## VS Code shortcuts

**Preview and sidebars**

- `Ctrl + K` then `V` — Called Chord. Opens the preview mode of a file (markdown file) side by side.
- `Ctrl + Shift + V` — Opens the preview mode of a file (markdown file) in the same tab
- `Ctrl + Alt + B` — Opens/Hides the side bar (copilot chat/claude code window)
- `Ctrl + B` — Opens/Hides the left side bar (file explorer)

---

<br>

**Other shortcuts**

- `Ctrl + S` — save file
- `Ctrl + Shift + P` — command palette (search any setting or command)
- `Ctrl + ,` — settings. Search "compact folders" and untick it to see each folder level separately in the explorer.
- `Shift + Alt + F` — format document
- `Ctrl + -` / `Ctrl + +` / `Ctrl + 0` — zoom out / in / reset
- `Ctrl + Shift + G` — Source Control (add, commit, push)

---

<br>

**Ubuntu terminal and opening folders**

- `Ctrl + Shift + V` — paste in Ubuntu terminal
- Right-click (mouse) — paste in Ubuntu terminal
- `code .` — open current folder in VS Code (from Ubuntu terminal)
- `explorer.exe .` — open current folder in Windows Explorer
- Before typing a command, click inside VS Code first. If the YouTube video has focus, keys like J, K, L jump or pause the video.

---

<br>

**YouTube**

- `T` — theater mode (video bigger, side thumbnails go below). `F` — full screen.

<br>

## Windows shortcuts (3 monitors)

**Snapping windows**

- `Windows + Left / Right` — snap a window to the left / right half
- `Windows + Z` — snap layouts menu
- Resizing two snapped windows: drag the edge of the window you want to make smaller

---

<br>

**Moving between monitors**

- `Windows + Shift + Left / Right` — move the window to the next monitor

<br>

## Markdown tips (for this file)

- Horizontal line: `---` on its own line, with an empty line above and below it
- Space between bullets: leave one empty line
- Sub-bullet: four spaces, then `- ` and the text
