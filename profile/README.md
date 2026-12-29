<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-light.svg">
    <img src="https://raw.githubusercontent.com/kikita-wow/.github/main/assets/Kikita-logo-light.svg" width="96" height="96" alt="Kikita Labs">
  </picture>
</p>

# Kikita WoW

Аддоны и инструменты Kikita для **World of Warcraft 3.3.5a**. Общая стилистика, единый центр настроек и перенос конфигураций между компьютерами.

| Продукт | Назначение |
|---|---|
| [Kikita WoW Voice Input](https://github.com/kikita-wow/kikita-wow-voice-input) | Голосовой ввод текста в игровой чат |
| [Kikita WoW Who Filter](https://github.com/kikita-wow/kikita-wow-who-filter) | Серверный поиск и фильтры вкладки «Кто» |
| [Kikita WoW Inventory](https://github.com/kikita-wow/kikita-wow-inventory) | Все сумки в одном окне и встроенная сортировка |
| [Kikita WoW Addon Center](https://github.com/kikita-wow/kikita-wow-addon-center) | `/kikita`, настройки и общий импорт/экспорт |
| [Kikita WoW Addon Manager](https://github.com/kikita-wow/kikita-wow-addon-manager) | Портативная установка и обновление под Windows |

Voice Input перенесён в организацию с сохранением выпущенных версий. Исходники всех пяти продуктов доступны в отдельных репозиториях; новые сборки проходят проверку перед первым общим выпуском. Для Inventory ещё требуется проверка в клиенте 3.3.5a; автоматические тесты её не заменяют.

## Пользователям

После выпуска Addon Manager позволит установить и обновить нужные аддоны одним запуском. В игре откройте `/kikita`, выберите модуль и настройте его. Экспорт одного аддона и всего набора имеет единый формат; отсутствующие модули при импорте пропускаются.

Настройки общие для персонажей и миров одного аккаунта WoW. Для другого аккаунта или клиента используйте экспорт/импорт. Менеджер работает только по запуску пользователя; постоянная фоновая синхронизация не нужна.

## Разработчикам и агентам

Единственный основной контракт — [AGENTS.md](https://github.com/kikita-wow/.github/blob/main/AGENTS.md). Каждый репозиторий обязан ссылаться на него в собственном коротком `AGENTS.md` и требовать чтения актуальной редакции до изменений.

Контакт: [wow@kikita-labs.com](mailto:wow@kikita-labs.com). Проект Kikita Labs; не связан с Blizzard Entertainment.
