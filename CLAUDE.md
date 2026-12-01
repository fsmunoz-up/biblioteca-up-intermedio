# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Biblioteca UP: Node.js (>=22.13, ESM, zero dependencies) book/loan manager backed by SQLite via the built-in `node:sqlite` module. It is the teaching project for a Claude Code + Git workshop, so the schema is changed through versioned migrations. Code, comments and docs are in Spanish; keep that convention.

## Commands

All npm scripts pass `--disable-warning=ExperimentalWarning` (node:sqlite is experimental); use the npm scripts rather than bare `node`.

- `npm run migrar` — create `datos/biblioteca.db` and apply pending migrations
- `npm start` — list the catalog; `npm run cli -- <comando>` for other CLI commands
- `npm test` — all tests (`test/**/*.test.js`, Node's built-in runner)
- Single file: `npm test -- test/unit/multas.test.js`; single test: `npm test -- --test-name-pattern="texto"`
- `npm run sql -- "SELECT ..."` — read-only query on the dev DB (`--escribir` as first arg to allow writes)
- `npm run db:reiniciar` — DELETES and recreates the dev DB
- `BIBLIOTECA_DB=<ruta>` overrides the dev DB path. CI runs on Node 22 and 24. No linter is configured.

## Architecture

Layers: `src/cli.js` → `src/biblioteca.js` (business rules, e.g. fines: `DIAS_DE_PRESTAMO`, `MULTA_POR_DIA`) → `src/datos/repositorio.js` (all SQL) → `src/datos/conexion.js` (opens SQLite, enables `foreign_keys`). `Biblioteca` receives a repository in its constructor, so tests inject one built on an in-memory DB.

Migrations: SQL files in `migraciones/NNN_descripcion.sql`, read/validated by `src/datos/migraciones.js` (continuous numbering, no duplicates) and applied by `src/datos/migrador.js`. The migrator wraps each file in its own transaction (so migration files must NOT contain `BEGIN`/`COMMIT`), runs `PRAGMA foreign_key_check` before committing, and records number/name/checksum in `schema_migraciones`. It throws if an already-applied migration was edited (checksum) or renumbered.

Rules for migrations (from README): one migration per schema change; never edit a migration already in `main` — add a new one; migrations that change existing data must migrate that data; update the diagram in `docs/modelo.md` in the same branch.

## Tests

- `test/unit/` — no database. `test/integracion/` — each test gets a fresh `:memory:` DB with all migrations applied via `prepararBase()` in `test/integracion/ayuda.js`; never touches the dev DB.
- `test/unit/migraciones.test.js` validates the real `migraciones/` folder, so it fails if a new migration is misnumbered.

## Cómo trabajar

- Cambios de esquema y tareas de más de un archivo: primero modo plan.
- **Prueba primero:** escribe la prueba, muestra que falla y después implementa hasta que pase. Nunca modifiques un test existente solo para que pase.
- No hagas `commit`, `push`, `merge`, `rebase` ni `reset` sin que la persona lo pida.
- Commits en español con Conventional Commits; las migraciones usan `feat(db):` o `fix(db):`.
- Nunca edites una migración que ya existe en `origin/main`; crea una nueva con el siguiente número.
- El acceso a datos es síncrono (`node:sqlite`). Usa consultas parametrizadas (`?`), nunca concatenes valores en SQL.
- Nunca ejecutes `DROP TABLE` ni `DELETE` sin `WHERE` contra la base de desarrollo, ni borres `datos/biblioteca.db`.
- `npm run db:reiniciar` borra la base de desarrollo: solo lo corre la persona, nunca Claude.
- Si un cambio de esquema afecta consultas, muestra el `EXPLAIN QUERY PLAN`.
- Estilo: nombres en español, camelCase en JS y snake_case en SQL, comillas simples, punto y coma, 2 espacios. Los mensajes de error incluyen el dato que falló.

## Misc

- `scripts/crear-issues.sh` publishes workshop issues to the user's GitHub repo (via `gh`).
- The README mentions reference tags `ref-m1`, `ref-m3`, `ref-m4`, `ref-m5` containing workshop reference versions of `CLAUDE.md` and `.claude/`.
