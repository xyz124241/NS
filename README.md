# NeptunSystems – Maven Build

## Build
Requires Java 21 and Maven 3.9+.

```bash
mvn clean package
```

GitHub Actions runs the same command and uploads all plugin JARs as one workflow artifact.

## Included source modules
- NeptunSimpleVerse (from the supplied SimpleVerse0 source)
- NeptunCore
- NeptunWorlds
- NeptunGuard (own renamed build of the supplied NeptunRules source)
- NeptunCrates (existing supplied source)
- NeptunChat
- NeptunAccess
- NeptunClans
- NeptunPets
- NeptuneMessages
- NeptuneCommandWhitelist
- NeptunTab (new original MiniMessage implementation; per-world header/footer)

## Important
This is a Maven multi-module build. It produces separate Paper plugin JARs in one GitHub Actions artifact, not one single Paper plugin JAR. Paper plugins have their own `plugin.yml` entry point; merging multiple `JavaPlugin` entry points into one JAR requires a deliberate refactor of their lifecycle and command registration. No third-party JARs or decompiled third-party sources are included.

`NeptunGuard` is based on the user's own `NeptunRules` source, renamed as a separate plugin. `NeptunTab` is new source code; the old TAB configuration is not executable Java source and must be translated into NeptunTab's config format.
