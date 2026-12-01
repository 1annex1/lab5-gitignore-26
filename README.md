# Задача 26: Политика `.gitignore` монорепозитория курсовых

**Студент:** Щевелёв Д.А.

## Постановка
Файл `.gitignore`. Ветка `ignore-ides` добавляет правила для IDE; ветка `ignore-build` меняет пересекающиеся шаблоны игнорирования. Разрешите конфликт, проверьте что нужные учебные файлы не потерялись.

## Структура репозитория
- `src/app.py` — учебный файл проекта
- `courses/math/notes.md`, `courses/programming/notes.md` — материалы курсовых
- `.gitignore` — политика игнорирования монорепозитория

## Ветки
- `main` — основная
- `ignore-ides` — правила для IDE (`.idea/`, `.vscode/`, `*.iml`, `*.swp`)
- `ignore-build` — правила для build/cache + пересечение по `.idea/`

## Сценарий конфликта
1. В `ignore-ides` добавлены IDE-правила в `.gitignore`.
2. В `ignore-build` (от старого `main`) добавлены build-правила и тоже `.idea/`.
3. `git merge ignore-ides` в `main` прошёл без конфликта.
4. `git merge ignore-build` дал конфликт в `.gitignore`.

Фрагмент конфликтных маркеров:

<<<<<<< HEAD
# IDE
.idea/
.vscode/
=======
# Build / cache
__pycache__/
.idea/
>>>>>>> ignore-build

## Как разрешили
Оставили оба набора правил: IDE + Build/cache. Правило `.idea/` один раз. Учебные файлы в `courses/` сохранились.

## Remote
https://github.com/1annex1/lab5-gitignore-26