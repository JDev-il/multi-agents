# Nuxt — Scaffold Instructions

## Scaffold Location

Scaffold directly into `client/` from the repo root:

```bash
npx nuxi@latest init client --no-install --no-gitInit
cd client && npm install
```

## Expected Structure After Scaffold

```
client/
  assets/
  components/
  composables/
  layouts/
  pages/
    index.vue
  plugins/
  public/
  server/
  app.vue
  nuxt.config.ts
  package.json
  tsconfig.json
```

## Update .scaffold/.paths.json

```json
{
  "client": {
    "typesDir": {
      "expected": "client/types",
      "current": "client/types",
      "status": "verified"
    }
  }
}
```

Create `client/types/` — this is where shared types live.

## Routing

The Nuxt starter renders only `<NuxtWelcome />`, and vue-router stays off until a `pages/` directory exists. The UI agent turns routing on during scaffolding:

- Create `pages/index.vue` next to `app.vue` if the scaffold did not (`app/pages/` on the Nuxt 4 layout, root `pages/` on the legacy one).
- Replace `<NuxtWelcome />` in `app.vue` with `<NuxtPage />`, inside `<NuxtLayout>` when layouts are used.
- Link between pages with `<NuxtLink>`.
- A page that needs protection gets a `// TODO(LOGIC): protect - <condition>` comment in its `<script setup>` block. The LOGIC agent writes the route middleware in `middleware/` beside `pages/` and attaches it with `definePageMeta` in that script block, without touching the template.
