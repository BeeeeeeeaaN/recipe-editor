# Changelog

## 1.7.6 (2026-12-13)

- First public release.
- Recovery checkpoints are recorded before changes, and affected recipe IDs are protected if restoration cannot be verified.
- An applied recipe change is reported separately from a history write failure, and Undo is blocked across the missing history for the affected recipes.
- Text fixes in English and Korean: search hint, untranslated error message, batch confirmation, number order and Korean particles, wrapping of the empty datapack list notice, and a shorter English hint on the disable screen.
- Editor help wrapping adjusted; Create's Mysterious Conversion label is used.
