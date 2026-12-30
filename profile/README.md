<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-light.svg">
    <img src="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-light.svg" width="96" height="96" alt="Kikita Labs">
  </picture>
</p>

# Kikita WoW

Аддоны для **World of Warcraft 3.3.5a**: голосовой ввод, поиск игроков и все сумки в одном окне.

**[Релизы менеджера для Windows](https://github.com/kikita-wow/kikita-wow-addon-manager/releases)**

Одна портативная программа установит нужные аддоны и поможет обновлять их. Менеджер устанавливать не нужно. Сейчас доступна версия для Windows 10/11 x64; полноценная поддержка Linux запланирована для 1.0.0.

Бета предназначена для тестирования. Интерфейс Inventory ещё требует проверки в настоящем клиенте.

## Как установить

1. Закройте WoW и скачайте `KikitaWoWAddonManager.exe` со [страницы релизов](https://github.com/kikita-wow/kikita-wow-addon-manager/releases).
2. Запустите скачанный `KikitaWoWAddonManager.exe`.
3. Во вкладке «Аддоны» выберите папку игры с `Wow.exe` и `Data/common.MPQ`.
4. Отметьте **Addon Center** и нужные аддоны, затем запустите установку.
5. Для голосового ввода установите модуль Voice во вкладке «Модули». При необходимости менеджер скачает модель речи.
6. Запустите WoW. Команда **`/kikita`** откроет настройки установленных аддонов.

В Windows Beta 0.2.0 модуль Voice работает внутри менеджера. Для голосового ввода оставьте менеджер открытым и явно запустите ввод во вкладке Voice Input. Закрытие менеджера останавливает ввод. Старый отдельный установщик Voice сохранён для совместимости.

## Как обновлять

Снова запустите менеджер и выберите папку игры. Во вкладке «Аддоны» проверьте доступные версии и обновите нужные аддоны. Перед обновлением закройте игру. Бета-версии тоже участвуют в проверке.

## Что входит в набор

| Продукт | Назначение |
|---|---|
| [Kikita WoW Voice Input](https://github.com/kikita-wow/kikita-wow-voice-input) | Голосовой ввод текста в игровой чат |
| [Kikita WoW Who Filter](https://github.com/kikita-wow/kikita-wow-who-filter) | Серверный поиск и фильтры вкладки «Кто» |
| [Kikita WoW Inventory](https://github.com/kikita-wow/kikita-wow-inventory) | Все сумки в одном окне и встроенная сортировка |
| [Kikita WoW Addon Center](https://github.com/kikita-wow/kikita-wow-addon-center) | `/kikita`, настройки и общий импорт/экспорт |
| [Kikita WoW UI](https://github.com/kikita-wow/kikita-wow-ui) | Общие компоненты и галерея тем. Потребители также содержат нативный резервный интерфейс |

Advanced Login остаётся исходным прототипом. Предвходовый хост и сохранение настроек между перезапусками клиента не подтверждены.

Настройки общие для персонажей и миров одного аккаунта WoW. Для другого аккаунта или клиента используйте экспорт/импорт через `/kikita`.

<details>
<summary>Разработчикам и агентам</summary>

Исходники [менеджера](https://github.com/kikita-wow/kikita-wow-addon-manager) и аддонов доступны в отдельных репозиториях. История и старые релизы Voice сохранены при переносе.

Единственный основной контракт — [AGENTS.md](https://github.com/kikita-wow/.github/blob/main/AGENTS.md). Каждый репозиторий обязан ссылаться на него в собственном коротком `AGENTS.md` и требовать чтения актуальной редакции до изменений.

</details>

Контакт: [wow@kikita-labs.com](mailto:wow@kikita-labs.com). Проект Kikita Labs; не связан с Blizzard Entertainment.
