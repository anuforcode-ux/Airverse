# AirVerse React frontend

## Use with your existing Vite project
1. Stop the frontend dev server with Ctrl+C.
2. Back up your existing `frontend/src` folder.
3. Copy this project's `src` folder into your existing `frontend` folder, replacing the starter `src`.
4. Replace `package.json` and `vite.config.js` with these versions.
5. In the `frontend` terminal run:

```bash
npm install
npm run dev
```

## Build check
```bash
npm run build
```

## Notes
- This is a React + Vite + Tailwind CSS v4 starter.
- 3D hero uses Three.js through React Three Fiber and Drei.
- Motion uses Framer Motion; charts use Recharts.
- All city values are mock/sample values in `src/data.js`, not live CPCB/TNPCB/OpenAQ/WAQI readings.
- The map is a stylized placeholder, not a real geographic map.
- The dashboard's navigation items are visual navigation affordances; detailed secondary pages can be implemented next.
- API integration can later replace the mock data layer with calls to your FastAPI backend.
