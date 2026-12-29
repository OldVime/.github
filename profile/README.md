# OldVime

Сеть Minecraft **1.8.8** в стиле классического VimeWorld: единый координатор на Apache MINA, прокси BungeeCord, серверные плагины Spigot, мини-игры, система гильдий, личный кабинет **VimeCP** и кастомный клиент со встроенным **OptiFine 1.8.8 HD U H8** и движком **Texteria 2.0**.

## Репозитории

| Репозиторий | Назначение | Стек |
|---|---|---|
| [`VimeCore-1.8.8`](https://github.com/OldVime/VimeCore-1.8.8) | Центральный координатор сети (`core-common`, `core-server`, `vime-bungee`, гильдии, `GameSession`, HTTP Bridge) | Java 8 / 17, Apache MINA 2.0.16, MariaDB |
| [`VimeNetwork-1.8.8`](https://github.com/OldVime/VimeNetwork-1.8.8) | Основной плагин сети (профиль, экономика, друзья, пати, гильдии `/g`, модерация, стримы, пакетные NPC, нативные теги, HUD) | Java 8, Spigot 1.8.8 |
| [`Texteria-1.8.8`](https://github.com/OldVime/Texteria-1.8.8) | Серверный API Texteria 2.0 (2D/3D UI, inline-элементы, шрифты, звуки, опции) | Java 8, Spigot 1.8.8 |
| [`BedWars-1.8.8`](https://github.com/OldVime/BedWars-1.8.8) | Классический BedWars (Normal / Hard / Quick): карты, NPC-магазины, Texteria HUD и таблица лидеров, `/rejoin` | Java 8, Spigot 1.8.8 |
| [`VimeCP`](https://github.com/OldVime/VimeCP) | Личный кабинет MiniGames (скины/плащи, статистика и топы, гильдии, донат, обмен, промокоды, безопасность, админка `CONSOLE`) | TypeScript, React, Vite, Express, MariaDB |
| [`MCP-1.8.8`](https://github.com/OldVime/MCP-1.8.8) | Кастомный клиент Minecraft 1.8.8 со встроенным OptiFine 1.8.8 HD U H8 (исходным кодом), движком Texteria 2.0 и нативным рендером `customName` / `setCustomNameVisible` | JDK 8, MCP 9.18, OptiFine H8 |

## Архитектура

```mermaid
flowchart LR
    Client["MCP-1.8.8 (OptiFine + Texteria)"] <-->|"MC 1.8.8 + Texteria"| Proxy["BungeeCord (HUB_*)"]
    Proxy <-->|"MINA (v4)"| Core["VimeCore"]
    Proxy <--> Game["Spigot 1.8.8 (LOBBY_*, BW_*, TEST_*)"]
    Game <-->|"MINA (v4)"| Core
    VimeCP["VimeCP (Личный кабинет)"] <-->|"HTTP Bridge (:10085)"| Core
    VimeCP <--> DB[("MariaDB")]
    Core <--> DB
```

## Порядок сборки

1. `VimeCore-1.8.8` (`gradle clean test build`) — собирает `core-common`, `VimeCore` и `VimeBungee`.
2. `Texteria-1.8.8` (`gradle clean test build`) — собирает `Texteria-2.0.0.jar`.
3. `VimeNetwork-1.8.8` (`gradle clean test build`) — зависит от `core-common` и `Texteria`.
4. `BedWars-1.8.8` (`gradle clean build`) — зависит от `VimeNetwork` и `Texteria`.
5. `VimeCP` (`npm run build`) — собирает фронтенд (`client`) и бэкенд (`server`).
6. `MCP-1.8.8` (`recompile_jdk8.bat`) — перекомпилирует клиент.