# OldVime

Сеть Minecraft **1.8.8** в стиле классического VimeWorld: единый координатор на Apache MINA, прокси BungeeCord, серверные плагины Spigot и кастомный клиент с движком Texteria 2.0.

## Репозитории

| Репозиторий | Назначение | Стек |
|---|---|---|
| [`VimeCore-1.8.8`](https://github.com/OldVime/VimeCore-1.8.8) | Центральный координатор сети (`core-common`, `core-server`, `vime-bungee`) | Java 8 / 17, Apache MINA 2.0.16, MySQL |
| [`VimeNetwork-1.8.8`](https://github.com/OldVime/VimeNetwork-1.8.8) | Основной плагин сети (профиль, экономика, друзья, пати, модерация, стримы, HUD) | Java 8, Spigot 1.8.8 |
| [`Texteria-1.8.8`](https://github.com/OldVime/Texteria-1.8.8) | Серверный API Texteria 2.0 (2D/3D UI, inline-элементы, шрифты, звуки, опции) | Java 8, Spigot 1.8.8 |
| [`MCP-1.8.8`](https://github.com/OldVime/MCP-1.8.8) | Кастомный клиент Minecraft 1.8.8 со встроенным рендерером Texteria 2.0 | Java 6 / JDK 8, MCP 9.18 |

## Архитектура

```mermaid
flowchart LR
    Client["MCP-1.8.8 (Клиент)"] <-->|"MC 1.8.8 + Texteria"| Proxy["BungeeCord (HUB_*)"]
    Proxy <-->|"MINA (v4)"| Core["VimeCore"]
    Proxy <--> Game["Spigot 1.8.8 (LOBBY_*, TEST_*)"]
    Game <-->|"MINA (v4)"| Core
    Core <--> DB[("MySQL / MariaDB")]
```

## Порядок сборки

1. `VimeCore-1.8.8` (`gradle clean test build`) — собирает `core-common`, `VimeCore` и `VimeBungee`.
2. `Texteria-1.8.8` (`gradle clean test build`) — собирает `Texteria-2.0.0.jar`.
3. `VimeNetwork-1.8.8` (`gradle clean build`) — зависит от `core-common` и `Texteria`.
4. `MCP-1.8.8` (`recompile_jdk8.bat`) — перекомпилирует клиент.