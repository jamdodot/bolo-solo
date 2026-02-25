# Bolo (菠萝博客) - Agent Instructions

## Cursor Cloud specific instructions

### Overview
Bolo is a Java 8 blogging platform (forked from Solo). It uses Maven for backend builds, and Yarn + Gulp for frontend asset compilation (SCSS/JS). The app runs on an embedded Jetty server on port 8080.

### System Prerequisites
- **Java 8** (`openjdk-8-jdk`): must be installed and `JAVA_HOME` set to `/usr/lib/jvm/java-8-openjdk-amd64`. The system default may be Java 21; Java 8 is required for compilation and runtime.
- **Maven 3.x**: installed via `apt-get install maven`.
- **Node.js + Yarn**: used for frontend assets. Run `yarn config set strict-ssl false` before `yarn install` (SSL cert issues in cloud env).

### Database
The project defaults to MySQL in `src/main/resources/local.properties`. For local/cloud dev, switch to H2 (embedded, zero-config) by uncommenting the H2 block and commenting the MySQL block. No external database service needed with H2.

### Build & Run
1. **Frontend assets**: `yarn install && npx gulp` (compiles SCSS, minifies JS)
2. **Java build**: `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn package -DskipTests`
3. **Run the app**: `cd target/bolo && JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 java -cp "WEB-INF/lib/*:WEB-INF/classes" org.b3log.solo.Starter`
4. The blog is served at `http://localhost:8080`. On first run, it shows an initialization page to set admin credentials.

### Testing
- `mvn test` runs TestNG tests. Currently the project has no test source files, so `mvn test` passes trivially.
- There is no lint tooling configured (no ESLint, Checkstyle, etc.).

### Gotchas
- `latke.properties`: set `runtimeMode=DEVELOPMENT` for dev (default is `PRODUCTION`).
- The `pom.xml` dev profile uses Aliyun Maven mirrors which can be slow outside China; Maven Central is the fallback.
- The Gulp build emits a deprecation warning about `fs.Stats` on newer Node.js versions — this is harmless.
- The application downloads a ~9MB KanBanNiang (live2d mascot) asset on first startup.
