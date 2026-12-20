# Настройки Zed

Файл `settings.json` в этой папке — готовый конфиг Zed. Он собирает текущие настройки Zed, переносит то, что было в VS Code, включает Cursor в режиме Ask и ставит classic-раскладку: дерево слева, чат и история справа.

Zed читает конфиг из `~/.config/zed/settings.json`. Скопируйте файлы так:

```bash
mkdir -p ~/.config/zed
cp /home/kirill/settings/settings.json ~/.config/zed/settings.json
cp /home/kirill/settings/tasks.json ~/.config/zed/tasks.json
```

После копирования перезапустите Zed.

## Расширения VS Code и что ставить в Zed

У Zed нет команды вида `zed --install-extension`. Нужные расширения перечислены в `auto_install_extensions` и ставятся при запуске редактора.

| VS Code | Что делать в Zed |
| --- | --- |
| `Catppuccin.catppuccin-vsc` | Поставить расширение `catppuccin`. Тема уже выставлена как `Catppuccin Mocha`. |
| `PKief.material-icon-theme` | Поставить расширение `material-icon-theme`. Иконки уже выставлены как `Material Icon Theme`. |
| `charliermarsh.ruff` | Ставить не нужно. Ruff встроен в Zed и уже настроен. |
| `ms-python.python` | Ставить не нужно. Поддержка Python встроена. |
| `ms-python.vscode-pylance` | Ставить не нужно. Pylance в Zed нет, вместо него работает встроенный basedpyright. |
| `ms-python.debugpy` | Ставить не нужно. Отладка Python встроена, запуск через `F4` или `debugger: start`. |
| `ms-python.vscode-python-envs` | Ставить не нужно. Zed сам находит `.venv`, `venv`, `env` и `.env` и активирует окружение в терминале. |
| `usernamehw.errorlens` | Ставить не нужно. Это встроенные inline diagnostics, они уже включены в `settings.json`. |
| `formulahendry.code-runner` | Ставить не нужно. Для Python есть встроенный запуск файла и задача `Run current Python file` в `tasks.json`. |
| `Vizards.deepseek-v4-for-copilot` | Аналога нет. Это расширение только для Copilot в VS Code. В Zed модели Cursor выбираются внутри Cursor, а не через Copilot. |

`html` уже стоит по умолчанию и оставлен в автоустановке.

Не ставьте старые расширения `ruff`, `basedpyright` и `python`: их функции уже внутри редактора.

Если автоустановка не сработала, откройте галерею вручную:

1. `Ctrl+Shift+X` или команда `zed: extensions`
2. Найдите `Catppuccin` и установите
3. Найдите `Material Icon Theme` и установите

Проверка, что расширения на месте:

```bash
ls ~/.local/share/zed/extensions/installed
```

Там должны быть каталоги `catppuccin` и `material-icon-theme`.

## Что уже настроено

- Cursor запускается как custom ACP-агент с `--trust`, режим по умолчанию `ask`. Для этого Cursor должен быть хотя бы раз установлен из ACP Registry, чтобы скрипт нашёл бинарник в `~/.local/share/zed/external_agents/registry/cursor/`.
- Дерево проекта, outline, git и collaboration слева. Чат и история тредов справа.
- Шрифт `JetBrainsMonoNL Nerd Font Mono` в редакторе и терминале.
- Автосохранение через 1 секунду, форматирование при сохранении, minimap выключен, sticky scroll включён.
- Inline diagnostics включены как замена Error Lens.
- Для Python форматтер — Ruff: длина строки 88, двойные кавычки, выбранные правила линтера как в VS Code. Импорты Ruff не сортирует сам при сохранении, это остаётся отдельным действием.
- Вместо Pylance используется встроенный basedpyright.
- `tasks.json` запускает текущий Python-файл целиком в терминале. Выделение при этом не используется, как в `code-runner.ignoreSelection`.

Запуск файла:

1. Откройте Python-файл
2. `Ctrl+Shift+R` или команда `task: spawn`
3. Выберите `Run current Python file`

Повторный запуск: `task: rerun`.

## Чего в Zed нет один в один

- `editor.formatOnPaste` в Zed отсутствует. Ближайшее поведение — автоотступ при вставке, он включён по умолчанию.
- Code Runner из VS Code не умеет сам угадывать команду для любого языка. Для Python задача уже есть, остальные языки запускаются из терминала или своей задачей.
- `python.testing.autoTestDiscoverOnSaveEnabled` в Zed не настраивается этим конфигом. Тесты pytest можно запускать через gutter или `F4`.
- `Vizards.deepseek-v4-for-copilot` в Zed не переносится.
