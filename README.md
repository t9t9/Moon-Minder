# Moon-Minder

**[Play in your browser · 브라우저에서 바로 플레이](https://t9t9.github.io/Moon-Minder/)**　·　[Watch the 60-second trailer with sound](https://t9t9.github.io/Moon-Minder/preview.html)　·　[Download the original 1080p60 MP4](https://github.com/t9t9/Moon-Minder/releases/download/lunar-descent/Moon-Minder-Preview-1920x1080.mp4)

<a href="https://t9t9.github.io/Moon-Minder/preview.html"><img src="media/preview.gif" width="800" height="450" alt="Watch the Moon-Minder trailer. A tiny yellow drill cuts through copper, ice and an alien vault."></a>

A signal is coming from 300 meters beneath the Moon. Drive a tiny tracked drill through a copper mine, an ice cavern and a buried foundry. Three power cores can wake the alien gate below. Six lost relics tell the story of the crew who reached it first.

Every block of fresh rock costs battery power. Spend your last charge on a vein of amethyst, or take a shortcut through the ice to a green battery?

## What's new

- A **power shield** lets you break four blocks for free. The **twin prism** doubles the yield of your next three veins. An **ore cache** grants all four minerals, and the **turbo drill** cuts 75% faster for five blocks.
- Aim a **horizontal or vertical blast** down a line of five tiles, or clear a **3 × 3** area. Watch the shock wave and listen for the rock breaking around you.
- The new title leads into a 128 BPM soundtrack, drill and fracture sounds, pickup flashes and a camera that follows the impact. The browser game fits in **4.72 MB**. Mobile devices use smaller textures and fewer lighting samples.

## Inside the mine

Select any image for the full 1920 × 1080 screenshot.

| Copper mine | First power core |
| --- | --- |
| [![Drilling into copper](screenshots/01-copper.png)](screenshots/01-copper.png) | [![Recovering a power core](screenshots/02-power-core.png)](screenshots/02-power-core.png) |
| **Power shield** | **Twin prism** |
| [![Shield pickup](screenshots/07-shield.png)](screenshots/07-shield.png) | [![Double yield](screenshots/08-prism.png)](screenshots/08-prism.png) |
| **Vertical bomb** | **Horizontal bomb** |
| [![A blast down a column](screenshots/09-vertical.png)](screenshots/09-vertical.png) | [![A blast along a row](screenshots/11-horizontal.png)](screenshots/11-horizontal.png) |
| **Ore cache** | **Ice cavern** |
| [![Collecting four minerals](screenshots/10-cache.png)](screenshots/10-cache.png) | [![Crossing the frozen lake](screenshots/03-ice.png)](screenshots/03-ice.png) |
| **Area bomb** | **Underground foundry** |
| [![Clearing nearby rock](screenshots/05-blast.png)](screenshots/05-blast.png) | [![The foundry furnace](screenshots/04-foundry.png)](screenshots/04-foundry.png) |
| **Turbo drill** | **Alien gate** |
| [![Turbo drill pickup](screenshots/12-turbo.png)](screenshots/12-turbo.png) | [![Activating the alien gate](screenshots/06-gate.png)](screenshots/06-gate.png) |

## First descent

Drill right for eight copper, then press **E** or tap the wrench to upgrade your drill. Choose English or Korean on the title screen or in the pause menu. Your browser saves your progress.

| Action | Controls |
| --- | --- |
| Move and drill | Arrow keys, WASD, click or tap a destination |
| Zoom | Mouse wheel, pinch or the on-screen + and − buttons |
| Scan · Upgrade · Relics | Q · E · R |
| Map · Pause · Sound | Tab · Esc · M |

Moon-Minder uses a shared renderer with WebGPU and WGSL for lighting, sparks and flying fragments. WebGL 2 provides a fallback. WebAssembly handles drilling and camera movement. The game, music and sound effects are packaged in a single playable HTML file.

## 달의 심장

[브라우저에서 바로 플레이](https://t9t9.github.io/Moon-Minder/) · [60초 영상 보기](https://t9t9.github.io/Moon-Minder/preview.html)

달 지하 300m에서 신호가 도착했습니다. 작은 드릴차를 몰고 구리 갱도와 얼음 동굴, 지하 제련소에서 코어 세 개를 모아 외계 관문을 깨우세요. 여섯 유물에는 먼저 이곳에 왔던 탐사대의 이야기가 담겨 있습니다.

전력 보호막으로 네 칸을 무료로 파거나 더블 프리즘으로 광맥 세 곳의 수확량을 두 배로 늘릴 수 있습니다. 광물 상자는 네 종류의 광물을 한 번에 줍니다. 터보 드릴을 얻으면 다섯 칸 동안 굴착 속도가 75% 빨라집니다. 수직·수평 폭탄은 한 줄로 다섯 칸을, 범위 폭탄은 3 × 3칸을 폭파합니다.

공통 엔진의 WebGPU와 WGSL로 보석을 얻을 때의 섬광, 폭발 충격파와 파편을 표현했습니다. 모바일에서는 텍스처와 조명 연산을 줄이고 일시 정지 중에는 불필요한 렌더링을 멈춥니다. 시작 화면에서 **한글**을 선택하고 화면을 눌러 채굴하세요. 두 손가락으로 화면을 확대하거나 축소할 수 있습니다.

### Credits

Rock surface by Dimitrios Savva and Rico Cilliers via [Poly Haven](https://polyhaven.com/a/rock_boulder_dry). Additional effects by [Kenney](https://kenney.nl/assets). Music and custom effects created with Sound. Fonts by the Jua Project Authors and Juan Montoreano. Decompression fallback by Arjun Barrett ([fflate](https://github.com/101arrowz/fflate)). License notices are included in the game build.
