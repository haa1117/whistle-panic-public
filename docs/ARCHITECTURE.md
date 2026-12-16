# Architecture

A Flame game driven by pure game logic, inside a Flutter app.

![System overview](../assets/diagrams/system-overview.svg)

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

## Layers

| Layer | Parts |
|---|---|
| Screens | Home, Level map, Kitchen, Results |
| Game | Flame game, Progression |
| Logic | Cooker state, Difficulty, Scoring |
| Services | Firebase, Billing, Haptics |

## Main flow

1. A shift starts and cookers begin to build steam.
2. The player taps each cooker on the right whistle.
3. Scores, combos and lives update.
4. Results feed ranks and unlocks.

The labels here are conceptual. They do not reproduce production identifiers.
