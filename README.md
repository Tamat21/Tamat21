<div align="center">
  <img src="./assets/hero.png" width="640" alt="Tamat21" />
</div>

<br/>

<h2 align="center">GPU Reverse Engineering & Hardware Research</h2>

<p align="center">
  Исследования архитектур NVIDIA Turing (TU104) и Ampere (GA104M), обратимые софтовые анлоки, веб-инструменты и документация для моддинга видеокарт:
</p>

<div align="center">

| Проект / Материал | Что внутри | Результат |
| :--- | :--- | :--- |
| **[ga104m-ampere-unlock-research](https://github.com/Tamat21/ga104m-ampere-unlock-research)** ([RU](https://github.com/Tamat21/ga104m-ampere-unlock-research/blob/main/reports/ga104m_pch_glitch_48sm_breakthrough_report_ru.md) · [Issue #1](https://github.com/Tamat21/ga104m-ampere-unlock-research/issues/1)) | Чисто программный PCH GPIO power-glitch без пайки, живой волатильный анлок `46 → 48 SM`, таблица SEC2 BROM и PL3 `HSMODE` запуск `GSP FWSEC` через PIO (`v2.3.1`, Zero-Code-43) | RTX 3070 Ti Laptop `GA104M`: **4/5 шагов доказано** (`DSOV=0`, `48/48 SM / 6 144 CUDA`, `SCTL=0x3002`; финализируем Step 5) |
| **[tu104-gpc0-software-unlock](https://github.com/Tamat21/tu104-gpc0-software-unlock)** ([RU](https://github.com/Tamat21/tu104-gpc0-software-unlock/blob/main/README.ru.md)) | Первый в мире чисто программный обратимый анлок целиком отключённого `GPC0` (Two-Pass PCIe FLR, вошло в `nv-uefi-unlocker v2.3.0-rc7`) | RTX 2060 TU104: `30 → 44 SM` (`2 816 CUDA`, `+46.7%`), `2× Tensor` (`77.83 TFLOPS`), `+26.7%` Superposition |
| **[nv-ssdiag-analyzer](https://github.com/Tamat21/nv-ssdiag-analyzer)** ([Live App](https://tamat21.github.io/nv-ssdiag-analyzer/)) | 100% клиентский веб-инструмент анализа `ssdiag.txt` и `loader.log`, интерактивная карта кристалла `GPC × TPC`, генератор `tx.ini` и очистка приватных данных (EN/RU) | Разбор Turing / Ampere / Ada, экспорт PNG-карточки и готового Markdown для GitHub |
| **[TU104 FBP / LTC / ROP & BGA Mod Guide](https://github.com/Tamat21/tu104-gpc0-software-unlock/blob/main/docs/tu104-fbp-ltc-rop-nvdec-research.ru.md)** ([EN](https://github.com/Tamat21/tu104-gpc0-software-unlock/blob/main/docs/tu104-fbp-ltc-rop-nvdec-research.md)) | Карта фьюзов `TU104` (`0x21xxx`), разбор кроссбара, чек-лист дефектных LTC перед BGA-пайкой и аудит `NVDEC1` | Схемы `256-бит / 8 ГБ` и `224-бит / 7 ГБ` (`HALF_FBPA`), верификация по VBIOS, `gsp_tu10x` и `nvgpu` |
| **[nvme-hidden-bottlenecks-unlock](https://github.com/Tamat21/nvme-hidden-bottlenecks-unlock)** ([RU](https://github.com/Tamat21/nvme-hidden-bottlenecks-unlock/blob/main/README.ru.md) · [v1.0.0](https://github.com/Tamat21/nvme-hidden-bottlenecks-unlock/releases/tag/v1.0.0)) | Универсальный 5.6 КБ UEFI ESP-модуль `PCIe MPS 128B → 256B` без прошивки BIOS (Intel/AMD), нативный Win11 `nvmedisk.sys`, бинарный RE-аудит мод-драйвера Solidigm (`THEBOSS619`) и 1-клик скрипты | ADATA 860 + KC3000: **`+332 МБ/с (+11.4%)`** Seq Read, **`+30…171%`** 4K IOPS, **`−50%`** CPU |

</div>

<br/>

<h2 align="center">Скиллы экономии токенов для Google Antigravity</h2>

<p align="center">
  Серия моих плагинов и скиллов для снижения расхода токенов и времени ожидания в Google Antigravity. Лучше ставить серию целиком — каждый закрывает свой источник потерь:
</p>

<div align="center">

| Репозиторий | Что делает | Реальная экономия |
| :--- | :--- | :--- |
| **[antigravity-codemode](https://github.com/Tamat21/antigravity-codemode)** | QuickJS WASM REPL и ленивый MCP-шлюз | `−24.9%` ходов, `−12.6%` квоты, `~2.7–4.1 ч` за 10 дней |
| **[antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding)** | Минимальные полные правки и запрет перезаписи больших файлов целиком | `−18.6%` стоимости, `−20.5%` времени, `−32.7%` кода и тестов |
| **[antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite)** | Тихий `PreToolUse`-хук на `read_file` (широкие диапазоны + spill-файлы) | `−5–8%` квоты и `~1–1.5 ч` авто (`−10–15%` с `/compact`) |
| **[antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep)** | Tree-sitter `outline`, AST-поиск и пакетные codemod без MCP | `−35–60` ходов, `~8–15M` кэша и `~16–30 мин` за 7 дней |
| **[antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review)** | On-demand ревью diff, аудит репо (поломки вне diff) и учёт `shortcut:` | `100%` багов вне diff (vs `78%`), `~5–15 мин/нед`, 0 правил в `AGENTS.md` |
| **[antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit)** | On-demand профайлер сессий, MCP-диета и замер «до / после» | Read-only аудит за 2 с, `0` правил в `AGENTS.md`, `0` хуков |

</div>

<br/>

<h3 align="center">Языки и окружение</h3>

<div align="center">
  <img src="https://img.shields.io/badge/C-0D0D0F?style=for-the-badge&logo=c&logoColor=E4E4E7" alt="C" />
  <img src="https://img.shields.io/badge/C++-0D0D0F?style=for-the-badge&logo=cplusplus&logoColor=8DA8BF" alt="C++" />
  <img src="https://img.shields.io/badge/Rust-0D0D0F?style=for-the-badge&logo=rust&logoColor=C8554C" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-0D0D0F?style=for-the-badge&logo=python&logoColor=E4E4E7" alt="Python" />
  <img src="https://img.shields.io/badge/x86%20%2F%20x64%20ASM-0D0D0F?style=for-the-badge&logo=assemblyscript&logoColor=C8554C" alt="x86/x64 ASM" />
  <img src="https://img.shields.io/badge/Windows-0D0D0F?style=for-the-badge&logo=windows11&logoColor=8DA8BF" alt="Windows" />
  <img src="https://img.shields.io/badge/Linux-0D0D0F?style=for-the-badge&logo=linux&logoColor=E4E4E7" alt="Linux" />
  <img src="https://img.shields.io/badge/Android-0D0D0F?style=for-the-badge&logo=android&logoColor=D4D4D8" alt="Android" />
  <img src="https://img.shields.io/badge/Git-0D0D0F?style=for-the-badge&logo=git&logoColor=C8554C" alt="Git" />
</div>
