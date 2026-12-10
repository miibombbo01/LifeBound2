# Level Up: IRL

A single-player anime-inspired dark fantasy life RPG. Phase 1 includes character creation, avatar selection, a responsive dashboard shell, character stats, and browser-local persistence.

## Requirements
- Node.js 20.9+
- npm

## Run locally
```bash
npm install
npm run dev
```
Open http://localhost:3000.

## Phase 1 behavior
- First visit opens character creation.
- Choose a name and one of the built-in avatar portraits.
- Character data is stored in `localStorage`.
- Dashboard shows character identity and starter attributes.
- Use **Reset character** in the profile menu to return to character creation.

## Project structure
```text
src/
  app/
    globals.css
    layout.tsx
    page.tsx
  components/
    dashboard.tsx
    character-creation.tsx
  lib/
    avatars.ts
  stores/
    character-store.ts
  types/
    character.ts
```

## Roadmap
Phase 2: quest CRUD, quest completion, XP calculation, leveling, and attribute progression.
Phase 3: achievements, adventure log, and progression feedback.
Phase 4: polish, accessibility, testing, and deployment.

## Notes
The initial avatar portraits use remote image URLs as visual placeholders. Replace them with owned/licensed artwork before a public release. Character data currently stays in this browser only; clearing site data will remove it.
