# Changelog

## Unreleased

- **Sidebar:** Priority now sits at the top, above Next, in an outlined box.
- **Docs:** the sidebar and internals docs now say that tabs can't be dragged onto a custom sidebar (cmux#76105), and give the menu commands to use instead.
- **Switcher:** the tab you are on now moves to the top of the list when you change workspace through the sidebar or a shortcut. The helper read the tree's `here` flag, which marks the caller's own terminal and is never set for a process outside cmux, so only Cmd+G switches and in-workspace tab changes counted. It now reads the tree's top-level `active.surface_id`.

## 0.1.0, 2026-11-23

First public release, tested on cmux 0.65.2 with Claude Code.

- **Switcher:** Cmd+G shows the last eight tabs you used, with a coloured bar and workspace tag for each. Hold Cmd and tap G to cycle, release to switch. Switches take about 5–40 ms with the saved socket password and about 150 ms without it.
- **Demo mode:** `CmuxSwitcher --demo` steps down the list over invented tabs and reads none of yours. The README GIF is a recording of it.
- **Sidebar:** the Inbox sidebar (Next, Your turn, Running, Parked 24h+, Priority, then the workspace list with colour bars).
- **Notification hook:** rewrites banners to lead with the workspace and the action, using cmux's own agent categories. 13 tests.
- **Example config:** a small `cmux.json` with the settings that helped.
