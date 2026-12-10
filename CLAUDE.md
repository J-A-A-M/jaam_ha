# CLAUDE.md — jaam_ha

Home Assistant-інтеграція (HACS, `iot_class: local_push`) для пристроїв JAAM: jaam_fusion і jaam_touch.
Говорить **з пристроєм у локальній мережі** (`ws://<host>:81`, JSON), а не з JAAM-сервером.

`AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/*`, `.github/prompts/*` і `docs/development/COPILOT_AGENT.md` — це шаблон HA blueprint: там немає нічого про протокол пристроїв, fusion чи touch, а частина описує REST і polling, яких тут немає. Якщо вони суперечать цьому файлу, правильний цей.

## Команди

```bash
script/setup/bootstrap   # venv і залежності (те саме викликає CI)
script/lint-check        # ruff format --check + ruff check (як у CI)
script/develop           # локальний HA (`hass --config config --debug`)
```

CI запускає лише ruff, hassfest і HACS validate. Тестів немає: `tests/` містить тільки `.gitkeep`, тож `script/test` нічого не запускає.

## Архітектура

- `api/client.py` — WS-клієнт. Після підключення чекає `initial_state` до 10 с. Вхідні `type`: `initial_state`, `telemetry`, `map_mode_change`, `home_alert_change`, `system_info`, `button_event`, `fw_update_progress` тощо. Вихідні: `set_map_mode`, `set_lamp`, `set_mode` (touch), `update_firmware`, `reboot` тощо.
- `const.py` — родину пристрою визначає zeroconf-тип: `_jaam-ws._tcp` → fusion, `_jaam-touch-ws._tcp` → touch. Набори команд у родин різні; `DEVICE_TYPE` старих записів лишається `fusion`.
- `coordinator/` — push-модель; `update_interval` = 1 год лише як watchdog.
- `update/firmware.py` — читає GitHub Releases jaam_fusion і jaam_touch (єдина залежність від інтернету) і запускає OTA на пристрої (`async_install`).
  Зміна порівняння версій чи вибору релізу (beta / release) = зміна OTA для користувачів HA → security-reviewer.

## Контракт із прошивками

- Джерело правди для повідомлень — код прошивок: `jaam_fusion/src/JaamApi.cpp`, `jaam_touch/src/TouchApi.cpp`. Формальної схеми повідомлень немає (`schemas/` — це схеми файлів HA: manifest, icons, translations).
- Новий чи змінений `type` у прошивці → парний PR тут, і навпаки.
  Чому: зміна протоколу порту 81 мовчки ламає інтеграції, які вже стоять у користувачів.
- Пристрій без auth на порту 81 — свідомий компроміс прошивок (API вимкнений за замовчуванням). Не додавай «auth-заглушок» із шаблону: `JaamHAApiClientAuthenticationError` ніколи не приходить із мережі.

## Тести

Якщо задача торкається `api/client.py` чи повідомлень порту 81, спершу додай `tests/test_client.py` з фейковим WS-сервером (`aiohttp`), що віддає `initial_state` і `telemetry` з фікстур кожної родини, і перевірити розбір та команди. Залежності — `requirements_test.txt` (`pytest-homeassistant-custom-component`).
Чому: це єдиний спосіб помітити зміну протоколу порту 81 до релізу.

## Релізи

`release.yml` (вручну, production або beta) запускає лише людина. Dependabot-PR мерджить власник.

## Мова

Код, коментарі й `translations/en.json` — англійською; `translations/uk.json` і README — українською.
