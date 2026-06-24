# sonar-scanner-gradle-agp92-resvalues-repro

Minimal repro for `:app:sonarResolver` failing with AGP `9.2.1` and Sonar Scanner for Gradle `7.3.1.8318`.

## Setup

- Gradle `9.4.1`
- AGP `9.2.1`
- Sonar Scanner for Gradle `7.3.1.8318`
- top-level `buildscript` classpath
- `buildFeatures { resValues = true }`
- `resValue(...)` in `defaultConfig` and `debug`

## Reproduce

Set `ANDROID_HOME` to a valid Android SDK, or create `local.properties` with `sdk.dir=...`, then run:

```bash
./gradlew :app:sonarResolver --stacktrace --no-configuration-cache
```

## Expected

`sonarResolver` completes.

## Actual

`sonarResolver` fails by reading a task-backed AGP provider too early:

```text
Execution failed for task ':app:sonarResolver'.
> Querying the mapped value ... provider(task 'generateDebugResValues' ...) before task ':app:generateDebugResValues' has completed is not supported
```
