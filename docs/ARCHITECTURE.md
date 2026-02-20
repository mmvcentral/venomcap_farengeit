# System Architecture Analysis

## Character Fight Mode

Captain Venom uses a **standard MUGEN fight mode** with three state types:

| State Type | Physics | Use |
|------------|---------|-----|
| **S** (Standing) | S | Idle, walking, running, ground attacks |
| **C** (Crouching) | C | Crouch attacks, low guard |
| **A** (Air) | N | Jumping, air attacks, air guard |

### Core State Flow

- **State 0**: Standing idle
- **State 10–12**: Crouch transition (stand ↔ crouch)
- **State 20–21**: Walking (fwd/back)
- **State 40–52**: Jump → Air → Landing
- **State 100–106**: Run forward / Hop back
- **State 120–155**: Guarding (stand/crouch/air, hit while guarding)
- **State 700–731**: Dodge, Roll, Power Charge
- **State 750–763**: Zero Counter (parry) → follow-up
- **State 550–570**: Advancing Guard (stand/crouch/air)

---

## Variable System

| Var | Purpose |
|-----|---------|
| var(0) | StateDef / Parry helper disable |
| var(3) | Jump type (0=Normal, 1=Low, 2=Long Low, 3=Long) |
| var(5) | Special cancel check |
| var(6) | Super cancel check |
| var(9) | Counter flag |
| var(10) | Button detect (0=Light, 1=Medium, 2=Heavy) |
| var(13) | Hit count |
| var(15) | Juggle points |
| var(16) | Juggle flag |
| var(17) | Ticks unguardable |
| var(19) | Throw escape |
| var(21) | Super cancel flag |
| var(23) | Super finish type |
| var(25) | Ticks for EX FX |
| var(26) | Ticks unable to walk |
| var(30) | Hit detection |
| var(33–36) | Hit/guard spark, spark position |
| var(58) | Game time |

---

## Skills Architecture

### Special Moves (Specials.cns)

| ID | Name | Input | State(s) | Description |
|----|------|-------|----------|-------------|
| 1000 | 1000 (Kung Fu Palm) | D,DF,F + P | 1000 | Low projectile palm; L/M/S by distance |
| 1030 | 1000 EX | D,DF,F + PP | 1030 | Wall splat; sends foe to 1031→1032→1033→1034 |
| 1100–1120 | 1100 L/M/S | D,DF,F + K | 1100,1110,1120 | Rising uppercut; height by P2BodyDist y |
| 1130 | 1100 EX | D,DF,F + KK | 1130 | Multi-hit EX uppercut |
| 1200–1220 | 1200 L/M/S | D,DB,B + P | 1200,1210,1220 | Shield dash; spawns helper 1250 (projectile shield) |
| 1230 | 1200 EX | D,DB,B + PP | 1230 | Multi-hit EX shield dash |
| 1300 | 1300 (Web) | D,DB,B + K | 1300 | Web helper 1301; grab/cocoon on hit |
| 1310 | 1300 EX | D,DB,B + KK | 1310 | Stronger web |
| 1400–1420 | 1400 L/M/S | D,D + P | 1400,1410,1420 | Ground spike; distance by P2BodyDist x |
| 1430 | 1400 EX | D,D + PP | 1430 | Multi-hit spike |

### Super Moves (Supers.cns)

| ID | Name | Input | Cost | State(s) | Description |
|----|------|-------|------|----------|-------------|
| 3000 | Jaws Lv1 | D,B,D,B + P | 1000 | 3000 | Single Jaws helper 3002 |
| 3050 | Jaws Max Lv2 | D,B,D,B + PP | 2000 | 3050 | Two Jaws helpers 3002, 3003 |
| 3100 | Shield Slash S | D,F,D,F + P | 1000 | 3100 | Shield helper 3110; high slash |
| 3105 | Shield Slash C | D,F,D,F + K | 1000 | 3105 | Shield helper 3110; low slash |
| 3200 | Hyper Thor Lv3 | D,F,D,F + PP | 3000 | 3200→3201 | Thor helper 3210; lightning projectile |

### Normal Moves (Normal.cns)

| Range | Type | States |
|-------|------|--------|
| 200–250 | Stand P/K | 200,210,220,230,240,250 |
| 400–450 | Crouch P/K | 400,410,420,430,440,450 |
| 600–650 | Air P/K | 600,610,620,630,640,650 |
| 800–832 | Throws | 800,801,810,811,812 / 820,821,830,831,832 |

---

## Helper / Animation Counter-Parties

### Helpers

| Helper ID | Name | Spawned By | Role |
|-----------|------|------------|------|
| 10000 | Shield | Statedef -2 | Per-animation shield overlay (Anim+10000) |
| 1250 | Projectile Shield | 1200–1230 | Blocks projectiles during dash |
| 1301 | Web | 1300, 1310 | Web projectile; cocoon on hit |
| 1401 | Spike | 1400–1430 | Ground spike hitbox |
| 3002, 3003 | Jaws | 3000, 3050 | Jaws grab hit |
| 3110 | Shield Slash | 3100, 3105 | Slash hitbox; wall splat |
| 3210 | Thor | 3200 | Lightning drop; projectile 3230 |
| 765 | Parry Detection | Statedef -3 | ReversalDef for parry |
| 580, 590 | Adv Guard Fwd/Back | 550, 560, 570 | Push on Advancing Guard |
| 8100, 8103 | Jump/Dash Dust | Various | Visual FX |
| 8000–8014 | Sparks | HitDef | Hit/guard sparks |
| 8330, 8331 | Power Charge | 730 | Aura and particles |
| 8350 | Zero Counter FX | 750 | Circle + lightning |

### Animation ↔ State Mapping

| Anim | State(s) | Description |
|------|----------|-------------|
| 0, 5 | 0 | Stand, turn |
| 10–12 | 10–12 | Crouch transition |
| 20–21 | 20 | Walk |
| 40–47 | 40, 50, 52 | Jump, air, land |
| 100–106 | 100, 101, 105, 106 | Run, run stop, hop back |
| 120–132 | 120–155 | Guard states |
| 195 | 195 | Taunt |
| 200–250 | 200–250 | Stand normals |
| 400–450 | 400–450 | Crouch normals |
| 600–650 | 600–650 | Air normals |
| 550–570 | 550–570 | Advancing Guard |
| 700–715 | 700, 710, 715 | Dodge, Roll |
| 730–731 | 730–731 | Power Charge |
| 750–763 | 750–763 | Zero Counter, Parry |
| 800–832 | 800–832 | Throws |
| 1000 | 1000, 1030 | 1000 special |
| 1100 | 1100–1130 | 1100 special |
| 1200 | 1200–1230 | 1200 special |
| 1300–1304 | 1300–1305 | Web states |
| 1400 | 1400–1430 | 1400 special |
| 3000 | 3000, 3050 | Jaws |
| 3100–3101 | 3100, 3105 | Shield Slash |
| 3200–3213 | 3200–3205 | Hyper Thor |

---

## Cancel & Combo Logic

- **Special cancel**: var(5) set on normals (200–450) hit/contact; enables specials.
- **Super cancel**: var(6) set on normals and specials (1000–1430) hit; enables supers.
- **Juggle**: var(15) incremented on hit; dampener via fvar(10) for long combos.
- **Counter**: var(9) set when opponent in air; counter FX and bonus damage.
