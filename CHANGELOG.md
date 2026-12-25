# Changelog

## 1.8.0 (2026-12-26)

- Added: KubeJS export. The KubeJS button on the Datapacks & profiles screen saves all current edits (added, changed and disabled recipes) as one server script, `config/recipeeditor/exports/recipeeditor-kubejs-<time>.js`.
- To use the script, copy it into `kubejs/server_scripts` and run `/reload`. KubeJS is not needed to export, and it is not a dependency.
- Edits that cannot be moved to KubeJS are listed with the reason, on the result screen and at the top of the file.

## 1.7.6 (2026-12-13)

- First public release.
- Recovery checkpoints are recorded before changes, and affected recipe IDs are protected if restoration cannot be verified.
- An applied recipe change is reported separately from a history write failure, and Undo is blocked across the missing history for the affected recipes.
- Text fixes in English and Korean: search hint, untranslated error message, batch confirmation, number order and Korean particles, wrapping of the empty datapack list notice, and a shorter English hint on the disable screen.
- Editor help wrapping adjusted; Create's Mysterious Conversion label is used.
