# AGENTS.md

## Cursor Cloud specific instructions

### Overview
FinTrack is a Laravel 12 + Vue 3 (Inertia.js) household budget tracker. Uses SQLite for local dev (database, cache, session, queue). No external services required.

### System dependencies (pre-installed in snapshot)
- PHP 8.4 with extensions: pdo_sqlite, bcmath, zip, xml, mbstring, curl, intl (via `ppa:ondrej/php`)
- Composer 2.x (at `/usr/local/bin/composer`)
- Node.js 22 + npm 10 (pre-installed)
- SQLite 3 (pre-installed)

### Running the app
- **Dev servers**: `composer dev` starts Laravel server, queue worker, and Vite concurrently (uses `concurrently` npm package). Or start individually:
  - `php artisan serve --host=0.0.0.0 --port=8000` (backend)
  - `npm run dev` (Vite frontend HMR)
- **Environment setup**: If `.env` is missing, copy from `.env.example`, then `php artisan key:generate`. Create `database/database.sqlite` if missing, then `php artisan migrate --force`.
- **Seed roles**: `php artisan db:seed --class=RoleSeeder` (seeds Admin and House Member roles, required for registration to work).

### Lint & Test commands
- **PHP lint**: `vendor/bin/pint --test` (check) or `vendor/bin/pint` (fix)
- **JS lint**: `npx eslint .` (check) or `npm run lint` (fix)
- **Prettier**: `npm run format:check` (check) or `npm run format` (fix)
- **Tests**: `./vendor/bin/pest` — uses SQLite `:memory:` database. Note: many feature tests have pre-existing failures due to route name mismatches (tests reference `login.store`, `home`, `profile.edit`, etc. which don't exist in `routes/web.php`). This is a known codebase issue, not an environment problem.

### Gotchas
- The app uses `DB_CONNECTION=sqlite` by default. The SQLite file must exist at `database/database.sqlite` before running migrations.
- `RoleSeeder` must be run after migrations for user registration to work (the registration flow requires roles to exist).
- Frontend assets must be built (`npm run build`) before running Pest tests that render Inertia pages; otherwise tests that check page rendering may behave unexpectedly.
- The `composer dev` script requires `concurrently` (npm package) to be installed.
