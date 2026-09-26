# Search and image editor

The claim menu includes an image search and an image size editor. Both are buttons inside `/imgui`. They do not add commands.

## Image search

The search button is configured in `gui.yml`:

```yaml
navigation:
  search:
    enabled: true
    slot: 46
    material: SPYGLASS
```

Behavior:

- Click the spyglass to type a search in chat. The chat message is not broadcast.
- `cancel` or `cancelar` closes the prompt and reopens the menu.
- The filter is case-insensitive. It matches the file name, path, and display name.
- Right-click while a search is active starts another search.
- Left-click while a search is active clears it.
- If nothing matches, the empty slot (22 by default) shows a barrier. The glass filler is not placed in that slot.
- Search uses the same permission as `/imgui` (`yamipa.imgui.use`).

Text keys:

- `messages.search-prompt`
- `messages.search-cancelled`
- `gui.navigation.search.*`
- `gui.search-empty.name`
- `gui.search-empty.lore` (`{query}`)

## Image size editor

The editor button is configured in `gui.yml`. The feature itself is configured in `config.yml`:

```yaml
navigation:
  editor:
    slot: 45
    material: ITEM_FRAME
```

```yaml
editor:
  enabled: true
  permission: yamipa.imgui.editor
  min-width: 1
  max-width: 30
  min-height: 1
  max-height: 30
```

Permission:

- `yamipa.imgui.editor` (default: true).
- Without it, the button is hidden.
- A denied click sends `messages.no-permission`.

Behavior:

- The button opens a 5-row editor.
- The player places a Yamipa image item. The item is identified by Yamipa persistent data (`filename`, `width`, `height`, `flags`), not by material.
- Width and height buttons change the new size. Minimum is 1.
- The effective maximum is the lower of the `editor` limits and the player's Yamipa maximum (`yamipa-max-image-dimension`).
- Apply creates a new item with the same file, flags, amount, and material, and the new size. The image file is not modified.
- Cancel, closing the inventory, or ESC returns the original item.
- Quit, kick, death, and shutdown also return the held item. If the inventory is full, the item is dropped.
- If the resized item cannot be created, the original item is returned.
- While the editor is holding an item, `/imgui` reopens the editor.

Held items are stored in `plugins/YAAY/editor-sessions.yml` until they are returned. This file is not a config file. The auto-reload watcher ignores it.

Text keys:

- `messages.editor-invalid-item`
- `messages.editor-no-image`
- `messages.editor-applied` (`{width}`, `{height}`)
- `messages.editor-apply-failed`
- `messages.editor-dropped`
- `messages.editor-cancelled`
- `gui.navigation.editor.*`
- `gui.editor.*` (`{filename}`, `{current_width}`, `{current_height}`, `{width}`, `{height}`)
