### Information for user
One of your installed modules uses an incompatible Harmony version. You need to delete outdated modules that use Harmony version 1.

### Information for developer

Bannerlord has an issue with assembly loader - with uniquely named assemblies it will only load the first one it founds (regardless of the version of assembly). That means that if there is `0Harmony.dll` of version `1.9.0` found in `Modules/AAAA/bin` folder, and `0Harmony.dll` of version `2.0.0` found in `Module/BBB/bin` folder Bannerlord will only load first assembly (versioned `1.9.0`) and will attempt to use that even on modules that should be linked with `2.0.0`, which, obviously, will fail at runtime since Harmony v1 and v2 is not compatible. 