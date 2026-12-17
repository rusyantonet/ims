---
paths:
  - "resources/js/**/*.vue"
  - "resources/js/**/*.js"
  - "resources/js/**/*.ts"
  - "resources/css/**/*.css"
---

# Frontend Standards: Vue 3, Inertia.js v2 & Tailwind CSS

> Extends [common-coding-style.md](common-coding-style.md) and [vue-coding-style.md](vue-coding-style.md).

## Vue 3 & Project Structure
- Use Vue 3 Composition API with `<script setup>` (JavaScript matching this Breeze scaffold; do not add `lang="ts"` unless TypeScript is explicitly configured).
- Keep reusable UI primitives in `resources/js/Components/`, page layouts in `resources/js/Layouts/`, and Inertia page views in `resources/js/Pages/`.
- Follow PascalCase for component filenames (`PrimaryButton.vue`, `ItemFormModal.vue`) and `useXxx` camelCase for composables in `resources/js/Composables/`.
- Declare explicit `defineProps` and `defineEmits` contracts; avoid mutating props directly.

## Inertia.js v2 & Ziggy Routing
- Use `<Link :href="route('...')">` or `router.visit(route('...'))` for internal navigation — avoid raw `<a>` tags or hardcoded URL strings for app routes.
- Use `useForm({...})` for all form submissions to get built-in `processing`, `errors`, `reset()`, and `isDirty` handling; disable submit buttons while `form.processing` is `true`.
- Use `preserveScroll: true` and partial reloads (`only: ['items']`) for table filters, pagination, search, and modal mutations to minimize payload size.
- Access shared state (authenticated user, flash messages, permissions) via `usePage().props` configured in `App\Http\Middleware\HandleInertiaRequests`.
- Set page titles consistently with Inertia's `<Head title="..." />`.

## Tailwind CSS & Accessibility
- Compose styling with Tailwind utility classes; reuse existing Breeze components (`PrimaryButton`, `SecondaryButton`, `DangerButton`, `TextInput`, `InputLabel`, `InputError`, `Modal`) for visual consistency.
- Ensure forms have associated `<InputLabel for="...">` elements, inline `<InputError :message="form.errors.field" />`, and keyboard-accessible controls.
- Avoid `v-html` on untrusted data; always rely on Vue's default text interpolation (`{{ }}`).
- Verify frontend changes with `npm run build` before finishing.
