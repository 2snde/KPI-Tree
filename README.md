# KPI Tree Builder

**Visual KPI tree builder for sales and ops teams — structure your metrics, model relationships, and track performance over time.**

🔗 **[Live app → kpitree.netlify.app](https://kpitree.netlify.app/)**

---

## What it does

KPI Tree Builder lets you map your metric architecture as an interactive tree. Each node is a KPI. Each relationship between nodes has an operator — multiplication, addition, subtraction, division, or decomposition — so the tree computes upward automatically from your leaf metrics.

Built for revenue teams who think in funnels: you define the math, the tree does the rest.

---

## Features

### Tree structure
- Add KPI nodes with name, value, unit, description, color, and target
- Define the operator between a parent and its children (`×` `+` `−` `÷` `→`)
- Auto-calculation propagates from children to parent based on the selected operator
- Add children, duplicate nodes, and delete branches

### Time navigation
- Switch between **weekly**, **monthly**, and **quarterly** views
- Custom date range picker with apply/clear
- **Snapshot** to freeze a state in time
- **Compare** two snapshots side by side

### Project management
- Create and switch between multiple independent projects
- Project templates to get started faster

### Import / Export
- Export full project state as **JSON**
- Import JSON to restore or share a tree
- Copy export to clipboard in one click

### Navigation
- Pan, zoom, and drag the canvas freely
- Double-click any node to edit inline
- Keyboard shortcut (`Del`) to clear a node

---

## Use cases

- **Revenue model decomposition** — map ARR down to activity-level drivers (calls → demos → proposals → closed-won)
- **Sales quota reverse-engineering** — start from a revenue target, define conversion rates, and surface the required top-of-funnel volume
- **Team OKR tracking** — link KRs to their contributing metrics with explicit operators
- **Pipeline diagnostics** — isolate which stage is the bottleneck in your funnel math

---

## Tech stack

- Vanilla HTML/CSS/JS — zero build step, zero dependencies
- Deployed on Netlify via `netlify.toml`

---

## Local setup

```bash
git clone https://github.com/2snde/KPI-Tree.git
cd KPI-Tree
# open index.html in your browser — no build required
```

---

## Part of the Sales Operating System

This tool is one component of a broader effort to systematize commercial expertise into shareable, reusable infrastructure.

→ [Sales Operating System repo](https://github.com/2snde/sales-operating-system)  
→ [Linktree](https://linktr.ee/stevesenade)
