# 🍏 Magic Apple

**A NeoForge mod for Minecraft 26.1.2 that adds 20 magical apples. Each apple has its own effects, a crafting recipe and a rare drop from leaves.**

![Build](https://github.com/Draitz/MagicApple-NeoForge/actions/workflows/build.yml/badge.svg)

<img src="docs/apples.png" alt="The 10 magic apples" width="100%">

## Features

- **10 magical apples**, all edible even at full hunger, each with its own theme
- **10 empowered variants** (Epic rarity) with longer and stronger effects
- **Custom flight effect**: the Ascension Apple lets you fly for 3 minutes, with its own status icon and Slow Falling for a safe landing
- **Chaos Apple**: rolls 1 to 5 random positive or negative effects; the empowered version can roll level II
- **Loot modifiers**: normal apples drop rarely (0.1 %) from the leaves of five tree types
- **Shaped crafting recipes** for all 20 apples, plus a custom creative tab

| Apple | Effects | Found in |
|---|---|---|
| Ascension | Flight (3 min), Slow Falling, Regeneration | Oak leaves |
| Speed | Speed III | Oak leaves |
| Nightseer | Night Vision (3 min) | Dark oak leaves |
| Chaos | 1–5 random effects | Dark oak leaves |
| Berserker | Strength II, Resistance, Absorption | Spruce leaves |
| Phantom | Invisibility | Spruce leaves |
| Tide | Water Breathing, Conduit Power | Birch leaves |
| Mining | Haste II, Luck | Birch leaves |
| Blaze | Fire Resistance (2 min) | Jungle leaves |
| Omen | Bad Omen | Jungle leaves |

Each apple can be upgraded into its **Empowered** version at the crafting table.

<!-- TODO (optional): in-game GIF, e.g. flying with the Ascension Apple -->

## Under the hood

- Item registration via NeoForge `DeferredRegister`, one reusable `MagicAppleItem` class configured per apple
- Flight is tracked per player (UUID → expiry tick) and removed server-side by a tick event
- Custom `MobEffect` for the flight indicator
- Global loot modifier (`AddItemModifier`) with data-driven JSON conditions
- GitHub Actions builds the mod on every push

## Installation

1. Install [NeoForge](https://neoforged.net/) for Minecraft 26.1.2
2. Download the JAR from the [Releases](https://github.com/Draitz/MagicApple-NeoForge/releases) page <!-- TODO: create a release -->
3. Put it in your `mods` folder

## Build from source

Requires Java 25.

```bash
git clone https://github.com/Draitz/MagicApple-NeoForge.git
cd MagicApple-NeoForge
./gradlew build        # JAR in build/libs/
./gradlew runClient    # start a test client
```

## Roadmap

- [ ] Fabric port
- [ ] Release on Modrinth / CurseForge

## License

MIT, see [LICENSE](LICENSE).
