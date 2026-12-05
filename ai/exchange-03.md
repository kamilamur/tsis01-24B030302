# AI Exchange 03 — Testing

- Date: 2026-12-05
- Tool: ChatGPT
- Model: GPT-6.2
- Stage: Testing

## Exact prompt

Проанализируй результаты 12 ручных тестов первой итерации сайта TSIS. Определи, какие дополнительные тесты необходимы для проверки качества, доступности и безопасности сайта.

## Complete response

## Testing Analysis — TSIS #01

### 1. Анализ первой итерации

По предоставленным результатам ручного тестирования:

Total tests: 12; Passed: 12; Failed: 0; Pass rate: 100%

Первая итерация подтвердила работоспособность основных функций сайта:

- Переключение между казахским, русским и английским языками.
- Навигация между разделами.
- Кнопка Explore My Projects.
- Отображение четырёх проектов.
- Ссылка на Telegram.
- Наличие раздела Privacy.
- Адаптивность сайта при ширине экрана 375 px.

Однако успешное прохождение функциональных тестов не гарантирует полную безопасность, доступность и отсутствие ошибок.

### 2. Дополнительные тесты

| ID | Test | Expected result | Priority |
|---|---|---|---|
| AT-01 | Language persistence | Выбранный язык сохраняется после перезагрузки | High |
| AT-02 | Keyboard navigation | Все интерактивные элементы доступны через Tab | High |
| AT-03 | Back to top | Кнопка возвращает пользователя к началу страницы | Medium |
| AT-04 | Language labels | Корректное отображение KZ / КЗ | Medium |
| AT-05 | Responsive design | Нет горизонтальной прокрутки и обрезанного текста | High |
| AT-06 | HTTPS | Сайт открывается через защищённое соединение | High |
| AT-07 | Privacy inspection | Нет паролей, токенов и конфиденциальных данных | High |
| AT-08 | Color contrast | Текст хорошо читается на розовом фоне | Medium |
| AT-09 | Cross-browser testing | Сайт работает в Chrome и Safari | High |
| AT-10 | Broken links | Все ссылки ведут к нужным ресурсам | High |
| AT-11 | HTML language attribute | Атрибут `lang` меняется при переключении языка | Medium |
| AT-12 | Independent user testing | Другой пользователь может пользоваться сайтом без помощи разработчика | High |

### 3. Рекомендации по безопасности

Поскольку сайт представляет собой статическое портфолио без авторизации и базы данных, необходимо уделить особое внимание конфиденциальности, безопасному подключению HTTPS, отсутствию секретных данных в публичном репозитории и безопасной обработке внешних ссылок.

### 4. Заключение

Первая итерация успешно прошла все 12 заявленных ручных тестов. Дополнительные проверки AT-01 — AT-05 уже получили статус PASS по предоставленным результатам второй итерации.

Оставшиеся проверки необходимо выполнить перед финальным релизом, включая тестирование опубликованного сайта на InfinityFree.

Результаты следует задокументировать в `docs/tests.csv` и `docs/04_testing.md`. Статус PASS должен присваиваться только фактически выполненным проверкам.

Анализ основан на сообщённых студентом результатах тестирования, а не на независимом запуске сайта.

## Output used

The test recommendations provide a checklist for final verification. The original visual statistics card is transcribed as plain text above.

## Problems and limitations

Manual checks do not establish complete accessibility or security. The second iteration reports support the five additional checks at a basic level; exhaustive keyboard and responsive coverage still requires verification.

## Changes

No source-code changes were made during this exchange. Additional checks are proposed for final verification.

## Verification

Student-reported results: 12 first-iteration and 5 second-iteration checks passed. Remaining checks are pending. See `docs/tests.csv` and `docs/04_testing.md` for recorded results.
