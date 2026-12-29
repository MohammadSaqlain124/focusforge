# FocusForge frontend

The React app for [FocusForge](../README.md), built with Vite.

```bash
npm install
npm run dev
```

It opens on http://localhost:5173 and expects the backend at http://localhost:5000/api. That address is set in `src/services/api.js`.

| Folder | What is in it |
|---|---|
| `src/pages` | Login, Register and Dashboard |
| `src/components` | the session form, timer, history and insight cards |
| `src/context` | sign-in state, shared across the app |
| `src/services` | API calls, all through one Axios instance |
| `src/utils` | browser notifications |
