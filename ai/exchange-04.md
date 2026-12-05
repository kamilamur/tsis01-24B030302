# AI Exchange 04 — Debugging

- Date: 2026-12-05
- Tool: ChatGPT
- Model: GPT-6.2
- Stage: Debugging

## Exact prompt

Проанализируй ошибку с вложенной папкой src/src в репозитории TSIS. Объясни причину ошибки, способ её исправления и методы проверки правильной структуры проекта

## Complete response

## Debugging Analysis — TSIS #01

### 1. Описание ошибки (Issue)

При загрузке исходного кода сайта в репозиторий GitHub была создана дополнительная вложенная папка `src/src`.

Неправильная структура:

```text
tsis01-24B030302/
└── src/
    └── src/
        ├── index.html
        ├── style.css
        └── script.js
```

### 2. Причина ошибки (Root Cause)

Вероятная причина — загрузка папки `src` из ZIP-архива внутрь уже существующей папки `src` на GitHub.

Такая структура может привести к неправильному определению расположения исходного кода, проблемам при публикации сайта и несоответствию требованиям проекта.

### 3. Исправление (Solution)

Необходимо переместить файлы `index.html`, `style.css` и `script.js` на один уровень выше и удалить лишнюю вложенную папку.

Правильная структура:

```text
tsis01-24B030302/
├── ai/
├── docs/
├── src/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── submission/
├── README.md
├── AGENTS.md
├── LICENSES.md
└── submission.json
```

Рекомендуемое название коммита:

```text
Fix nested src directory structure
```

### 4. Проверка исправления (Verification)

| Проверка | Ожидаемый результат |
|---|---|
| Source directory | Отсутствует вложенная папка `src/src` |
| HTML file | Находится в `src/index.html` |
| CSS file | Находится в `src/style.css` |
| JavaScript file | Находится в `src/script.js` |
| CSS loading | Стили загружаются корректно |
| JavaScript execution | Переключение языков и навигация работают |
| Deployment | Сайт корректно открывается после публикации |

### 5. Предотвращение повторной ошибки (Prevention)

- Проверять структуру ZIP-архива перед загрузкой.
- Загружать содержимое папки, а не саму папку, если она уже существует.
- Проверять структуру репозитория после каждого изменения.
- Выполнять регрессионное тестирование после перемещения файлов.

### 6. Заключение (Conclusion)

Ошибка была связана с организацией файлов проекта, а не с логикой программного кода. По предыдущим сообщениям, вложенность была исправлена перемещением исходных файлов в правильную директорию.

Изменение не требовало переработки HTML, CSS или JavaScript. Текущее состояние репозитория и успешность публикации необходимо подтвердить отдельно, поскольку в рамках данного анализа независимая проверка GitHub не проводилась.

## Output used

Retrospective debugging analysis and a directory verification checklist.

## Problems identified

An unintended nested source directory was reported during the initial upload.

## Changes made

The source files had already been moved one level up before this exchange, according to the previous conversation. No new code changes were made during this exchange.

## Verification

The student previously reported successful manual functional tests. The current remote directory structure and deployed website have not been independently verified in this exchange.
