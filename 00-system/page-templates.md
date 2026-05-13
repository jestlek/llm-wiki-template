# Шаблоны страниц

Копируй нужный шаблон при создании новых Markdown-страниц. Заменяй `TBD` конкретным содержанием.

## Raw-источник в Markdown

Файл до ingest: `raw/YYYY-MM-DD-short-title.md`

Используй этот шаблон только если сам источник изначально создается как Markdown. Для PDF, DOCX, XLSX, TXT и других готовых файлов не создавай Markdown-копию перед ingest.

```markdown
---
type: raw-source
status: active
created: YYYY-MM-DD
source_date: YYYY-MM-DD
origin: TBD
author: TBD
reliability: unknown
tags: []
---

# Название источника

## Метаданные

- Источник: TBD
- Автор: TBD
- Дата источника: TBD
- Дата добавления: TBD
- Контекст добавления: TBD

## Содержимое

TBD
```

## Summary источника

Файл: `wiki/sources/YYYY-MM-DD-short-title.md`

```markdown
---
type: source-summary
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - ../../sources/YYYY-MM-DD-short-title.ext
tags: []
---

# Название источника

## Метаданные источника

- Source-файл: ../../sources/YYYY-MM-DD-short-title.ext
- Формат: TBD
- Способ чтения: TBD
- Статус читаемости: readable / partially-readable / unreadable
- Дата источника: TBD
- Надежность: unknown

## Короткое резюме

TBD

## Ключевые факты

- TBD

## Сущности

- TBD

## Концепты

- TBD

## Решения

- TBD

## Вопросы и пробелы

- TBD

## Противоречия

- TBD

## Связанные страницы

- TBD
```

## Концепт

Файл: `wiki/concepts/concept-name.md`

```markdown
---
type: concept
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# Название концепта

## Определение

TBD

## Почему это важно

TBD

## Что известно

- TBD

## Выводы

- TBD

## Связанные сущности

- TBD

## Связанные концепты

- TBD

## Источники

- TBD

## Открытые вопросы

- TBD
```

## Сущность

Файл: `wiki/entities/entity-name.md`

```markdown
---
type: entity
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# Название сущности

## Что это

TBD

## Роль в проекте

TBD

## Связи

- TBD

## Важные факты

- TBD

## История изменений

- TBD

## Источники

- TBD

## Открытые вопросы

- TBD
```

## Решение

Файл: `wiki/decisions/YYYY-MM-DD-decision-title.md`

```markdown
---
type: decision
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
decision_date: YYYY-MM-DD
sources: []
tags: []
---

# Решение: TBD

## Статус

Принято / предложено / отменено / заменено.

## Контекст

TBD

## Решение

TBD

## Причины

- TBD

## Альтернативы

- TBD

## Последствия

- TBD

## Связанные страницы

- TBD

## Источники

- TBD
```

## Рабочий процесс

Файл: `wiki/workflows/workflow-name.md`

```markdown
---
type: workflow
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# Название процесса

## Когда использовать

TBD

## Входы

- TBD

## Шаги

1. TBD

## Выходы

- TBD

## Проверки качества

- TBD

## Связанные страницы

- TBD
```

## Вопрос

Файл: `wiki/questions/question-title.md`

```markdown
---
type: question
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# Вопрос: TBD

## Формулировка

TBD

## Почему важно

TBD

## Что уже известно

- TBD

## Гипотезы

- TBD

## Какие источники нужны

- TBD

## Следующее действие

TBD
```

## Review

Файл: `wiki/reviews/YYYY-MM-DD-topic-review.md`

```markdown
---
type: review
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---

# Review: TBD

## Резюме

TBD

## Покрытие

- Страницы: TBD
- Источники: TBD

## Устойчивые выводы

- TBD

## Противоречия

- TBD

## Пробелы

- TBD

## Рекомендуемые следующие действия

- TBD
```
