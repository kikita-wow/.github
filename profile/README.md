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

Одна портативная программа установит нужные аддоны и поможет обновлять их. Устанавливать сам менеджер не нужно. Windows Beta 0.3.0 рассчитана на Windows 10/11 x64. Полноценная поддержка Linux запланирована для 1.0.0.

Бета предназначена для тестирования. Новый интерфейс и действия с предметами ещё требуют проверки в настоящем клиенте.

## Как установить

1. Закройте WoW и скачайте `KikitaWoWAddonManager.exe` со [страницы релизов](https://github.com/kikita-wow/kikita-wow-addon-manager/releases).
2. Запустите скачанный `KikitaWoWAddonManager.exe`.
3. Выберите папку игры с `Wow.exe` и `Data/common.MPQ`.
4. В общем списке отметьте **Addon Center** и нужные продукты, включая **Voice Input**, если нужен голосовой ввод. Запустите установку выбранного. Менеджер установит игровой аддон Voice и компоненты программы, при необходимости скачает модель речи.
5. Запустите WoW и настройте Voice Input через `/kikita`. После изменения настроек Voice нажмите предложенную в игре кнопку перезагрузки UI, чтобы программа получила изменения.

В Windows Beta 0.3.0 Voice работает внутри менеджера. Установка не включает микрофон. Для голосового ввода оставьте менеджер открытым и явно запустите ввод в разделе Voice Input. Закрытие менеджера останавливает ввод. Старый отдельный установщик Voice сохранён для совместимости.

## Как обновлять

Снова запустите менеджер и выберите папку игры. Проверьте доступные версии в общем списке и обновите выбранные продукты. Перед обновлением закройте игру. Бета-версии тоже участвуют в проверке.

## Что входит в набор

| Продукт | Назначение |
|---|---|
| [Kikita WoW Voice Input](https://github.com/kikita-wow/kikita-wow-voice-input) | Голосовой ввод текста в игровой чат |
| [Kikita WoW Who Filter](https://github.com/kikita-wow/kikita-wow-who-filter) | Серверный поиск и фильтры вкладки «Кто» |
| [Kikita WoW Inventory](https://github.com/kikita-wow/kikita-wow-inventory) | Все сумки в одном окне и встроенная сортировка |
| [Kikita WoW Addon Center](https://github.com/kikita-wow/kikita-wow-addon-center) | `/kikita`, настройки и общий импорт/экспорт |
| [Kikita WoW UI](https://github.com/kikita-wow/kikita-wow-ui) | Общие компоненты и выбор темы. По умолчанию используется Kikita Dark, без UI аддоны используют нативное оформление |

Advanced Login остаётся исходным прототипом. Предвходовый хост и сохранение настроек между перезапусками клиента не подтверждены.

Настройки общие для персонажей и миров одного аккаунта WoW. Для другого аккаунта или клиента используйте экспорт/импорт через `/kikita`.

<details>
<summary>Разработчикам и агентам</summary>

Исходники [менеджера](https://github.com/kikita-wow/kikita-wow-addon-manager) и аддонов доступны в отдельных репозиториях. История и старые релизы Voice сохранены при переносе.

Единственный основной контракт — [AGENTS.md](https://github.com/kikita-wow/.github/blob/main/AGENTS.md). Каждый репозиторий обязан ссылаться на него в собственном коротком `AGENTS.md` и требовать чтения актуальной редакции до изменений.

</details>

Контакт: [wow@kikita-labs.com](mailto:wow@kikita-labs.com). Проект Kikita Labs; не связан с Blizzard Entertainment.
