<div align="center">

<img src="assets/branding/app-icon.webp" alt="Whistle Panic! icon" width="110" />

# Whistle Panic!

**A fast timing game in a busy kitchen: serve each pressure cooker on the right whistle before a lid blows.**

**Mobile · Coming soon**<br/>
Flutter · Flame · Dart · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Flame](https://img.shields.io/badge/Flame-game%20engine-FF6F00)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/whistle-panic-home.webp" width="230" alt="Home screen with a pressure cooker and start button" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/whistle-panic-level-map.webp" width="230" alt="Level map with completed and locked levels" />
<br/><sub>Renders of the app's own screens with sample data.</sub>

</div>

---

## Coming Soon

Whistle Panic! is coming soon.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Whistle Panic](https://futurewatch.co/contact?type=product&ref=whistle-panic) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | An arcade timing game |
| **Availability** | Coming soon |
| **Modes** | Level campaign with star ratings, and endless |
| **Languages** | 15 in the store draft |
| **Tests** | 164 Dart test files |

## Product Showcase

Screenshots are renders of the app's own screens with sample data.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/whistle-panic-home.webp" width="200" alt="Home screen with a pressure cooker and start button"/><br/><sub><b>Home</b><br/>Start a shift</sub></td>
    <td align="center"><img src="assets/screenshots/whistle-panic-level-map.webp" width="200" alt="Level map with completed and locked levels"/><br/><sub><b>Level map</b><br/>Campaign progress</sub></td>
    <td align="center"><img src="assets/screenshots/whistle-panic-kitchen.webp" width="200" alt="Kitchen screen with unlockable cooker designs"/><br/><sub><b>Kitchen</b><br/>Cooker skins</sub></td>
    <td align="center"><img src="assets/screenshots/whistle-panic-result.webp" width="200" alt="Level result with three stars"/><br/><sub><b>Level complete</b><br/>Stars and score</sub></td>
  </tr>
</table>

## Key Features

- **Timing play.** Tap a cooker in the green zone to serve the dish.
- **Pressure.** Several cookers build steam on their own schedules.
- **Progression.** Chef ranks unlock cooker skins and kitchen themes.
- **Offline.** Playable without a connection, with optional sign-in backup.

## Engineering Highlights

### Timing rules as pure logic
- **Problem:** a timing game is only fair if the rules are exact and repeatable.
- **Approach:** cooker state, readings, difficulty, spawning and scoring are plain Dart, separate from the Flame rendering.
- **Outcome:** rules are unit tested without a running game.

### Screens verified by rendered references
- **Problem:** a game with many screens and languages breaks layouts easily.
- **Approach:** golden tests render key screens and compare them with stored references.
- **Outcome:** visual regressions show up in the test run.

### Tuning without shipping
- **Problem:** difficulty often needs adjustment after people play.
- **Approach:** game tuning is kept in one place and remote configuration is wired in.
- **Outcome:** balance can be changed without restructuring the game.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Whistle Panic! system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Home"]
        N0_1["Level map"]
        N0_2["Kitchen"]
        N0_3["Results"]
    end
    subgraph L1["Game"]
        N1_0["Flame game"]
        N1_1["Progression"]
    end
    subgraph L2["Logic"]
        N2_0["Cooker state"]
        N2_1["Difficulty"]
        N2_2["Scoring"]
    end
    subgraph L3["Services"]
        N3_0["Firebase"]
        N3_1["Billing"]
        N3_2["Haptics"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| Game | Flame |
| State | Riverpod |
| Services | Firebase including Remote Config, in-app purchase, vibration |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for an application that is coming soon. Its source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
