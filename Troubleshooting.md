# Troubleshooting

## `/imgui` does not work

Checklist:

1. Confirm addon jar is present in server `plugins` folder.
2. Confirm Yamipa core plugin is installed and loaded.
3. Confirm startup logs include addon enable message.
4. Confirm player has `yamipa.imgui.use` permission.

## No images appear in GUI

Most common causes:

- Visibility regex filters do not match file paths.
- Files are not allowed by Yamipa path rules.

Default visibility expects:

- `public/...`
- `private/<player>/...`

If your structure differs, update regex in `config.yml`.

## English is configured but messages appear in Spanish

Check these settings:

```yaml
language:
  use-player-locale: false
  fallback-language: en
```

Also note:

- Player may already have a saved language in SQLite.
- Use GUI language button to switch back to English.
- Delete or edit `language-preferences.db` to reset stored preferences.

## Language button does nothing

Possible causes:

- `navigation.language.enabled` is false.
- Locale files are missing or malformed.
- Database init failed (check startup warnings).

## Editor button does not appear

Possible causes:

- Player lacks `yamipa.imgui.editor`.
- `editor.enabled` is false.
- `navigation.editor.slot` points at another button slot.

## Search shows a barrier

This is expected when the filter matches no images. The barrier uses `gui.search-empty` and replaces the glass filler in the empty slot (22 by default).

## Image item was not returned from the editor

The held item is stored in `plugins/YAAY/editor-sessions.yml` until it is returned.

Checklist:

1. Rejoin, or run `/imgui` while the session is still open.
2. Confirm the file still contains the player entry.
3. If the inventory was full, check the ground at the player's location.

## Reload does not apply changes

Checklist:

1. Verify `/imgui reload` permission.
2. Check YAML syntax for changed files.
3. If using auto-reload, verify debounce and watcher settings.
4. Full restart if dependency or jar-level change was made.

## Item lore or name appears inconsistent after pickup

The addon rewrites legacy dropped image item metadata on pickup when needed.

If inconsistency remains:

- Check `display.yml` entry for path.
- Check locale `item.*` templates.
- Check `item.clear-lore` behavior.

## Claims fail even with free inventory slots

- Verify target stack compatibility and available slot capacity.
- Check hourly limit and cooldown messages.
- Check anti-exploit lock behavior under high click rates.

## Build fails

From repository root:

```bat
build-all.bat
```

If failure occurs:

- Build core first and verify `target/YamipaPlugin-*.jar` exists.
- In this checkout, the addon expects the core jar at `../yamipa/target/YamipaPlugin-*.jar`.
- Ensure Maven and Java are installed.
- Re-run with verbose Maven command to inspect dependency resolution.

## Server has no internet

If `libraries:` is used in `plugin.yml`, Paper/Folia tries to download `sqlite-jdbc` from its configured Maven repositories at startup.

What to expect:

1. If the library was already cached on the server, the plugin should load normally.
2. If the library is not cached and the server cannot reach Maven Central or its mirror, startup can fail before the addon is enabled.

Recommended fixes:

1. Pre-warm the server cache by starting once with internet access.
2. Mirror the dependency in an internal repository and point the server to it.
3. Use an offline build profile that shades `sqlite-jdbc` back into the JAR for restricted environments.

## Debug checklist for production server

- Save a copy of current config files.
- Reproduce issue with one player and one test image.
- Check server logs around command execution time.
- Verify permissions and locale preference DB row for affected player.
- Test with clean defaults and then reapply custom changes incrementally.
