# Building from source

The repo has two independent build roots that share `common/`:

- **1.21.x** (root, Gradle 9.5.1, Java 21, Architectury Loom): Minecraft 1.21-1.21.11
- **26.x** (`v26/`, Gradle 9.8.2, Java 25, unobfuscated): Minecraft 26.1-26.4

```powershell
# 1.21.x
./gradlew build

# full 1.21.x matrix (47 jars)
./scripts/local/build-1.21-matrix.ps1 -Clean -ContinueOnError

# 26.x (needs JDK 25)
./v26/gradlew -p v26 build
# full 26.x matrix (20 jars; includes beta loaders)
./scripts/local/build-26-matrix.ps1 -Clean -ContinueOnError
```

Artifacts land in `dist/1.21/<loader>/` and `dist/26/<loader>/` with a `build-report.md/json`.
Use `-DryRun` to validate the matrix without building.
