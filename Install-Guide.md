## Install
1. [Download latest nightly release](https://github.com/GooseMod/OpenAsar/releases/download/nightly/app.asar)
2. Find your `app.asar`, it should be `<where the Discord exe is>/resources/app.asar`. Rough (version and naming isn't exact) paths for OSs:
 - Windows: `%localappdata%\Discord\app-1.0.9012\resources\app.asar`
 - Linux: depends on how you installed, find your binary path and then `/resources/app.asar`
 - Mac: `/Applications/Discord.app/Contents/Resources/app.asar`
3. Backup your original `app.asar` (rename to `app.asar.backup` / etc)
4. Move downloaded `app.asar` into the original path `app.asar` (you may need to be root on Linux)
5. Restart Discord via system tray (you can check your version info in settings to see if OpenAsar is installed)

### Notices
- On Linux **you must have `unzip` installed** (via package manager). You likely do already but ensure if you're having issues with updates / etc as that would cause it.
- If you have a `app.asar.orig` or `_app.asar` file, replace and rename that (same name) instead of `app.asar`. Your mod has renamed it.

<!-- **If using Linux it is highly recommended to disable write protection** (needing root to overwrite files) for your Discord install if you have it enabled. It is not much of a security deficit as Windows has no write protection as well. This enables updating the asar and potentially host updating further on. -->

## Uninstall
1. Find your `app.asar` (see above)
2. Replace `app.asar` with `app.asar.backup` **if it is over 1MB**, else download the original from https://asar.goose.icu/asar/latest