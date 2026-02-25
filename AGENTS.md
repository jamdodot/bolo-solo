# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
Bolo is a Java blogging system (fork of Solo). Tech stack: Java 8+ / Maven / Latke framework / Jetty / H2 or MySQL / FreeMarker templates. Frontend build uses Node.js + Gulp (SCSS/JS minification).

### Database
The dev config (`src/main/resources/local.properties`) is set to use **H2 embedded database** (no MySQL required). Data is stored at `~/solo_h2/db`. To reset the blog, delete `~/solo_h2/` and restart. The test resources already use H2 by default.

### Running the application
- **Dev server:** `mvn jetty:run -DskipTests` — starts on port 8080
- On first launch, visit `http://localhost:8080/` to initialize the blog (set admin username/password)
- Admin panel: `http://localhost:8080/start` (login page) → `http://localhost:8080/admin-index.do#main`

### Build & test commands
- **Compile:** `mvn compile`
- **Test:** `mvn test` (no test classes currently exist; tests use H2 via `src/test/resources/local.properties`)
- **Package:** `mvn package -DskipTests`
- **Frontend build:** `npx gulp` (requires `node_modules`; run from repo root)

### Gotchas
- `npm install` hangs when run directly inside `/workspace`. Workaround: install in `/tmp`, then copy `node_modules` and `package-lock.json` back. See update script.
- The SCSS build (`gulp`) warns about missing `vditor/src/assets/scss/index` — this is expected because vditor ships LESS instead of SCSS. The CSS files are pre-built and committed, so this does not affect the app.
- The project targets Java 8 source/target but compiles fine on JDK 21 with deprecation warnings.
- Maven uses Aliyun mirror in the `dev` profile. The `aliyun` repo uses HTTP which triggers a `maven-default-http-blocker` warning for metadata — this is harmless.
- `runtimeMode` in `latke.properties` is set to `DEVELOPMENT` for dev. Switch to `PRODUCTION` for deployment.
