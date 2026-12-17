---
name: vue-inertia-tailwind
description: Patterns for building Vue 3 Composition API pages and components with Inertia.js v2, Ziggy routes, and Tailwind CSS in a Laravel Breeze application.
---

# Vue 3, Inertia.js v2 & Tailwind CSS Skill

Use this skill when creating or refactoring pages, layouts, forms, tables, or reusable components under `resources/js/`.

## Project Layout
- `resources/js/Pages/` — Inertia page components matched 1:1 with `Inertia::render('...')`
- `resources/js/Layouts/` — `AuthenticatedLayout.vue`, `GuestLayout.vue`
- `resources/js/Components/` — Reusable Breeze & domain UI primitives (`PrimaryButton`, `Modal`, `TextInput`, `InputError`, etc.)
- `resources/js/Composables/` — Shared Composition API helpers (`useXxx.js`)

## Standard Patterns

1. **Page Template**
   - Use `<script setup>` (JavaScript) with explicit `defineProps`.
   - Wrap authenticated pages in `AuthenticatedLayout` and set `<Head title="..." />`.

2. **Forms with `useForm`**
   - Initialize state with `useForm({ ... })`.
   - Submit using `form.post(route('resource.store'), { preserveScroll: true, onSuccess: () => form.reset() })`.
   - Bind `:disabled="form.processing"` on submit buttons and show field errors via `<InputError :message="form.errors.field" />`.

3. **Navigation, Search & Pagination**
   - Always use Ziggy `route('name', params)` with `<Link>` or `router.get(route(...), filters, { preserveState: true, preserveScroll: true, replace: true, only: ['items'] })`.
   - Debounce search inputs cleanly and clean up timers in `onUnmounted`.

4. **Styling & Verification**
   - Style with Tailwind CSS utility classes and responsive prefixes (`sm:`, `md:`, `lg:`).
   - Run `npm run build` to verify Vite bundling succeeds with zero errors.
