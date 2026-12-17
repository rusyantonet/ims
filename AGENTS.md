# Project Guidelines (`ims`)

## Tech Stack
- **Backend:** PHP 8.4+, Laravel 13, Eloquent ORM, Laravel Breeze, Sanctum, Ziggy
- **Frontend:** Vue 3 (Composition API, `<script setup>`), Inertia.js v2, Tailwind CSS, Vite
- **Database:** MySQL 8 (InnoDB, `utf8mb4_unicode_ci`) — configured via `DB_CONNECTION=mysql` in `.env`
- **Testing & Quality:** Pest v4 (`pestphp/pest`, `pestphp/pest-plugin-laravel`), Laravel Pint

## Key Directories
- `app/Http/Controllers/` — Thin RESTful web controllers returning `Inertia::render(...)` or redirects
- `app/Http/Requests/` — Dedicated `FormRequest` validation & authorization classes
- `app/Actions/` & `app/Services/` — Domain logic and transactional workflows
- `app/Models/` & `app/Policies/` — Eloquent models (`$fillable`, `casts()`, relations) and authorization policies
- `database/migrations/`, `database/factories/`, `database/seeders/` — MySQL-compatible schema and test data
- `resources/js/Pages/` — Inertia page components
- `resources/js/Layouts/` — `AuthenticatedLayout.vue`, `GuestLayout.vue`
- `resources/js/Components/` — Reusable Breeze & custom UI primitives
- `tests/Feature/` & `tests/Unit/` — Pest test suite

## Common Commands
- **Run dev servers:** `composer run dev` (or `php artisan serve` + `npm run dev`)
- **Build frontend assets:** `npm run build`
- **Run Pest test suite:** `php artisan test`
- **Format PHP code (Pint):** `./vendor/bin/pint` (check only: `./vendor/bin/pint --test`)
- **Run migrations:** `php artisan migrate`

## Agent Customizations (`.agents/`)
- **Stack Rules:**
  - `.agents/rules/backend-laravel-mysql.md` — Laravel 13, Eloquent, MySQL 8, Pest v4
  - `.agents/rules/frontend-vue-inertia-tailwind.md` — Vue 3, Inertia.js v2, Ziggy, Tailwind CSS
  - `.agents/rules/common-*.md`, `php-*.md`, `vue-*.md`, `web-*.md`
- **Stack Skills:**
  - `.agents/skills/laravel-mysql-backend/SKILL.md`
  - `.agents/skills/vue-inertia-tailwind/SKILL.md`
  - Core ECC skills: `tdd-workflow`, `verification-loop`, `e2e-testing`, `git-workflow`, `continuous-learning-v2`
- **Specialized Subagents:**
  - `php-reviewer`, `vue-reviewer`, `database-reviewer` (MySQL 8 / InnoDB), `security-reviewer`, `architect`, `planner`, `tdd-guide`, `build-error-resolver`

## Verification Before Finishing Any Change
1. Format PHP with `./vendor/bin/pint --test`
2. Run backend tests with `php artisan test`
3. Verify frontend production build with `npm run build`
4. Ensure no secrets or `.env` changes are staged in Git
