# 🔌 Universal Cooking-Bot Controller Board

**Status: 💡 idea and planning stage. Learning KiCad and building this in public.**

One plug-and-play controller PCB that can run **all** of my cooking bots (roti maker and others), so each new machine reuses the same hardware instead of needing a fresh board.

---

## Why

Every cooking bot needs a similar set of things: motor drivers, sensor inputs, a display or connectivity, and safe power handling. Designing a new board per machine repeats the same work. The goal is one reusable board plus a small firmware layer per machine.

## Draft design goals

These are goals to validate, not final specs.

- **Plug-and-play:** connect a machine's motors and sensors with connectors, no board changes
- **One hardware, many machines:** the machine-specific logic lives in firmware
- **Safety first:** sensible protection and clear fault behavior
- **Open and documented:** schematics, layout and notes kept in this repo

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| 1 | List the I/O needs of every cooking bot (motors, sensors, display, comms) | ⬜ to do |
| 2 | Block diagram and key decisions (MCU, drivers, power, connectors) | ⬜ to do |
| 3 | Schematic in KiCad | ⬜ to do |
| 4 | PCB layout and design-rule checks | ⬜ to do |
| 5 | Prototype, bring-up and testing | ⬜ to do |
| 6 | Reusable firmware layer for each machine | ⬜ to do |

## Open questions

- Which MCU best covers every bot's I/O needs?
- How many motor channels and what current range should the board support?
- How should connectors be arranged so mistakes are hard to make?
- Which protections are needed on the power and motor lines?

## Planned repo layout

```text
hardware/    KiCad project (schematic, layout, libraries)
firmware/    board support code and per-machine configs
docs/        requirements, block diagram, notes
```

## Log

I'll note progress and lessons learned here as the project moves.
