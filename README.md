![Recipe Editor project banner](docs/branding/RE_README_Banner.png)

# Recipe Editor

Adjust a modpack's recipes from an in-game editor. Create an override, compare it with the original, then apply it and see what changed. History and datapack tools help you review, move, and recover edits.

Unofficial Minecraft mod. Mojang and Microsoft do not approve, endorse, or affiliate with this project.

## Where it helps

A pack maintainer can preview halving the processing time of several recipes with the batch editor, apply the change, and use history to undo that batch if testing reveals a balance problem.

## In-game screenshot

![Searching for a recipe to disable](docs/media/in-game.png)

## Features

- Add, edit, or disable recipes through dedicated forms for supported vanilla and Create types or through a generic JSON editor.
- Compare original and edited recipes side by side. Review history and undo eligible changes.
- Preview batch changes, save or switch profiles, and import or export recipe datapacks.
- Export all edits as a KubeJS server script. KubeJS is not required to export.
- Validate recipe changes on reload. Recovery records protect affected entries when writes or restoration fail, and Undo can block a range that crosses missing history.
- English and Korean interface.

## Getting started

Open the editor with F8 by default. Choose a recipe and review the comparison before applying it. The single-player owner or a server operator with permission level 2 can make changes.

## Requirements

| Component | Requirement |
|---|---|
| Minecraft Java Edition | 1.21.1 |
| Loader | NeoForge 21.1 |
| Java | 21 |
| Required mod | None |
| Optional integration | Create for its recipe types (tested with 6.0.10). JEI 19.x on the client for drag-and-drop. |
| Installation side | Client and server. Single-player needs one client installation. |

Place the JAR and its required dependencies in your instance's `mods` folder and remove older JARs of the same mod ID. For a dedicated server, install the same version on the server and on every joining client. Keep a backup before upgrading an existing world.

## FAQ

### Can I edit every recipe with the graphical forms?

Dedicated forms cover supported recipe types. Other data-driven types may require JSON and a valid registered serializer. Code-only recipes may be unavailable.

### Who can change recipes on a server?

The host in single-player or operators with permission level 2 on a server. Keep the same Recipe Editor version on the server and editing clients.

### Why can't I undo an edit, or why is an entry protected?

The editor can block changes when it cannot verify recovery data or complete history. Keep a copy of the entire config/recipeeditor/ directory, including pending.json and the edit pack, before resolving an error or downgrading.

## Known limitations

- While the exported script is installed, it wins over edits made later in the editor. Export again after editing, or remove the script.
- The export was tested with KubeJS 2101.7.2-build.381 and with vanilla and Create recipes. Recipes from other mods and KubeJS add-ons were not tested.
- In English, the batch confirmation says "1 recipes" when one recipe is selected.
- Two messages (history confirm-to and ingredient overlap warning) were checked statically but not seen in-game.
- Recovery after forced termination, power loss, or device failure has not been tested.

## Testing

97 of 97 automated development-server checks and 116 of 116 screen checks passed for 1.8.0 with Create 6.0.10. Tested in-game on a PC for 1.7.6: confirmation dialogs, error messages, profiles, undo, values kept after a restart, and the disable-screen hint in English and Korean. All 491 language keys are present in both English and Korean.

## Downloads

[Recipe Editor GUI on CurseForge](https://www.curseforge.com/minecraft/mc-mods/recipe-editor-gui)

Verify the GitHub release JAR against the SHA-256 checksum in the release notes.

## Support and credits

Use the repository's issue templates for bug reports and suggestions. See [Changelog](CHANGELOG.md) and [Credits and licensing](CREDITS.md).

License: All Rights Reserved.

## 한국어 소개

게임 안에서 레시피를 추가·수정·비활성화합니다. 변경 전후 비교, 작업 이력과 되돌리기, 일괄 수정 미리보기, 프로필과 데이터팩 가져오기·내보내기를 제공합니다. 지원하는 바닐라·Create 유형에는 전용 편집 화면이 있고, 나머지 데이터 기반 레시피는 JSON 편집과 등록된 레시피 형식이 필요할 수 있습니다. 기본 단축키는 F8입니다. 편집한 내용을 KubeJS 서버 스크립트로 내보낼 수도 있습니다.

필요: Minecraft 1.21.1, NeoForge 21.1. 선택: Create(6.0.10에서 시험), JEI 19.x(클라이언트). 서버와 클라이언트 모두 설치합니다.
