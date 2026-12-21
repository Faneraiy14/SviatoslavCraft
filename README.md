# SviatoslavCraft — Voxelin (Java)

Вихідний код **Voxelin** — власної воксельної гри на Java 21 + LWJGL 3.3.3 (OpenGL, GLFW): виживання й творчий режим,
гра по мережі, власний сервер без вікна, моди на Java і скрипти NyxilumLang прямо в грі.
Назва репозиторію лишилась від першої версії гри (SviatoslavCraft, `legacy/v0.0.3`); уся гра тепер у пакеті `voxelin`.

Частина [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.uk.md) — мого особистого бренду програм.

Готові збірки й сервер у Docker — у [voxelin-releases](https://github.com/Faneraiy14/voxelin-releases).

## Будова

- `src/voxelin/core` — світ, чанки, генерація (`core/gen`), істоти (`core/entity`), світло, видобуток
- `src/voxelin/client` — вікно, рендер, звук, інтерфейс, вікно коду (`client/code`)
- `src/voxelin/content` — ванільний вміст гри, текстури, структури
- `src/voxelin/api` — API модів (окремий `voxelin-api.jar`), `src/voxelin/loader` — завантаження модів і скриптів
- `src/voxelin/net`, `src/voxelin/server` — мережа (порт 24555) і сервер без вікна
- `boot/` — стартовий клас під Java 8, що пояснює, що потрібна Java 21
- `res/` — ресурси, `lib/` — jar-и LWJGL (Linux і Windows), `test/` — тести
- `examples/hello-mod`, `examples/hello-script` — приклад мода й скрипта
- `docs/` — [DESIGN.md](docs/DESIGN.md), [IDENTITY.md](docs/IDENTITY.md), [MODDING.md](docs/MODDING.md), [COSMETICS.md](docs/COSMETICS.md), [BALANCE.md](docs/BALANCE.md), `breaking/` (несумісні зміни версій)
- `tools/versions.py` — публічний список версій (`versions.json`)

## Збірка й запуск

Потрібен JDK 21. Maven/Gradle не потрібні: `build.sh` збирає `javac` проти jar-ів у `lib/`.

```bash
./build.sh                # зібрати в out/ і зробити voxelin-api.jar
./run.sh                  # гра
./server.sh --help        # сервер без вікна (--world НАЗВА, --survival|--creative, --port N, ...)
./build.sh test           # зібрати й прогнати тести
./build.sh api-snapshot   # прийняти зміни API модів (docs/api-signatures.txt)
./build.sh balance        # оновити docs/BALANCE.md
```

Сервер у Docker: `docker build -t voxelin-server . && docker run -it -p 24555:24555 -v voxelin-data:/data voxelin-server`.

`./ship.sh <версія>` збирає архів і публікує реліз у `voxelin-releases`.

## Стан

Java-версія — еталон поведінки: нові можливості пишуться в порт гри на NyxilumLang (`voxelin-nx`), див. [docs/DESIGN.md](docs/DESIGN.md).
