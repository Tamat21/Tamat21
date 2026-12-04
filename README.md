<div align="center">
  <img src="./assets/hero.png" width="640" alt="Tamat21" />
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
| **[antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield)** | Защита Prompt Cache: Plan Mode `>=80K`, картинки `>=150K`, баннер TTL | `−5.4–7.6%` квоты авто (до `−10.1%` с TTL-подсказками) |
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
