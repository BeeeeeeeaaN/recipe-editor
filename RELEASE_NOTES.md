# Recipe Editor 1.7.6

Release for Minecraft Java Edition 1.21.1, NeoForge and Java 21.

## Changes

- First public release.
- Recovery checkpoints are recorded before changes, and affected recipe IDs are protected if restoration cannot be verified.
- An applied recipe change is reported separately from a history write failure, and Undo is blocked across the missing history for the affected recipes.
- Text fixes in English and Korean: search hint, untranslated error message, batch confirmation, number order and Korean particles, wrapping of the empty datapack list notice, and a shorter English hint on the disable screen.
- Editor help wrapping adjusted; Create's Mysterious Conversion label is used.

## Known limitations

- In English, the batch confirmation says "1 recipes" when one recipe is selected.
- Two messages (history confirm-to and ingredient overlap warning) were checked statically but not seen in-game.
- Recovery after forced termination, power loss, or device failure has not been tested.

## Testing

97 of 97 automated development-server checks passed with Create 6.0.10. Tested in-game on a PC: confirmation dialogs, error messages, profiles, undo, values kept after a restart, and the disable-screen hint in English and Korean. All 477 language keys are present in both English and Korean.

## File

`recipeeditor-1.7.6.jar`

SHA-256: `f6309fd8d52a29b292b1537f91111d8fdd12af9fe41acd5e105f7f8bb17cfe42`

Required: None. Optional: Create for its recipe types (tested with 6.0.10). JEI 19.x on the client for drag-and-drop.

[Recipe Editor GUI on CurseForge](https://www.curseforge.com/minecraft/mc-mods/recipe-editor-gui)

## 한국어

- 첫 공개 출시입니다.
- 변경 전에 복구 지점을 남기고, 복구를 확인할 수 없으면 해당 레시피를 보호합니다.
- 이력 저장 실패를 따로 알리고 빠진 이력을 넘는 되돌리기를 막습니다.
- 영어·한국어 문구를 다듬었습니다(검색 안내, 미번역 오류 문구, 일괄 확인, 조사 등).
