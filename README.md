# Moon-Minder

**[Play in your browser](https://t9t9.github.io/Moon-Minder/)**　·　[Watch the 20-second gameplay video with sound · 1080p](https://t9t9.github.io/Moon-Minder/preview.html)

<a href="https://t9t9.github.io/Moon-Minder/preview.html"><img src="media/preview.gif" width="800" height="450" alt="Watch Moon-Minder gameplay, from the first copper vein to the alien gate"></a>

A signal is coming from 300 meters beneath the Moon. Take the controls of a tiny tracked drill, carve a path through the ice and the underground foundry, and bring three power cores to a sleeping alien gate.

Every detour costs battery power. Do you tunnel straight toward the next core, or follow a vein of amethyst to fund a better drill? Six buried relics tell the story of the miners who came before you.

## Inside the mine

| Copper mine · 10 m | Approaching the first core · 30 m |
| --- | --- |
| [![Drilling into a copper vein](screenshots/01-copper.png)](screenshots/01-copper.png) | [![Digging down toward the power core](screenshots/02-power-core.png)](screenshots/02-power-core.png) |
| **Ice cavern · 120 m** | **Underground foundry · 210 m** |
| [![Crossing the frozen lake](screenshots/03-ice.png)](screenshots/03-ice.png) | [![The molten core beside the furnace](screenshots/04-foundry.png)](screenshots/04-foundry.png) |
| **Blast zone · 250 m** | **Alien gate · 300 m** |
| [![Blasting through the last rock layers](screenshots/05-blast.png)](screenshots/05-blast.png) | [![Activating the alien gate](screenshots/06-gate.png)](screenshots/06-gate.png) |

Select a screenshot for the full 1920 × 1080 image. [Open the original MP4](https://t9t9.github.io/Moon-Minder/media/Moon-Minder-Preview.mp4).

## First descent

Drill right to collect eight copper, then press **E** to upgrade your drill. Green batteries restore your charge. Red explosives clear nearby rock.

| Action | Controls |
| --- | --- |
| Move and drill | Arrow keys, WASD, click or tap a destination |
| Zoom | Mouse wheel, pinch or the on-screen + and − buttons |
| Scan · Upgrade · Relics | Q · E · R |
| Map · Pause · Sound | Tab · Esc · M |

Choose English or Korean on the title screen. Progress is saved in your browser.

## Behind the miniature world

Moon-Minder uses a shared web renderer with WebGPU and WGSL for lighting, sparks and flying rock fragments. WebGL 2 provides a fallback. WebAssembly handles drilling and camera movement. The game, music and sound effects are packaged in a single playable HTML file.

<details>
<summary>한국어 소개 · 브라우저에서 바로 플레이</summary>

[브라우저에서 바로 플레이](https://t9t9.github.io/Moon-Minder/)

달 지하 300m에서 신호가 도착했습니다. 작은 드릴차를 몰고 구리 갱도와 얼음 동굴, 지하 제련소에서 코어를 하나씩 모아 외계 관문을 깨우세요. 광물을 모아 장비를 강화하고, 먼저 이곳에 왔던 탐사대가 남긴 유물 여섯 점을 찾아보세요.

공통 웹 렌더러와 WebGPU·WGSL로 미니어처 광산의 조명, 불꽃과 암석 파편을 표현했습니다. 굴착과 카메라 이동에는 WebAssembly를 사용했습니다. 시작 화면에서 한글을 선택할 수 있습니다.

</details>

### Credits

Rock surface by Dimitrios Savva and Rico Cilliers via [Poly Haven](https://polyhaven.com/a/rock_boulder_dry). Sound effects by [Kenney](https://kenney.nl/assets). Fonts by the Jua Project Authors and Juan Montoreano. License notices are included in the game build.
