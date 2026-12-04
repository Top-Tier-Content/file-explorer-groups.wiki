# Compatibility

## Obsidian versions

File Explorer Groups needs Obsidian **1.8.0** or later. On Obsidian **1.13** and later, its settings also appear in the settings search.

## Desktop and mobile

The plugin is built for desktop (Linux, Windows, and macOS). It can load on mobile, but drag and drop on touch screens has not been tested.

## Plugins that change the File explorer sort order

Do not turn on **Manual sort** while you use another plugin that changes the File explorer's sort order. Two such plugins change the same internal function, and only one of them wins. Examples:

- Custom File Explorer sorting
- Manual Sorting
- Flexplorer

If **Manual sort** is off, File Explorer Groups leaves the sort order unchanged, so these plugins work normally.

## Plugins that decorate the File explorer

Plugins that add icons, colors, or counts to rows usually work. Examples: Iconize, File Explorer Note Count. A plugin that colors folder rows can cover the banner color on top-level folders.

## Folder notes

Plugins such as **Folder notes** open a note when you click a folder. When **Collapsible groups** is off, File Explorer Groups blocks clicks on the banners, so a folder note on a group will not open from a click.
