---
name: laravel-mysql-backend
description: Patterns and workflows for building and testing Laravel 13 backends with MySQL 8, Eloquent ORM, Inertia responses, FormRequests, Actions/Services, and Pest v4.
---

# Laravel 13 & MySQL Backend Skill

Use this skill when designing migrations, models, controllers, FormRequests, Actions/Services, Policies, or Pest feature tests in this project.

## Core Workflow

1. **Schema & Migration (MySQL 8 / InnoDB)**
   - Generate migrations via `php artisan make:migration create_<plural>_table`.
   - Use `foreignId(...)->constrained()->cascadeOnDelete()` or `restrictOnDelete()` explicitly.
   - Index all foreign keys, unique business keys (SKU, code, email), and composite filter/sort columns.
   - Use `decimal(15, 2)` for currency/measurements and `unsignedBigInteger` / `unsignedInteger` for non-negative quantities.
   - Ensure `down()` cleanly reverses `up()`.

2. **Model & Query Discipline**
   - Define explicit `$fillable`, `casts()`, typed relationship methods (`BelongsTo`, `HasMany`, etc.), and reusable query scopes (`#[Scope]` or `scopeXxx`).
   - Eager load required relations with `with()` to avoid N+1 queries.
   - Use `DB::transaction()` and `lockForUpdate()` for concurrent stock/inventory or financial updates.

3. **Validation, Authorization & Thin Controllers**
   - Put input validation in `App\Http\Requests\*Request` classes.
   - Authorize actions via Policies (`Gate::authorize('update', $model)`).
   - Keep business workflows in `App\Actions\*` or `App\Services\*`.
   - Return `Inertia::render('Module/Page', [...])` for GET pages and `to_route('...')->with('success', '...')` for POST/PUT/DELETE mutations (Post/Redirect/Get).

4. **Verification (Pest v4 & Pint)**
   - Write Pest tests in `tests/Feature/` using `RefreshDatabase`, factories, and `assertInertia(...)`.
   - Format code with `./vendor/bin/pint`.
   - Verify tests with `php artisan test`.
