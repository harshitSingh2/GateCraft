# GateCraft (Lite) — Script Wars 2026

Interactive fixed-grid digital logic simulator built in pure vanilla HTML, CSS, and JavaScript with SVG wiring, double-buffered tick simulation, SR-Latch / Half Adder / Oscillator presets, and JSON import/export.

## Features
- **Workspace & wiring:** Place, drag, and delete `AND`, `OR`, `NOT`, `XOR`, `Toggle Input`, `Clock Pulse`, and `LED Output` nodes; click an output pin then an input pin to wire, or click a wire to remove it.
- **Feedback-safe tick engine:** Play, Pause, Single-Step, and speed controls using double-buffered `stepSimulation()` so loops like SR-Latch and oscillators run without stack overflow.
- **Save, load & presets:** Built-in SR-Latch, Half Adder, and Clocked Oscillator presets, JSON export/import, Undo/Redo, and `localStorage` auto-save.

## Run Locally
Open `gatecraft.html` in any modern browser (zero external libraries or frameworks, zero console errors).

## README Questions

### 1. Double-buffered SR-Latch ticks & direct-write hazards
In `stepSimulation()`, every gate reads the prior tick's wire values into `nextStates` (`Map`) before `propagateFromGate()` writes the new outputs into `wires`. Overwriting `wires` in place during the same pass lets downstream gates in a feedback loop read freshly computed values out of order, causing order-dependent oscillation or race glitches.

### 2. Deleting a 3-wire gate & avoiding ID collisions on import
`deleteGate()` removes the gate node, filters out every wire whose `fromGateId` or `toGateId` matches, and re-renders the DOM/SVG layer so no dangling wires stay on screen. On JSON import, `generateId()` advances a monotonic counter past the highest numeric suffix found in the imported gates and wires so newly placed nodes never collide.
