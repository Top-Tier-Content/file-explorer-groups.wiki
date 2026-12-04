# Manual sort

Turn on **Manual sort** in the plugin settings to put your groups in your own order.

## Move a group

1. Point to a group's banner. The cursor shows a hand.
2. Drag the banner over another group's banner. What happens depends on where you point:
   - **Top quarter of the banner:** a line shows above that group. The group you drag goes **before** it.
   - **Middle of the banner:** the banner is highlighted. The group you drag goes **into** it, as a subfolder.
   - **Bottom quarter of the banner:** a line shows below that group. The group you drag goes **after** it.
   - **Below the last group:** the group goes to the end.
3. Release the mouse button.

A new order is saved at once.

## Dropping on folders inside a group

Over the folders inside a group, dragging works as usual in Obsidian. Drop the group on any folder to move it into that folder.

## Moving files and other folders

Dragging any file, or any folder that is not a group, works as usual. It moves the item.

## New and renamed groups

- A new group goes to the **end** of the order.
- A renamed group keeps its place.
- A deleted group is removed from the order.

## Where the order is stored

The order is stored in the plugin's `data.json` file, in `.obsidian/plugins/file-explorer-groups/`. It is a list of group names. Your folders are not renamed, and nothing is added to your notes.

## How it works

Obsidian has no public way for a plugin to change the File explorer's order. The plugin hooks into the File explorer's internal sort function. While Manual sort is on, the hook puts the groups in your order. While Manual sort is off, it leaves the order unchanged. The hook is removed when you disable the plugin. A future Obsidian update could change this internal function. If that happens, Manual sort may stop working. Your files are not affected.
