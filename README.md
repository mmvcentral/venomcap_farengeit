# Captain Venom

## Introduction

**Captain Venom** is a MUGEN character combining the symbiote powers of Venom with the shield and combat style of Captain America. The character features a full moveset including normals, specials, supers, parries, and advanced mechanics such as Zero Counter and Advancing Guard.

**Original creators:** Farengeit, Predator  
**Version date:** October 2014  
**MUGEN version:** 1.0

### Character Storyline

Captain Venom is a conceptual fusion of two Marvel characters: Captain America (Steve Rogers) and Venom (the symbiote-bonded anti-hero). The character wields the iconic shield while possessing the symbiote's enhanced strength, agility, and shapeshifting capabilities. The moveset reflects this hybrid identity—shield-based attacks, symbiote tendrils (web), ground spikes, and a thunderous Level 3 super (Hyper Thor).

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, fight mode, skills, animations, and counter-party analysis |
| [docs/log.md](docs/log.md) | Creator history and feature journals |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Translation table for non-English content (if any) |

---

## File Structure

```
venomcap_farengeit/
├── venomcap_farengeit.def   # Character definition
├── Venomcap.cmd             # Commands and state -1 logic
├── Venomcap.air             # Animation definitions
├── movelist.txt             # Move list reference
├── Coding/
│   ├── System.cns           # Core states, movement, guarding
│   ├── Normal.cns           # Normals, throws
│   ├── Specials.cns         # Special moves (1000, 1100, 1200, 1300, 1400)
│   ├── Helpers.cns          # Helper entities (spikes, web, shield, Jaws)
│   └── Supers.cns           # Super moves (Jaws, Shield Slash, Hyper Thor)
└── docs/
    ├── ARCHITECTURE.md
    ├── log.md
    └── TRANSLATION.md
```

---

## License

**Creative Circle License** — This character is an edition/derivative by the original author(s). Captain Venom (venomcap_farengeit) is a fan-made MUGEN character created by **Farengeit** and **Predator**. It is based on characters and concepts owned by Marvel Comics. This work is intended for non-commercial, personal use within the MUGEN community. Respect the original creators when sharing or modifying this character.
