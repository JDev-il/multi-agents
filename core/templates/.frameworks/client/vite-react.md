# Vite + React — Scaffold Instructions

## Scaffold Location

Scaffold directly into `client/` from the repo root:

```bash
npm create vite@latest client -- --template react-ts
cd client && npm install
```

## Expected Structure After Scaffold

```
client/
  src/
    assets/
    App.tsx
    App.css
    main.tsx
    index.css
    vite-env.d.ts
  public/
  index.html
  package.json
  tsconfig.json
  tsconfig.node.json
  vite.config.ts
```

## Update .scaffold/.paths.json

```json
{
  "client": {
    "typesDir": {
      "expected": "client/src/types",
      "current": "client/src/types",
      "status": "verified"
    }
  }
}
```

Create `client/src/types/` — this is where shared types live.

## Routing

Vite + React ships without a router, so the UI agent adds one during scaffolding. Without it, delivered pages exist but nothing links to them.

Use React Router in data mode, with the route table in a plain `.ts` file. Guards attach to route objects there, so guard wiring stays in a file the LOGIC agent may edit (LOGIC never edits `.tsx`/`.jsx`).

```bash
cd client && npm install react-router
```

React Router v7+ needs Node 20+ and React 18+. Import from `react-router`, not `react-router-dom`.

- `src/routes/paths.ts` - every route path as a constant. Components and navigation items import from here.
- `src/routes/index.ts` - the route table, built with `createBrowserRouter`. Plain TypeScript, no JSX. Keep the project's named page exports and map them in the route `lazy` function, for example `lazy: async () => ({ Component: (await import('../pages/HomePage')).HomePage })`.
- `src/App.tsx` - reuse the template file as the root layout: shared shell and navigation plus `<Outlet />`. It is the `Component` of the root route.
- Navigation items are real links (`<NavLink to={paths.x}>`), and their active state comes from the current location, never from a prop.
- `src/main.tsx` - render `<RouterProvider router={router} />`, importing `RouterProvider` from `react-router/dom` and `createBrowserRouter` from `react-router`.
- A route that needs protection gets a `// TODO(LOGIC): protect - <condition>` comment above its entry in `src/routes/index.ts`. The LOGIC agent implements the guard and attaches it there as a route `loader` that redirects. UI writes no guard logic.
