---
paths:
  - "app/**/*.php"
  - "routes/**/*.php"
  - "database/**/*.php"
  - "tests/**/*.php"
  - "config/**/*.php"
---

# Backend Standards: Laravel 13 & MySQL

> Extends [common-coding-style.md](common-coding-style.md), [php-coding-style.md](php-coding-style.md), and [common-security.md](common-security.md).

## Architecture & Layering
- Keep controllers thin and RESTful (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`).
- Move all request input validation into dedicated `App\Http\Requests\*Request` classes and always use `$request->validated()`.
- Move non-trivial business logic and multi-model mutations into dedicated `App\Actions\` or `App\Services\` classes.
- Enforce authorization using Laravel Policies (`Gate::authorize` / `$this->authorize`) or middleware — never skip ownership/role checks.
- Return `Inertia::render('Page/Name', [...])` from web controllers and pass only the minimal, explicitly selected props (avoid leaking sensitive model attributes or whole unguarded collections).

## Eloquent & MySQL 8 Best Practices
- Target **MySQL (`InnoDB`, `utf8mb4_unicode_ci`)** for all migrations and queries. Do not rely on SQLite-only or PostgreSQL-only SQL features.
- Always define explicit `$fillable` (never `$guarded = []`) and `casts()` method on Eloquent models.
- Prevent N+1 queries using `with()`, `load()`, `withCount()`, and consider `Model::preventLazyLoading(! app()->isProduction())` in `AppServiceProvider`.
- Add indexes on foreign keys, frequently filtered/sorted columns, and composite indexes ordered by equality columns before range/sort columns.
- Use `decimal(15, 2)` (or integer minor units) for monetary/quantity-precision columns — never `float` or `double`.
- Wrap multi-table write operations in `DB::transaction()` and use `lockForUpdate()` when preventing stock/inventory race conditions.
- Never interpolate user input into `DB::raw()`, `whereRaw()`, or `orderByRaw()` — always use bindings or allowlisted column maps.

## Testing & Quality (Pest v4 & Pint)
- Write Pest tests in `tests/Feature/` for every endpoint, authorization rule, validation failure, and happy path using `RefreshDatabase` and model factories.
- Test Inertia responses with `assertInertia(fn (Assert $page) => $page->component('...')->has('...'))`.
- Run `./vendor/bin/pint --test` and `php artisan test` before concluding backend changes.
