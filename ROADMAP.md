# Cambium Development Roadmap

This document outlines the current development focus and future plans for Cambium.

## 🚧 Active Development: v0.0.080 "The Industrial Loop"
**Focus:** Establishing the core resource economy, "Hard Choice" mechanics, and the energy loop.

### 1. The Material Registry
Implementation of the intermediate items required for the "Ash Economy."
- [ ] **Item:** `Bio-Composite Paste` (Raw mix of Ash + Clay/Binder).
- [ ] **Item:** `Bio-Polymer` (Refined plastic component for advanced crafting).
- [ ] **Asset:** Retexture `Organic Ash` to resemble carbon residue/powder.

### 2. Solar Digester Logic
Refactoring the machine to support the new "Main Output vs. Byproduct" logic.
- [ ] **Backend:** Update `SolarDigesterRecipe` class.
    - *Input:* Log
    - *Main Output:* Charcoal (100% chance).
    - *Byproduct:* Organic Ash (Variable chance).
- [ ] **Mechanic:** Implement Lens Modifier System.
    - `Clear Lens` (Tier 1): 1.0x Speed, 1.2x Ash Chance.
    - `Focused Lens` (Tier 2): 2.0x Speed, 0.5x Ash Chance (Speed/Fuel focus).
    - `Gamma Lens` (Tier 3): 0.5x Speed, 2.0x Ash Chance (Material/Ash focus).

### 3. New Machine: Carbon Recycler
The bridge between physical fuel and Forge Energy (FE).
- [ ] **Block/TileEntity:** Create `Carbon Recycler`.
- [ ] **Logic:** Consumes solid fuel (Charcoal/Coal) to generate FE.
    - *Design Goal:* Slow generation rate, high efficiency. Encourages battery storage.
- [ ] **UI:** Simple GUI with Fuel Slot, Burn Time, and Energy Buffer.

### 4. Crafting Integration
Connecting the new items to the progression path.
- [ ] **Recipe (Crafting):** `1x Organic Ash` + `1x Clay Ball` = `2x Bio-Composite Paste`.
- [ ] **Recipe (Smelting):** `Bio-Composite Paste` -> `Bio-Polymer`.
- [ ] **Progression Lock:** Update **Solar Digester** (or Lens) recipes to require `Bio-Polymer`, locking this tech behind the loop.

---

## 🔮 Future Milestones

### Phase 2: "Living Logistics"
Moving items and fluids using organic infrastructure.
- **Xylem Transporters (Fluid):** Organic pipes for water/sludge transport.
- **Phloem Transporters (Item):** Organic tubes for solid item transport.
- **Growth Mechanic:** Pipes are not placed; they are "grown" from a source sapling to a target block.

### Phase 3: "Photovoltaic Flora"
Energy generation alternatives that encourage nature preservation.
- **Solar Lotus:** Water-lily generator that requires open sky and water source blocks.
- **Canopy Collector:** A machine placed inside tree leaves that absorbs "tree energy" passively (requires intact leaf blocks).

### Phase 4: "Grafting & Agriculture"
Renewable resource generation without destruction.
- **Grafting Mechanics:** Tool to graft mineral nodes onto vanilla trees.
- **Mineral Fruits:** Trees slowly produce resource nuggets (Gold, Iron) instead of fruit.
- **Verdant Soil:** High-tier soil crafted from Ash to boost growth rates.

### Phase 5: Architectural Aesthetics
Solarpunk-themed building blocks.
- **Smart-Glass:** Electrochromic glass that darkens at night (blocks light/vision) and clears at day.
- **Living Concrete:** Self-repairing building blocks (regains durability when near water/rain).

---

## 🧩 The Gameplay Loop (Concept)

The goal of Cambium is to create a circular Solarpunk economy.

1.  **Generation:** Grow Trees (Converts Solar Energy -> Wood).
2.  **Digestion:** Process Wood in Solar Digester -> Charcoal + Organic Ash.
3.  **Power:** Burn Charcoal in Recycler -> Forge Energy (FE).
4.  **Refinement:** Mix Ash + Clay -> Bio-Polymer.
5.  **Expansion:** Use Bio-Polymer + FE -> Build Advanced Machines.