# Alert Terminal & Architecture

```text
                 ┌─────────────────────────────────────────┐
                 │         GitHub Gist (Database)          │
                 │  (Contains full alerts JSON + history)  │
                 └────────────────────┬────────────────────┘
                                      │
                     ┌────────────────┴────────────────┐
                     ▼                                 ▼
   ┌─────────────────────────────────────┐   ┌─────────────────────────────────────┐
   │     Android Tablet (Engine Core)    │   │     Web Dashboard (GitHub Pages)    │
   │ • Checks TradingView DOM 24/7       │   │ • Accessible anywhere on Phone/PC   │
   │ • Evaluates prices vs Gist targets  │   │ • Full CRUD: Add, Edit, Delete      │
   │ • Fires Telegram + Audio alerts     │   │ • Web Audio API chime on trigger    │
   │ • Writes status/timestamps back     │   │ • Real-time Gist syncing            │
   └─────────────────────────────────────>   └─────────────────────────────────────┘
