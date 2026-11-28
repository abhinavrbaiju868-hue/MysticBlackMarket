# Mystic Black Market 1.0.0

A Paper 26.3 plugin for rotating item orders. Players visit fixed villager buyers, deposit the requested items into a chest-style GUI, click **SUBMIT ORDER**, and receive Shards through Vault (EssentialsX economy).

## Included settings
- 10 active orders, randomly selected from the configured order pool.
- Rotation every 60 minutes.
- Each player can complete each order once per rotation.
- Fixed buyer locations, one villager per order slot.
- Vault payouts; requires Vault plus an economy provider such as EssentialsX.
- Completion state and rotation cycle persisted in `plugins/MysticBlackMarket/data.yml`.
- Items left in the deposit slot are returned when the GUI closes. Extra matching items are returned after successful submission.

## Requirements
- Paper 26.3
- Java 25
- Vault
- EssentialsX with its economy enabled

## Install
1. Build the plugin JAR (instructions below).
2. Put `mystic-black-market-1.0.0.jar` in `plugins/`.
3. Ensure Vault and EssentialsX are installed and enabled.
4. Restart the server.
5. Stand at the exact location where buyer #1 should stand and run `/mysticmarket setbuyer 1`.
6. Repeat at nine other fixed locations with `/mysticmarket setbuyer 2` through `/mysticmarket setbuyer 10`.
7. Players use `/orders` to view the current requests and right-click a buyer villager to submit an order.

You can put multiple buyers in one market area, but separate spots make the market feel more exploratory. Buyer locations are saved in `plugins/MysticBlackMarket/config.yml` and villagers respawn after restart.

## Build on Windows
Install JDK 25 and Maven 3.9+. Open a terminal in this folder and run:

```bat
mvn -U clean package
```

The JAR will be at `target/mystic-black-market-1.0.0.jar`.

## Build using GitHub Actions
The included workflow `.github/workflows/build.yml` builds the JAR with Java 25 whenever you push this project to a GitHub repository. Download the JAR from the workflow run's Artifacts section.

## Commands
- `/orders` — list active orders and time until rotation.
- `/mysticmarket` — admin help.
- `/mysticmarket setbuyer <1-10>` — save your current location and spawn that fixed buyer.
- `/mysticmarket removebuyer <1-10>` — remove the saved location and buyer.
- `/mysticmarket rotate` — force a new rotation.
- `/mysticmarket status` — show active order count, cycle, and next rotation.
- `/mysticmarket reload` — reload config (active orders change on next rotation).

Admin permission: `mysticmarket.admin` (default: op).

## Customize orders
Edit `plugins/MysticBlackMarket/config.yml` under `orders:`. Each order needs a unique `id`, a valid Bukkit `material`, `amount`, `reward`, and optional `category`. Keep at least 10 valid templates to ensure all 10 active slots can be filled.

Example:

```yaml
- id: string_bundle
  material: STRING
  amount: 128
  reward: 150
  category: "Hunter's Supply"
```

## Notes
- Rewards are deposited into the player's existing Vault economy balance. With Vault + EssentialsX, this is the same balance shown by `/bal`.
- The plugin does not change EssentialsX `/sell` or Fish Rework's fish-selling behavior.
- This is the first implementation. Test on a backup/staging server before installing on the live server.
