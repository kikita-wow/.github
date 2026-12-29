<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-light.svg">
    <img src="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-light.svg" width="96" height="96" alt="Kikita Labs">
  </picture>
</p>

# Kikita WoW

Аддоны для **World of Warcraft 3.3.5a**: голосовой ввод, поиск игроков и все сумки в одном окне.

**[Скачать для Windows — 0.1.1 Beta](https://github.com/kikita-wow/kikita-wow-addon-manager/releases/download/v0.1.1/KikitaWoWAddonManager.exe)** · [Страница релиза](https://github.com/kikita-wow/kikita-wow-addon-manager/releases/tag/v0.1.1)

Одна портативная программа установит нужные аддоны и поможет обновлять их. Менеджер устанавливать не нужно. Сейчас доступна версия для Windows 10/11 x64; полноценная поддержка Linux запланирована для 1.0.0.

Первая публичная бета предназначена для тестирования. Новый интерфейс Inventory ещё не проверен в настоящем клиенте; возможны ошибки.

## Как установить

1. Закройте WoW и [скачайте менеджер](https://github.com/kikita-wow/kikita-wow-addon-manager/releases/download/v0.1.1/KikitaWoWAddonManager.exe).
2. Запустите скачанный `KikitaWoWAddonManager.exe`.
3. Нажмите «Папка игры» и выберите папку, в которой находится `Wow.exe`.
4. На вкладке «Установить» отметьте **Addon Center** и нужные аддоны, затем нажмите «Установить выбранные».
5. Запустите WoW. Команда **`/kikita`** откроет настройки установленных аддонов.

Менеджер после установки можно закрыть. Voice Input дополнительно устанавливает программу распознавания и скачивает модель речи; для голосового ввода эта программа должна работать.

## Как обновлять

Снова запустите менеджер, выберите папку игры и нажмите «Проверить обновления». На вкладке «Обновить» отметьте нужные аддоны и нажмите кнопку обновления. Перед установкой обновлений закройте игру. Бета-версии тоже участвуют в проверке.

## Что входит в набор

| Продукт | Назначение |
|---|---|
| [Kikita WoW Voice Input](https://github.com/kikita-wow/kikita-wow-voice-input) | Голосовой ввод текста в игровой чат |
| [Kikita WoW Who Filter](https://github.com/kikita-wow/kikita-wow-who-filter) | Серверный поиск и фильтры вкладки «Кто» |
| [Kikita WoW Inventory](https://github.com/kikita-wow/kikita-wow-inventory) | Все сумки в одном окне и встроенная сортировка |
| [Kikita WoW Addon Center](https://github.com/kikita-wow/kikita-wow-addon-center) | `/kikita`, настройки и общий импорт/экспорт |

Настройки общие для персонажей и миров одного аккаунта WoW. Для другого аккаунта или клиента используйте экспорт/импорт через `/kikita`.

<details>
<summary>Разработчикам и агентам</summary>

Исходники [менеджера](https://github.com/kikita-wow/kikita-wow-addon-manager) и аддонов доступны в отдельных репозиториях. История и старые релизы Voice сохранены при переносе.

Единственный основной контракт — [AGENTS.md](https://github.com/kikita-wow/.github/blob/main/AGENTS.md). Каждый репозиторий обязан ссылаться на него в собственном коротком `AGENTS.md` и требовать чтения актуальной редакции до изменений.

</details>

Контакт: [wow@kikita-labs.com](mailto:wow@kikita-labs.com). Проект Kikita Labs; не связан с Blizzard Entertainment.
