# Tropa de Elite 🎖️

Visual Agent Canvas Builder — create, organize, and manage AI agent teams using a drag-and-drop canvas interface.

## Features

- **Visual Canvas** — Figma-like infinite canvas with zoom/pan, dot grid background
- **Agent Nodes** — Draggable cards with emoji avatars, role titles, status indicators
- **Hierarchy Lines** — Curved SVG connections showing reporting structure
- **Side Panel** — Full agent editor (name, role, prompt, autonomy, schedule, etc.)
- **Save/Load** — localStorage persistence + JSON import/export
- **Default Template** — Pre-populated C-suite agent team

## Usage

Open `index.html` in any modern browser. No build step, no dependencies.

### Controls
- **Pan** — Click and drag on empty canvas area
- **Zoom** — Mouse wheel / pinch / toolbar buttons
- **Add Agent** — Click "+ Add Agent" in toolbar
- **Edit Agent** — Click any agent node to open side panel
- **Move Agent** — Drag any agent node
- **Connect** — Set "Reports To" in side panel to create hierarchy lines
- **Save** — Auto-saves to localStorage; click Save to also download JSON
- **Load** — Upload a previously exported JSON file
- **Export** — Download current config as `tropa-config.json`

### JSON Format

```json
{
  "name": "Tropa de Elite",
  "version": 1,
  "agents": [
    {
      "id": "ceo",
      "name": "CEO Agent",
      "emoji": "👔",
      "role": "Chief Executive Officer",
      "description": "...",
      "prompt": "...",
      "autonomy": "full",
      "reportsTo": null,
      "schedule": "Daily 6:00 AM",
      "status": "active",
      "position": { "x": 500, "y": 80 }
    }
  ]
}
```

## Design

Dark theme (#0f0f1a / #1a1a2e) with indigo accent (#6366f1). Built to feel like a real product for design-minded teams.

---

*Part of the Clawdbot ecosystem.*
