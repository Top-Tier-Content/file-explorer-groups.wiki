# Troubleshooting

## The banners do not show

- Check that **File Explorer Groups** is turned on in **Settings → Community plugins**.
- Banners show only for folders **directly in the vault root**. Folders deeper in the tree look normal.
- A community theme or CSS snippet may override the style. Switch to the default theme to test.

## A group will not collapse

**Collapsible groups** is off. Turn it on in the plugin settings.

## Dragging a group moved it into another folder

There are two possible causes:

- **Manual sort** was off. With Manual sort off, dragging works as in normal Obsidian and moves folders. To reorder groups by dragging, turn on **Manual sort**.
- **Manual sort** was on, and you dropped the group on the **middle** of another banner (the banner was highlighted). That moves the group into the other group. To reorder instead, drop on the **top or bottom edge** of a banner, where a line shows. See [[Manual sort]].

To undo, drag the folder back to the vault root.

## Manual order stopped working after an Obsidian update

Manual sort uses an internal part of Obsidian. An update may have changed it. Turn **Manual sort** off and on again. If it still does not work, turn **Manual sort** off. Your files are not affected.

## Order looks wrong with another sorting plugin

Two plugins are changing the sort order. Turn off **Manual sort** or the other plugin. See [[Compatibility]].

## Support

File Explorer Groups is provided **as is**, without warranty or support. Bug reports, feature requests, and questions are not accepted.
