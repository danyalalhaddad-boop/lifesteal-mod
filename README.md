# Lifesteal

A **server-side** Lifesteal mod for **Minecraft 26.4 (Fabric)**. Kill players to take their hearts.
Players don't need to install anything. Only the server needs this mod.

**[Download the latest release](https://github.com/danyalalhaddad-boop/lifesteal-mod/releases/latest)**

## How it works

- **Kill a player** and you take one of their hearts: you gain 1, they lose 1.
- **Die to anything else** (mobs, falls, lava) and you lose a heart. It drops as a **Heart**, a named Ghast Tear that anyone can pick up and right-click to absorb (+1 heart).
- Nobody drops below **1 heart**.
- Hearts are saved, so they stay through death, respawn, and server restarts.
- If the killer is already at **20 hearts**, the stolen heart drops instead, so nothing is wasted.
- Dropped hearts disappear after 5 minutes, like any other item.

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `/lifesteal hearts` | everyone | Shows your hearts |
| `/lifesteal hearts <player>` | everyone | Shows someone else's hearts |
| `/lifesteal set <player> <hearts>` | ops (level 2+) | Sets hearts from 1 to 512, past the normal max of 20 |

## Installing on a server

1. Install Fabric Loader 0.20.1 or newer on the server.
2. Put `lifesteal-1.0.0.jar` and Fabric API for 26.4 (`0.169.4+26.4`) in the server's `mods` folder.
3. Start the server.

Players don't need to install anything and join with the normal game. Other mods on your server may still require their own client installs. Lifesteal doesn't.

## Configuration

The balance settings are at the top of `src/main/java/com/lifesteal/Hearts.java`:

- `MIN_HEARTS`: the lowest hearts a player can have (default `1`)
- `NATURAL_MAX_HEARTS`: the normal max from kills and absorbing (default `20`)
- `ABSOLUTE_MAX_HEARTS`: the ceiling for `/lifesteal set` (default `512`)

Change them and rebuild to use your own values.

## Building from source

Requires Java 25.

- Locally: `./gradlew build`. The jar appears in `build/libs/`.
- On GitHub: the workflow in `.github/workflows/build.yml` builds the jar on every push and uploads it as the `lifesteal-mod` artifact in the Actions tab.

## Compatibility

- Minecraft 26.4
- Fabric Loader 0.20.1+
- Fabric API 0.169.4+26.4
- Java 25

## License

CC0-1.0. See [LICENSE](LICENSE).
