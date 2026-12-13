# Foundry Commands

## Project setup

forge init

- `forge init --no-git` — new Foundry project (inside ~/Foundry, always use --no-git)

---

<br>

forge install

- `forge install <repo> --no-git` — add a library (e.g. Chainlink, OpenZeppelin)
  - `forge install smartcontractkit/chainlink-brownie-contracts --no-git` Example (Chainlink)
  - `forge install OpenZeppelin/openzeppelin-contracts --no-git` Example (OpenZeppelin)
  - Run it from inside the project folder (where foundry.toml is), so it goes into that project's lib/

<br>

## Build / Compile

- `forge build` — compile contracts (skips if no files changed)
- `forge compile` — compile contracts (same as `forge build`, just another name)

<br>

## Local blockchain

Starting Anvil

- `anvil` — start local chain (chain ID 31337, RPC http://127.0.0.1:8545)

---

<br>

What Anvil shows

- Anvil gives test accounts with fake ETH and their test private keys. These are public, never use them on a real chain.
- Keep Anvil running in its own terminal. In it you can see each transaction hash, contract address, gas used and block time (in UTC).

<br>

## Deploy

Using forge create

- `forge create src/SimpleStorage.sol:SimpleStorage --interactive --broadcast` — deploy one contract
- `forge create src/SimpleStorage.sol:SimpleStorage --rpc-url http://127.0.0.1:8545 --private-key <anvil-key> --broadcast` — deploy one contract

---

<br>

Using Script

- `forge script script/DeploySimpleStorage.s.sol` — deploy using a script to an internal simulated blockchain (nothing is sent anywhere, safe to run any time)
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545` — simulation to deploy using a script on an anvil chain. Without "--broadcast" it is only a dry run
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --private-key <key>` — deploy using a script

---

<br>

Using Script (in DEV, with .env)

- To not use private key in forge script, you can do the below, but only in DEV env, never PROD
  - Create ".env" file in your project folder. Dont make this file in PRODUCTION.
  - Make sure .env is in your parent git project's ".gitignore" file
  - Add lines such as PRIVATE_KEY=your private key and RPC_URL=http://127.0.0.1:8545
  - Then in your terminal do run `source .env` which will add the env variables into our shell
  - Then do `echo $PRIVATE_KEY` which will show your private key there.
  - Now you can run forge script as below, for PROD use `--interactive` instead.
- `forge script script/DeploySimpleStorage.s.sol --rpc-url $RPC_URL --broadcast --private-key $PRIVATE_KEY` — deploy using a script with environment variables. Only for DEV.

---

<br>

Using Script (in PROD, with --interactive)

- Use a Password Encrypted Keystore. Other method below for info purposes.
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --interactives 1` — deploy using a script. Ok for PROD. (1 will ask for one private key)
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --interactive` — deploy using a script. Ok for PROD. (this by default will ask for only one private key)

---

<br>

Using Script (in PROD, with password encrypted keystore)

- `cast wallet import defaultKey --interactive` - Imports a private key interactively and encrypts it with a password, then it saves it as 'keystore account' with name 'defaultKey'. Returns the 'Address' of the 'keystore account' which you will need to use later each time you use this keystore account, now optional in the new Foundry version.
- `cast wallet list` - List all saved keystore accounts by name (no keys or passwords shown or asked)
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://localhost:8545 --account defaultKey --sender <address of defaultKey> --broadcast -vvvv` — Deploy on Anvil using the encrypted "defaultKey" keystore (asks for its password) and show full detail (-vvvv).
- `forge script script/DeploySimpleStorage.s.sol --rpc-url http://localhost:8545 --account defaultKey --broadcast -vvvv` — Not using the address of the keyStore, as its optional in the new Foundry version.
- The keystore file is saved in Ubuntu (WSL) at `~/.foundry/keystores/`
  - `cd ~/.foundry/keystores/` then `ls` — see the keystore files

---

<br>

Extra Information about the Deploy script (script/DeploySimpleStorage.s.sol)

- import {Script} from "forge-std/Script.sol"; -> contract is Script, gives us vm
- vm.startBroadcast(); ... vm.stopBroadcast(); -> only lines in between become real transactions
- new SimpleStorage(); -> the deploy itself, inside the broadcast block

Run on Anvil:
forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --interactives 1

<br>

📄 commands.md – full new "## Cast" section (ready to paste)

## Cast

- `cast --help` — list everything Cast can do
- `cast --to-base <hex> dec` — convert a hex value to a normal number
  - `cast --to-base 0xb296a dec` → 731498 (the `gas` field in our SimpleStorage deploy)

---

<br>

Cast - Saving a private key safely (keystore)

- `cast wallet import defaultKey --interactive` — imports a private key, encrypts it with a password and saves it as a keystore account named 'defaultKey'. Shows its address (giving the address later is now optional in the new Foundry version).
- `cast wallet list` — list all saved keystore accounts by name (no keys or passwords shown or asked)

---

<br>

Cast - Interacting with Contracts

Before you start

- Anvil must be running in its own terminal. "Connection refused" = Anvil is not running.
- Anvil starts empty every time, so deploy the contract again first.
- In every new terminal: cd into the project folder, then `source .env` (otherwise: "a value is required for '--rpc-url' but none was supplied")
- Contract address: `broadcast/DeploySimpleStorage.s.sol/31337/run-latest.json` → `contractAddress` (only `forge script` writes this file, `forge create` only prints the address in the terminal)

Help

- `cast send --help` — to view help about send
- `cast call --help` — to view help about call

Send and read

- `cast send <contract address> "function(datatypesOfParams)" <values> --rpc-url $RPC_URL --account defaultKey` — sends a transaction (changes state, costs gas). Asks for the keystore password.
  - `cast send 0x5fbdb2315678afecb367f032d93f642f64180aa3 "store(uint256)" 123 --rpc-url $RPC_URL --account defaultKey` — example
- `cast call <contract address> "function()" --rpc-url $RPC_URL` — only reads, free, no transaction. Returns the value in hex.
  - `cast call 0x5fbdb2315678afecb367f032d93f642f64180aa3 "retrieve()" --rpc-url $RPC_URL` — example, returns 0x...7b
- `cast --to-base <hex> dec` — turn the hex result into a normal number
  - `cast --to-base 0x000000000000000000000000000000000000000000000000000000000000007b dec` → 123

Checking a transaction

- `cast receipt <tx hash> --rpc-url $RPC_URL` — shows `status` (1 = success) and `to` (the address it went to)
- ⚠️ A send to an address with no contract still shows status 1 (success), because there is no code there to fail. Make sure `to` is the same address you use in `cast call`.

<br>

## Foundry output files (broadcast folder)

Where the files are

- Foundry saves every forge script run in `broadcast/DeploySimpleStorage.s.sol/<chain ID>/` inside the project
  - Folder name = chain ID. 31337 = Anvil (local). 11155111 = Sepolia.
  - `dry-run/` — runs done without --broadcast (simulations)
  - `run-latest.json` — the most recent run. The `run-<timestamp>.json` files are older copies, no need to read them.

---

<br>

Fields in `run-latest.json` → `transactions` → `transaction`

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

How to check a run is fresh

- look at `timestamp` (Unix time in UTC, Brisbane is UTC + 10)
- or look at the transaction hash and block time in the Anvil terminal
- The hash is `null` in a dry run, a real hash only comes with --broadcast.
- A fresh Anvil with the same deploy gives the same hash and contract address, so do not use the hash alone to check freshness.

<br>

## Terminal

📄 commands.md – full new "History" section (ready to paste)

History

- `history` — list the commands you ran before (each one has a line number)
- `history > history.txt` — save the history into a file (easier to copy from VS Code)
- `history | tail -n 100` — show only the last 100 commands
- Check history for any real private key before sharing it anywhere.

Deleting commands from history

- `history -d 152` — delete line 152
- `history -d 150-152` — delete lines 150 to 152 (a range, only for lines next to each other)
- Lines in different places: delete one by one, biggest number first (deleting a smaller one first moves all the numbers after it down by one)
- `history -w` — save the change to the history file (~/.bash_history)
- Run these in the same terminal where the command was typed. Another open terminal keeps its own copy and adds it back when it closes.
- Many lines to delete: close all other terminals, then `code ~/.bash_history` and delete the lines in VS Code

---

<br>

Moving around

- `cd` — go to home folder. `cd ..` — go up one folder. `ls` — list files.

<br>

## Safety

Keys

- Never put a real wallet private key in a command (it is saved in terminal history)
- The Anvil keys are only for testing. Real money keys only in an encrypted keystore, with a password.

---

<br>

Files

- `.env` must be in `.gitignore`. Check with `git status`, if `.env` does not show up it is ignored.
- Do not keep a `.env.example` with real values in the git repo.
- Etherscan API key is not a money key, but still keep it in `.env` as `ETHERSCAN_API_KEY`, not on GitHub.

---

<br>

Backup

- A keystore is just a file, back it up on two USB drives in different places. Keep the password separate from the USB.

<br>

## Git

One-time setup

- `git --version` — check Git is installed
  - `git --version` → git version 2.43.0 - example

- `git config --global user.name "<name>"` — set your name
  - `git config --global user.name "abc"` - example

- `git config --global user.email "<email>"` — set your GitHub email
  - `git config --global user.email "abc@abc.com"` - example

- `git config --global --list` — check name and email

---

<br>

Getting a repo

- `git clone <url> .` — clone into the current folder (the dot = this folder)
  - `cd ~/Foundry` then `git clone https://github.com/d339ak/Foundry.git .`

---

<br>

Daily work (run from ~/Foundry)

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

Fixing mistakes

- `git rm -r --cached <folder>` — stop tracking on GitHub, keep on laptop
  - `git rm -r --cached Simple-Storage/lib`
- 00-Audits/ added to ~/Foundry/.gitignore — whole folder ignored (shows grey in VS Code)

<br>

## VS Code shortcuts

Preview and sidebars

- `Ctrl + K` then `V` - Called Chord. Opens the preview mode of a file (markdown file) side by side.
- `Ctrl Shift + V` - Opens the preview mode of a file (markdown file) in the same tab
- `Ctrl + Alt + B` - Opens/Hides the side bar (copilot chat/claude code window)
- `Ctrl + B` - Opens/Hides the left side bar (file explorer)

---

<br>

Other shortcuts

- `Ctrl + S` — save file
- `Ctrl + Shift + P` — command palette (search any setting or command)
- `Ctrl + ,` — settings. Search "compact folders" and untick it to see each folder level separately in the explorer.
- `Shift + Alt + F` — format document
- `Ctrl + -` / `Ctrl + +` / `Ctrl + 0` — zoom out / in / reset
- `Ctrl + Shift + G` — Source Control (add, commit, push)

---

<br>

Ubuntu terminal and opening folders

- `Ctrl + Shift + V` — paste in Ubuntu terminal
- `Right-click from mouse` — paste in Ubuntu terminal
- `code .` — open current folder in VS Code (from Ubuntu terminal)
- `explorer.exe .` — open current folder in Windows Explorer
- Before typing a command, click inside VS Code first. If the YouTube video has focus, keys like J, K, L jump or pause the video.

<br>

## Windows shortcuts (3 monitors)

Snapping windows

- `Windows + Left / Right` — snap a window to the left / right half
- `Windows + Z` — snap layouts menu
- Resizing two snapped windows: drag the edge of the window you want to make smaller

---

<br>

Moving between monitors

- `Windows + Shift + Left / Right` — move the window to the next monitor

<br>

## Markdown tips (for this file)

- Horizontal line: `---` on its own line, with an empty line above and below it
- Space between bullets: leave one empty line
- Sub-bullet: four spaces, then `- ` and the text
