# AI Exchange 05 — Refactoring

- Date: 2026-12-05
- Tool: ChatGPT
- Model: GPT-6.2
- Stage: Refactoring

## Exact prompt

Проанализируй улучшения второй итерации сайта TSIS: замену KK на KZ / КЗ, сохранение выбранного языка через localStorage, навигацию с клавиатуры и кнопку Back to Top. Объясни, как эти изменения влияют на качество и удобство сайта

## Complete response

## Refactoring Analysis — TSIS #01

### 1. Цель второй итерации

Вторая итерация разработки направлена на улучшение пользовательского интерфейса, доступности, удобства навигации и сохранения пользовательских настроек без изменения основной функциональности сайта.

### 2. Реализованные улучшения

| Improvement | Description | Benefit |
|---|---|---|
| Language labels | Замена видимого обозначения KK на KZ / КЗ | Более привычное обозначение для пользователей |
| Language persistence | Сохранение выбранного языка через `localStorage` | Не нужно повторно выбирать язык после обновления страницы |
| Keyboard navigation | Возможность навигации с помощью клавиатуры | Улучшение доступности сайта |
| Back to Top | Добавление кнопки возврата к началу страницы | Удобная навигация по длинной странице |

### 3. Технические улучшения

**Language labels.** Визуальное обозначение казахского языка изменено, при этом стандартный языковой код `kk` и идентификатор `data-testid="lang-kk"` сохранены для совместимости с требованиями проекта.

**LocalStorage.** Языковые предпочтения сохраняются в браузере без необходимости регистрации пользователя или подключения базы данных.

**Keyboard accessibility.** Навигация с помощью клавиши Tab позволяет пользоваться интерактивными элементами без мыши.

**Back to Top.** Пользователь может быстро вернуться к началу страницы без длительной ручной прокрутки.

### 4. Regression Testing

По предоставленным студентом результатам:

| Test | Result |
|---|---|
| KZ / КЗ language labels | PASS |
| Language persistence after reload | PASS |
| Back to Top functionality | PASS |
| Keyboard navigation | PASS |
| Mobile responsiveness | PASS |

Total tests: 5

Passed: 5

Failed: 0

Pass rate: 100%

### 5. Влияние на качество программного обеспечения

Изменения положительно влияют на следующие характеристики:

- **Usability** — удобство использования.
- **Accessibility** — доступность для пользователей.
- **Maintainability** — сохранение стандартных идентификаторов и языковых кодов.
- **User experience** — улучшение взаимодействия с интерфейсом.
- **Reliability** — стабильность проверенных функций.

### 6. Заключение

Вторая итерация улучшила пользовательский опыт и доступность сайта. Основная функциональность была сохранена, а все пять дополнительных ручных тестов получили статус PASS.

Общий результат двух итераций составляет **17/17 успешно пройденных тестов** по отчёту студента.

Независимое тестирование опубликованного сайта, проверка HTTPS и полная оценка доступности остаются необходимыми перед финальным релизом.

## Output used

The analysis documents the previously implemented second iteration and its reported regression results for the project documentation.

## Problems and changes

The visible language label was changed while retaining the standard internal language code. Language persistence, keyboard navigation and Back to Top were introduced in the second iteration. No additional source changes were made during this retrospective exchange.

## Verification

The student reported five successful manual checks. Independent deployment and accessibility verification remain pending.
