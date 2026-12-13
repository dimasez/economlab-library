# Карта соответствий интеллектуального капитала каталогу EL

Релиз **v0.3** · 13.12.2026 · направление 01. Основание: v0.2 (коммит `275700e62f4ff1682f7b83925a9d36e4f23f6c54`) и новое поступление [SRC-118](../SOURCES.md#src-118), [PKG-014](packages/PKG-014.md). Сохранены предыдущие идентификаторы и смысловые карты; внесены локальные дополнения. Извлечён текст трактата (175 348 символов); изучены структура всех девяти глав, выводы и авторские рефлексии, выборочно подробно главы 3–9. Схемы, формулы, SQL, внешние ссылки, исторические сведения и редакционные права не прошли сплошную проверку. Аналитическая реконструкция и кандидаты, не утверждённый канон; закрытые локаторы остаются в служебном индексе.

[Регламент](README.md) · [Реестр SRC](../SOURCES.md) · [Карта знаний](KNOWLEDGE-MAP.md) · [Каталог-связи](CATALOG-MAPPING.md) · [Генезис](GENESIS-MAP.md) · [Пробелы](GAPS.md) · [Срез v0.1](reports/2026-12-13.md).

## Принцип использования

Все **20 направлений** взяты из [CATALOG.md](../../CATALOG.md) без изменения названий, идентификаторов, приоритетов или границ портфеля. Карта отвечает на вопрос, с какими источниками и узлами начинать работу над конкретным пособием. Основные источники — наиболее прямые по текущей инвентаризации; дополнительные — контекст, примеры, исторические или эмпирические основания. Это не рейтинг качества, не библиография готовой книги и не утверждение, что исходники разрешено публиковать. Там, где перечислены ограниченные записи, доступ только через защищённый архив и разрешение. Степень обеспеченности — качественная аналитическая оценка, не пересчёт баллов зрелости каталога.

## Сводная маршрутизация

| EL | Направление | Основные SRC | Узлы | Оценка обеспеченности |
|---|---|---|---|---|
| [EL-01](#el-01) | Логика мышления | [SRC-011](../SOURCES.md#src-011), [SRC-012](../SOURCES.md#src-012), [SRC-019](../SOURCES.md#src-019), [SRC-099](../SOURCES.md#src-099), [SRC-056](../SOURCES.md#src-056), [SRC-118](../SOURCES.md#src-118) | [KM-04](KNOWLEDGE-MAP.md#km-04), [KM-05](KNOWLEDGE-MAP.md#km-05), [KM-06](KNOWLEDGE-MAP.md#km-06), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-27](KNOWLEDGE-MAP.md#km-27), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-40](KNOWLEDGE-MAP.md#km-40) | Сильная практическая база; формальная строгость требует проверки |
| [EL-02](#el-02) | Модельное мышление | [SRC-001](../SOURCES.md#src-001), [SRC-022](../SOURCES.md#src-022), [SRC-026](../SOURCES.md#src-026), [SRC-081](../SOURCES.md#src-081), [SRC-115](../SOURCES.md#src-115), [SRC-118](../SOURCES.md#src-118) | [KM-02](KNOWLEDGE-MAP.md#km-02), [KM-03](KNOWLEDGE-MAP.md#km-03), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-34](KNOWLEDGE-MAP.md#km-34), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42) | Сильная база разных контекстов; необходим единый язык |
| [EL-03](#el-03) | Системное мышление | [SRC-001](../SOURCES.md#src-001), [SRC-026](../SOURCES.md#src-026), [SRC-021](../SOURCES.md#src-021), [SRC-029](../SOURCES.md#src-029), [SRC-081](../SOURCES.md#src-081), [SRC-059](../SOURCES.md#src-059) | [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42) | Сильная структурная часть; динамику нужно развить |
| [EL-04](#el-04) | Онтология для практиков | [SRC-001](../SOURCES.md#src-001), [SRC-012](../SOURCES.md#src-012), [SRC-026](../SOURCES.md#src-026), [SRC-029](../SOURCES.md#src-029), [SRC-021](../SOURCES.md#src-021), [SRC-081](../SOURCES.md#src-081), [SRC-118](../SOURCES.md#src-118) | [KM-04](KNOWLEDGE-MAP.md#km-04), [KM-06](KNOWLEDGE-MAP.md#km-06), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41) | Выраженные различения; формализация ещё предстоит |
| [EL-05](#el-05) | Мышление в условиях неопределённости | [SRC-103](../SOURCES.md#src-103), [SRC-104](../SOURCES.md#src-104), [SRC-101](../SOURCES.md#src-101), [SRC-102](../SOURCES.md#src-102), [SRC-085](../SOURCES.md#src-085), [SRC-087](../SOURCES.md#src-087), [SRC-115](../SOURCES.md#src-115) | [KM-05](KNOWLEDGE-MAP.md#km-05), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-35](KNOWLEDGE-MAP.md#km-35), [KM-38](KNOWLEDGE-MAP.md#km-38) | Хорошие задачи выбора; вероятность и исследовательская проверка неполны |
| [EL-06](#el-06) | Основы экономики и бизнеса | [SRC-057](../SOURCES.md#src-057), [SRC-058](../SOURCES.md#src-058), [SRC-011](../SOURCES.md#src-011), [SRC-012](../SOURCES.md#src-012), [SRC-013](../SOURCES.md#src-013), [SRC-015](../SOURCES.md#src-015), [SRC-016](../SOURCES.md#src-016), [SRC-017](../SOURCES.md#src-017), [SRC-018](../SOURCES.md#src-018), [SRC-019](../SOURCES.md#src-019), [SRC-021](../SOURCES.md#src-021), [SRC-022](../SOURCES.md#src-022), [SRC-023](../SOURCES.md#src-023), [SRC-024](../SOURCES.md#src-024), [SRC-025](../SOURCES.md#src-025), [SRC-026](../SOURCES.md#src-026), [SRC-027](../SOURCES.md#src-027), [SRC-028](../SOURCES.md#src-028), [SRC-029](../SOURCES.md#src-029), [SRC-031](../SOURCES.md#src-031), [SRC-032](../SOURCES.md#src-032), [SRC-056](../SOURCES.md#src-056) | [KM-01](KNOWLEDGE-MAP.md#km-01), [KM-02](KNOWLEDGE-MAP.md#km-02), [KM-04](KNOWLEDGE-MAP.md#km-04), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-11](KNOWLEDGE-MAP.md#km-11), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-27](KNOWLEDGE-MAP.md#km-27), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-41](KNOWLEDGE-MAP.md#km-41) | Следующий приоритет по ранее согласованной дорожной карте; богатый материал, не готовая книга |
| [EL-07](#el-07) | Введение в корпоративные финансы | [SRC-013](../SOURCES.md#src-013), [SRC-015](../SOURCES.md#src-015), [SRC-023](../SOURCES.md#src-023), [SRC-024](../SOURCES.md#src-024), [SRC-025](../SOURCES.md#src-025), [SRC-033](../SOURCES.md#src-033), [SRC-034](../SOURCES.md#src-034), [SRC-085](../SOURCES.md#src-085) | [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-39](KNOWLEDGE-MAP.md#km-39), [KM-41](KNOWLEDGE-MAP.md#km-41) | Сильные учебные примеры; обязательна терминологическая и расчётная проверка |
| [EL-08](#el-08) | Финансовое моделирование бизнеса | [SRC-024](../SOURCES.md#src-024), [SRC-027](../SOURCES.md#src-027), [SRC-085](../SOURCES.md#src-085), [SRC-033](../SOURCES.md#src-033), [SRC-034](../SOURCES.md#src-034), [SRC-076](../SOURCES.md#src-076) | [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-39](KNOWLEDGE-MAP.md#km-39) | Много практических моделей; электронные расчёты не валидированы |
| [EL-09](#el-09) | Экономика инвестиций | [SRC-085](../SOURCES.md#src-085), [SRC-076](../SOURCES.md#src-076), [SRC-004](../SOURCES.md#src-004) | [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-38](KNOWLEDGE-MAP.md#km-38), [KM-39](KNOWLEDGE-MAP.md#km-39) | Частичный фундамент; требуется самостоятельное наполнение |
| [EL-10](#el-10) | От компании к рынку капитала | [SRC-005](../SOURCES.md#src-005), [SRC-085](../SOURCES.md#src-085), [SRC-076](../SOURCES.md#src-076) | [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-39](KNOWLEDGE-MAP.md#km-39) | Недостаточная база для самостоятельного пособия |
| [EL-11](#el-11) | Бизнес-анализ | [SRC-016](../SOURCES.md#src-016), [SRC-027](../SOURCES.md#src-027), [SRC-021](../SOURCES.md#src-021), [SRC-026](../SOURCES.md#src-026), [SRC-028](../SOURCES.md#src-028), [SRC-031](../SOURCES.md#src-031), [SRC-083](../SOURCES.md#src-083), [SRC-118](../SOURCES.md#src-118) | [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-38](KNOWLEDGE-MAP.md#km-38), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42) | Хорошие модели анализа; отдельное раннее пособие необходимо найти |
| [EL-12](#el-12) | Бизнес-моделирование | [SRC-016](../SOURCES.md#src-016), [SRC-017](../SOURCES.md#src-017), [SRC-027](../SOURCES.md#src-027), [SRC-083](../SOURCES.md#src-083), [SRC-069](../SOURCES.md#src-069), [SRC-074](../SOURCES.md#src-074), [SRC-075](../SOURCES.md#src-075), [SRC-076](../SOURCES.md#src-076) | [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-38](KNOWLEDGE-MAP.md#km-38) | Сильная база; требуется проверить отношения и кейсы |
| [EL-13](#el-13) | Процессное мышление и BPMN | [SRC-021](../SOURCES.md#src-021), [SRC-035](../SOURCES.md#src-035), [SRC-031](../SOURCES.md#src-031), [SRC-036](../SOURCES.md#src-036) | [KM-03](KNOWLEDGE-MAP.md#km-03), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-42](KNOWLEDGE-MAP.md#km-42) | Практика существует; формальная спецификация — блокер |
| [EL-14](#el-14) | Метрики и управленческая аналитика | [SRC-018](../SOURCES.md#src-018), [SRC-028](../SOURCES.md#src-028), [SRC-029](../SOURCES.md#src-029), [SRC-082](../SOURCES.md#src-082), [SRC-086](../SOURCES.md#src-086), [SRC-085](../SOURCES.md#src-085), [SRC-118](../SOURCES.md#src-118) | [KM-06](KNOWLEDGE-MAP.md#km-06), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-25](KNOWLEDGE-MAP.md#km-25), [KM-29](KNOWLEDGE-MAP.md#km-29), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42) | Одна из наиболее обеспеченных линий; паспорта и расчёты требуют сверки |
| [EL-15](#el-15) | Стратегическое мышление | [SRC-017](../SOURCES.md#src-017), [SRC-030](../SOURCES.md#src-030), [SRC-083](../SOURCES.md#src-083), [SRC-076](../SOURCES.md#src-076), [SRC-031](../SOURCES.md#src-031) | [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-38](KNOWLEDGE-MAP.md#km-38), [KM-39](KNOWLEDGE-MAP.md#km-39) | Фрагментарная база; не публиковать коммерческие кейсы |
| [EL-16](#el-16) | Экономика технологического проекта | [SRC-004](../SOURCES.md#src-004), [SRC-081](../SOURCES.md#src-081), [SRC-082](../SOURCES.md#src-082), [SRC-083](../SOURCES.md#src-083), [SRC-084](../SOURCES.md#src-084), [SRC-085](../SOURCES.md#src-085), [SRC-086](../SOURCES.md#src-086), [SRC-087](../SOURCES.md#src-087) | [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-25](KNOWLEDGE-MAP.md#km-25), [KM-30](KNOWLEDGE-MAP.md#km-30), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-39](KNOWLEDGE-MAP.md#km-39) | Публичная редакция 1.2.1 по корневому каталогу; архивная версия требует сверки |
| [EL-17](#el-17) | Основы управления проектами | [SRC-031](../SOURCES.md#src-031), [SRC-036](../SOURCES.md#src-036), [SRC-067](../SOURCES.md#src-067), [SRC-068](../SOURCES.md#src-068), [SRC-087](../SOURCES.md#src-087) | [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-29](KNOWLEDGE-MAP.md#km-29), [KM-30](KNOWLEDGE-MAP.md#km-30), [KM-31](KNOWLEDGE-MAP.md#km-31), [KM-38](KNOWLEDGE-MAP.md#km-38) | Практика школьных проектов; полнота проектного корпуса не установлена |
| [EL-18](#el-18) | Экономическая эффективность инженерных решений | [SRC-059](../SOURCES.md#src-059), [SRC-060](../SOURCES.md#src-060), [SRC-061](../SOURCES.md#src-061), [SRC-063](../SOURCES.md#src-063), [SRC-064](../SOURCES.md#src-064), [SRC-066](../SOURCES.md#src-066), [SRC-084](../SOURCES.md#src-084) | [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-25](KNOWLEDGE-MAP.md#km-25) | Выраженный собственный корпус; необходима независимая проверка шкалы и эффектов |
| [EL-19](#el-19) | Основы аналитической и исследовательской работы | [SRC-014](../SOURCES.md#src-014), [SRC-002](../SOURCES.md#src-002), [SRC-094](../SOURCES.md#src-094), [SRC-114](../SOURCES.md#src-114), [SRC-115](../SOURCES.md#src-115), [SRC-116](../SOURCES.md#src-116), [SRC-117](../SOURCES.md#src-117), [SRC-087](../SOURCES.md#src-087) | [KM-05](KNOWLEDGE-MAP.md#km-05), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-27](KNOWLEDGE-MAP.md#km-27), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-29](KNOWLEDGE-MAP.md#km-29), [KM-35](KNOWLEDGE-MAP.md#km-35), [KM-36](KNOWLEDGE-MAP.md#km-36), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41) | Богатая основа исследовательских вопросов; причинная эффективность не установлена |
| [EL-20](#el-20) | Интеллектуальная работа с искусственным интеллектом | [SRC-075](../SOURCES.md#src-075), [SRC-095](../SOURCES.md#src-095), [SRC-002](../SOURCES.md#src-002), [SRC-001](../SOURCES.md#src-001), [SRC-006](../SOURCES.md#src-006) | [KM-02](KNOWLEDGE-MAP.md#km-02), [KM-03](KNOWLEDGE-MAP.md#km-03), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-31](KNOWLEDGE-MAP.md#km-31), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-34](KNOWLEDGE-MAP.md#km-34), [KM-35](KNOWLEDGE-MAP.md#km-35), [KM-36](KNOWLEDGE-MAP.md#km-36), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-42](KNOWLEDGE-MAP.md#km-42) | Накопленная практика и гипотеза производительности; стандартизация не завершена |

## Паспорта маршрутов

### EL-01

**Логика мышления. Как рассуждать непротиворечиво и делать обоснованные выводы**

Каталожный slug: `logic-of-thinking`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 03,06 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Сильная практическая база; формальная строгость требует проверки.

- Основные источники: [SRC-011](../SOURCES.md#src-011), [SRC-012](../SOURCES.md#src-012), [SRC-019](../SOURCES.md#src-019), [SRC-099](../SOURCES.md#src-099), [SRC-056](../SOURCES.md#src-056), [SRC-118](../SOURCES.md#src-118).
- Дополнительные материалы: [SRC-001](../SOURCES.md#src-001), [SRC-058](../SOURCES.md#src-058), [SRC-094](../SOURCES.md#src-094), [SRC-113](../SOURCES.md#src-113).
- Тематические узлы: [KM-04](KNOWLEDGE-MAP.md#km-04), [KM-05](KNOWLEDGE-MAP.md#km-05), [KM-06](KNOWLEDGE-MAP.md#km-06), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-27](KNOWLEDGE-MAP.md#km-27), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-40](KNOWLEDGE-MAP.md#km-40).
- Практический результат следующего содержательного цикла: Словарь понятий, формы суждений и вывода, определения и контрпримеры; набор задач с проверенными ответами. Не смешивать речевое мастерство с логикой.
- Пробелы и обязательные проверки: [GAP-02](GAPS.md#gap-02), [GAP-05](GAPS.md#gap-05), [GAP-07](GAPS.md#gap-07), [GAP-17](GAPS.md#gap-17), [GAP-19](GAPS.md#gap-19), [GAP-32](GAPS.md#gap-32), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 3–6 (формальная логика и онтология). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-02

**Модельное мышление. Реальность, знак, модель**

Каталожный slug: `model-based-thinking`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 02,04,06 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Сильная база разных контекстов; необходим единый язык.

- Основные источники: [SRC-001](../SOURCES.md#src-001), [SRC-022](../SOURCES.md#src-022), [SRC-026](../SOURCES.md#src-026), [SRC-081](../SOURCES.md#src-081), [SRC-115](../SOURCES.md#src-115), [SRC-118](../SOURCES.md#src-118).
- Дополнительные материалы: [SRC-011](../SOURCES.md#src-011), [SRC-021](../SOURCES.md#src-021), [SRC-043](../SOURCES.md#src-043), [SRC-054](../SOURCES.md#src-054), [SRC-069](../SOURCES.md#src-069), [SRC-075](../SOURCES.md#src-075), [SRC-082](../SOURCES.md#src-082).
- Тематические узлы: [KM-02](KNOWLEDGE-MAP.md#km-02), [KM-03](KNOWLEDGE-MAP.md#km-03), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-34](KNOWLEDGE-MAP.md#km-34), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42).
- Практический результат следующего содержательного цикла: Согласованная модель реальность–знак–модель, упражнения перевода между языками и проверки допущений, задания ближнего/дальнего переноса.
- Пробелы и обязательные проверки: [GAP-01](GAPS.md#gap-01), [GAP-06](GAPS.md#gap-06), [GAP-17](GAPS.md#gap-17), [GAP-18](GAPS.md#gap-18), [GAP-21](GAPS.md#gap-21), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-03

**Системное мышление. Как видеть часть, целое и взаимосвязи**

Каталожный slug: `systems-thinking`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 04 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Сильная структурная часть; динамику нужно развить.

- Основные источники: [SRC-001](../SOURCES.md#src-001), [SRC-026](../SOURCES.md#src-026), [SRC-021](../SOURCES.md#src-021), [SRC-029](../SOURCES.md#src-029), [SRC-081](../SOURCES.md#src-081), [SRC-059](../SOURCES.md#src-059).
- Дополнительные материалы: [SRC-018](../SOURCES.md#src-018), [SRC-057](../SOURCES.md#src-057), [SRC-067](../SOURCES.md#src-067), [SRC-060](../SOURCES.md#src-060), [SRC-082](../SOURCES.md#src-082), [SRC-118](../SOURCES.md#src-118).
- Тематические узлы: [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42).
- Практический результат следующего содержательного цикла: Границы системы, часть–целое, уровни, связи, состояния и изменения; обратная связь, динамика и проверенные межпредметные кейсы.
- Пробелы и обязательные проверки: [GAP-08](GAPS.md#gap-08), [GAP-14](GAPS.md#gap-14), [GAP-16](GAPS.md#gap-16), [GAP-18](GAPS.md#gap-18), [GAP-28](GAPS.md#gap-28), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-04

**Онтология для практиков. Как разобраться в устройстве сложного мира**

Каталожный slug: `practical-ontology`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 03,04 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Выраженные различения; формализация ещё предстоит.

- Основные источники: [SRC-001](../SOURCES.md#src-001), [SRC-012](../SOURCES.md#src-012), [SRC-026](../SOURCES.md#src-026), [SRC-029](../SOURCES.md#src-029), [SRC-021](../SOURCES.md#src-021), [SRC-081](../SOURCES.md#src-081), [SRC-118](../SOURCES.md#src-118).
- Дополнительные материалы: [SRC-018](../SOURCES.md#src-018), [SRC-023](../SOURCES.md#src-023), [SRC-057](../SOURCES.md#src-057), [SRC-099](../SOURCES.md#src-099), [SRC-082](../SOURCES.md#src-082).
- Тематические узлы: [KM-04](KNOWLEDGE-MAP.md#km-04), [KM-06](KNOWLEDGE-MAP.md#km-06), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41).
- Практический результат следующего содержательного цикла: Словарь типов сущностей и отношений, объектные карты, основания деления, примеры ошибок границы; нотации и правила перевода моделей.
- Пробелы и обязательные проверки: [GAP-02](GAPS.md#gap-02), [GAP-07](GAPS.md#gap-07), [GAP-08](GAPS.md#gap-08), [GAP-11](GAPS.md#gap-11), [GAP-16](GAPS.md#gap-16), [GAP-32](GAPS.md#gap-32), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 3–6 (формальная логика и онтология). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-05

**Мышление в условиях неопределённости. От предположения к обоснованному решению**

Каталожный slug: `thinking-under-uncertainty`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 03,04,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Хорошие задачи выбора; вероятность и исследовательская проверка неполны.

- Основные источники: [SRC-103](../SOURCES.md#src-103), [SRC-104](../SOURCES.md#src-104), [SRC-101](../SOURCES.md#src-101), [SRC-102](../SOURCES.md#src-102), [SRC-085](../SOURCES.md#src-085), [SRC-087](../SOURCES.md#src-087), [SRC-115](../SOURCES.md#src-115).
- Дополнительные материалы: [SRC-019](../SOURCES.md#src-019), [SRC-077](../SOURCES.md#src-077), [SRC-113](../SOURCES.md#src-113), [SRC-084](../SOURCES.md#src-084).
- Тематические узлы: [KM-05](KNOWLEDGE-MAP.md#km-05), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-35](KNOWLEDGE-MAP.md#km-35), [KM-38](KNOWLEDGE-MAP.md#km-38).
- Практический результат следующего содержательного цикла: Задачи выбора, сценарии, вероятностное рассуждение, чувствительность, альтернативные причины и проверка гипотез.
- Пробелы и обязательные проверки: [GAP-07](GAPS.md#gap-07), [GAP-09](GAPS.md#gap-09), [GAP-19](GAPS.md#gap-19), [GAP-21](GAPS.md#gap-21).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-06

**Основы экономики и бизнеса. Экономика как язык понимания реальности**

Каталожный slug: `economics-and-business`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 02,03,04,05,06,07 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Следующий приоритет по ранее согласованной дорожной карте; богатый материал, не готовая книга.

- Основные источники: [SRC-057](../SOURCES.md#src-057), [SRC-058](../SOURCES.md#src-058), [SRC-011](../SOURCES.md#src-011), [SRC-012](../SOURCES.md#src-012), [SRC-013](../SOURCES.md#src-013), [SRC-015](../SOURCES.md#src-015), [SRC-016](../SOURCES.md#src-016), [SRC-017](../SOURCES.md#src-017), [SRC-018](../SOURCES.md#src-018), [SRC-019](../SOURCES.md#src-019), [SRC-021](../SOURCES.md#src-021), [SRC-022](../SOURCES.md#src-022), [SRC-023](../SOURCES.md#src-023), [SRC-024](../SOURCES.md#src-024), [SRC-025](../SOURCES.md#src-025), [SRC-026](../SOURCES.md#src-026), [SRC-027](../SOURCES.md#src-027), [SRC-028](../SOURCES.md#src-028), [SRC-029](../SOURCES.md#src-029), [SRC-031](../SOURCES.md#src-031), [SRC-032](../SOURCES.md#src-032), [SRC-056](../SOURCES.md#src-056).
- Дополнительные материалы: [SRC-040](../SOURCES.md#src-040), [SRC-044](../SOURCES.md#src-044), [SRC-045](../SOURCES.md#src-045), [SRC-050](../SOURCES.md#src-050), [SRC-051](../SOURCES.md#src-051), [SRC-053](../SOURCES.md#src-053), [SRC-054](../SOURCES.md#src-054), [SRC-069](../SOURCES.md#src-069), [SRC-073](../SOURCES.md#src-073), [SRC-076](../SOURCES.md#src-076), [SRC-088](../SOURCES.md#src-088), [SRC-092](../SOURCES.md#src-092), [SRC-093](../SOURCES.md#src-093), [SRC-105](../SOURCES.md#src-105), [SRC-118](../SOURCES.md#src-118).
- Тематические узлы: [KM-01](KNOWLEDGE-MAP.md#km-01), [KM-02](KNOWLEDGE-MAP.md#km-02), [KM-04](KNOWLEDGE-MAP.md#km-04), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-11](KNOWLEDGE-MAP.md#km-11), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-27](KNOWLEDGE-MAP.md#km-27), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-41](KNOWLEDGE-MAP.md#km-41).
- Практический результат следующего содержательного цикла: Согласовать траекторию понятий и сквозные кейсы по двум сезонам НГУ, школьному учебнику и задачам. Раздельно определить целевые аудитории, обязательные операции, главы, критерии проверки и границы упрощения.
- Пробелы и обязательные проверки: [GAP-01](GAPS.md#gap-01), [GAP-05](GAPS.md#gap-05), [GAP-06](GAPS.md#gap-06), [GAP-10](GAPS.md#gap-10), [GAP-11](GAPS.md#gap-11), [GAP-12](GAPS.md#gap-12), [GAP-17](GAPS.md#gap-17), [GAP-18](GAPS.md#gap-18), [GAP-23](GAPS.md#gap-23), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-07

**Введение в корпоративные финансы. Как устроена финансовая реальность компании**

Каталожный slug: `corporate-finance`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 05,06 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Сильные учебные примеры; обязательна терминологическая и расчётная проверка.

- Основные источники: [SRC-013](../SOURCES.md#src-013), [SRC-015](../SOURCES.md#src-015), [SRC-023](../SOURCES.md#src-023), [SRC-024](../SOURCES.md#src-024), [SRC-025](../SOURCES.md#src-025), [SRC-033](../SOURCES.md#src-033), [SRC-034](../SOURCES.md#src-034), [SRC-085](../SOURCES.md#src-085).
- Дополнительные материалы: [SRC-045](../SOURCES.md#src-045), [SRC-050](../SOURCES.md#src-050), [SRC-057](../SOURCES.md#src-057), [SRC-092](../SOURCES.md#src-092), [SRC-097](../SOURCES.md#src-097), [SRC-027](../SOURCES.md#src-027), [SRC-118](../SOURCES.md#src-118).
- Тематические узлы: [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-39](KNOWLEDGE-MAP.md#km-39), [KM-41](KNOWLEDGE-MAP.md#km-41).
- Практический результат следующего содержательного цикла: Активы/источники, финансовый результат, денежный поток, оборот и доходность; стоимость капитала в согласованных границах. Проверяемые отчёты и операции.
- Пробелы и обязательные проверки: [GAP-10](GAPS.md#gap-10), [GAP-11](GAPS.md#gap-11), [GAP-12](GAPS.md#gap-12), [GAP-19](GAPS.md#gap-19), [GAP-29](GAPS.md#gap-29), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-08

**Финансовое моделирование бизнеса. От экономической реальности к финансовой модели**

Каталожный slug: `financial-modeling`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 05,08 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Много практических моделей; электронные расчёты не валидированы.

- Основные источники: [SRC-024](../SOURCES.md#src-024), [SRC-027](../SOURCES.md#src-027), [SRC-085](../SOURCES.md#src-085), [SRC-033](../SOURCES.md#src-033), [SRC-034](../SOURCES.md#src-034), [SRC-076](../SOURCES.md#src-076).
- Дополнительные материалы: [SRC-042](../SOURCES.md#src-042), [SRC-043](../SOURCES.md#src-043), [SRC-050](../SOURCES.md#src-050), [SRC-054](../SOURCES.md#src-054), [SRC-055](../SOURCES.md#src-055), [SRC-078](../SOURCES.md#src-078), [SRC-079](../SOURCES.md#src-079), [SRC-092](../SOURCES.md#src-092).
- Тематические узлы: [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-39](KNOWLEDGE-MAP.md#km-39).
- Практический результат следующего содержательного цикла: Взаимосвязанные формы, сценарии, допущения, чувствительность и физические ограничения. Эталонные таблицы с проверкой формул.
- Пробелы и обязательные проверки: [GAP-10](GAPS.md#gap-10), [GAP-11](GAPS.md#gap-11), [GAP-12](GAPS.md#gap-12), [GAP-15](GAPS.md#gap-15), [GAP-20](GAPS.md#gap-20), [GAP-23](GAPS.md#gap-23).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-09

**Экономика инвестиций. Стоимость денег, доходность и риск**

Каталожный slug: `investment-economics`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 05,08,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Частичный фундамент; требуется самостоятельное наполнение.

- Основные источники: [SRC-085](../SOURCES.md#src-085), [SRC-076](../SOURCES.md#src-076), [SRC-004](../SOURCES.md#src-004).
- Дополнительные материалы: [SRC-077](../SOURCES.md#src-077), [SRC-057](../SOURCES.md#src-057), [SRC-005](../SOURCES.md#src-005), [SRC-103](../SOURCES.md#src-103).
- Тематические узлы: [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-38](KNOWLEDGE-MAP.md#km-38), [KM-39](KNOWLEDGE-MAP.md#km-39).
- Практический результат следующего содержательного цикла: Временная стоимость денег, денежные потоки, NPV/IRR и ограничения, риск, сравнение альтернатив, инвестиционные кейсы. Условное голосование не считать инвестиционным анализом.
- Пробелы и обязательные проверки: [GAP-03](GAPS.md#gap-03), [GAP-09](GAPS.md#gap-09), [GAP-10](GAPS.md#gap-10), [GAP-12](GAPS.md#gap-12), [GAP-29](GAPS.md#gap-29).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-10

**От компании к рынку капитала. Как бизнес становится инвестиционным активом**

Каталожный slug: `capital-markets`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 05,08,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Недостаточная база для самостоятельного пособия.

- Основные источники: [SRC-005](../SOURCES.md#src-005), [SRC-085](../SOURCES.md#src-085), [SRC-076](../SOURCES.md#src-076).
- Дополнительные материалы: [SRC-057](../SOURCES.md#src-057), [SRC-004](../SOURCES.md#src-004), [SRC-077](../SOURCES.md#src-077).
- Тематические узлы: [KM-14](KNOWLEDGE-MAP.md#km-14), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-39](KNOWLEDGE-MAP.md#km-39).
- Практический результат следующего содержательного цикла: Маршрут от модели компании к финансированию, инструментам, инвесторам и публичному рынку, нормативные и экспертные основания; не имитировать готовность по смежным материалам.
- Пробелы и обязательные проверки: [GAP-03](GAPS.md#gap-03), [GAP-11](GAPS.md#gap-11), [GAP-23](GAPS.md#gap-23), [GAP-29](GAPS.md#gap-29).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-11

**Бизнес-анализ. Как исследовать организацию и находить возможности развития**

Каталожный slug: `business-analysis`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 03,04,08 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Хорошие модели анализа; отдельное раннее пособие необходимо найти.

- Основные источники: [SRC-016](../SOURCES.md#src-016), [SRC-027](../SOURCES.md#src-027), [SRC-021](../SOURCES.md#src-021), [SRC-026](../SOURCES.md#src-026), [SRC-028](../SOURCES.md#src-028), [SRC-031](../SOURCES.md#src-031), [SRC-083](../SOURCES.md#src-083), [SRC-118](../SOURCES.md#src-118).
- Дополнительные материалы: [SRC-014](../SOURCES.md#src-014), [SRC-017](../SOURCES.md#src-017), [SRC-029](../SOURCES.md#src-029), [SRC-069](../SOURCES.md#src-069), [SRC-076](../SOURCES.md#src-076), [SRC-081](../SOURCES.md#src-081), [SRC-082](../SOURCES.md#src-082).
- Тематические узлы: [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-38](KNOWLEDGE-MAP.md#km-38), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42).
- Практический результат следующего содержательного цикла: Текущая и целевая системы, требования, проблемы, модели объектов и процессов, метрики, варианты улучшения; проверенные сквозные кейсы.
- Пробелы и обязательные проверки: [GAP-08](GAPS.md#gap-08), [GAP-13](GAPS.md#gap-13), [GAP-14](GAPS.md#gap-14), [GAP-16](GAPS.md#gap-16), [GAP-28](GAPS.md#gap-28), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-12

**Бизнес-моделирование. От создания ценности к архитектуре бизнеса**

Каталожный slug: `business-modeling`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 04,05,08 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Сильная база; требуется проверить отношения и кейсы.

- Основные источники: [SRC-016](../SOURCES.md#src-016), [SRC-017](../SOURCES.md#src-017), [SRC-027](../SOURCES.md#src-027), [SRC-083](../SOURCES.md#src-083), [SRC-069](../SOURCES.md#src-069), [SRC-074](../SOURCES.md#src-074), [SRC-075](../SOURCES.md#src-075), [SRC-076](../SOURCES.md#src-076).
- Дополнительные материалы: [SRC-051](../SOURCES.md#src-051), [SRC-093](../SOURCES.md#src-093), [SRC-079](../SOURCES.md#src-079), [SRC-084](../SOURCES.md#src-084), [SRC-056](../SOURCES.md#src-056).
- Тематические узлы: [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-38](KNOWLEDGE-MAP.md#km-38).
- Практический результат следующего содержательного цикла: Канва как онтология отношений, ценность, сегменты, каналы, плательщики, ресурсы и процессы, связь с финансовой моделью и трансформацией.
- Пробелы и обязательные проверки: [GAP-14](GAPS.md#gap-14), [GAP-15](GAPS.md#gap-15), [GAP-20](GAPS.md#gap-20), [GAP-23](GAPS.md#gap-23).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-13

**Процессное мышление и BPMN. Как увидеть движение внутри организации**

Каталожный slug: `process-modeling-bpmn`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 04,08 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Практика существует; формальная спецификация — блокер.

- Основные источники: [SRC-021](../SOURCES.md#src-021), [SRC-035](../SOURCES.md#src-035), [SRC-031](../SOURCES.md#src-031), [SRC-036](../SOURCES.md#src-036).
- Дополнительные материалы: [SRC-001](../SOURCES.md#src-001), [SRC-024](../SOURCES.md#src-024), [SRC-045](../SOURCES.md#src-045), [SRC-067](../SOURCES.md#src-067), [SRC-118](../SOURCES.md#src-118).
- Тематические узлы: [KM-03](KNOWLEDGE-MAP.md#km-03), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-15](KNOWLEDGE-MAP.md#km-15), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-42](KNOWLEDGE-MAP.md#km-42).
- Практический результат следующего содержательного цикла: Объекты и процессы, события, действия, шлюзы, pools/lanes, потоки, проверяемые BPMN-схемы и их отличие от календарных планов.
- Пробелы и обязательные проверки: [GAP-06](GAPS.md#gap-06), [GAP-16](GAPS.md#gap-16), [GAP-23](GAPS.md#gap-23), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-14

**Метрики и управленческая аналитика. Сначала понять, что существует. Затем измерять**

Каталожный slug: `metrics-and-analytics`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 04,05,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Одна из наиболее обеспеченных линий; паспорта и расчёты требуют сверки.

- Основные источники: [SRC-018](../SOURCES.md#src-018), [SRC-028](../SOURCES.md#src-028), [SRC-029](../SOURCES.md#src-029), [SRC-082](../SOURCES.md#src-082), [SRC-086](../SOURCES.md#src-086), [SRC-085](../SOURCES.md#src-085), [SRC-118](../SOURCES.md#src-118).
- Дополнительные материалы: [SRC-013](../SOURCES.md#src-013), [SRC-015](../SOURCES.md#src-015), [SRC-025](../SOURCES.md#src-025), [SRC-060](../SOURCES.md#src-060), [SRC-064](../SOURCES.md#src-064), [SRC-087](../SOURCES.md#src-087), [SRC-097](../SOURCES.md#src-097), [SRC-115](../SOURCES.md#src-115).
- Тематические узлы: [KM-06](KNOWLEDGE-MAP.md#km-06), [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-16](KNOWLEDGE-MAP.md#km-16), [KM-17](KNOWLEDGE-MAP.md#km-17), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-25](KNOWLEDGE-MAP.md#km-25), [KM-29](KNOWLEDGE-MAP.md#km-29), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-41](KNOWLEDGE-MAP.md#km-41), [KM-42](KNOWLEDGE-MAP.md#km-42).
- Практический результат следующего содержательного цикла: Онтология измерения, паспорт метрики, качественное свойство и количественная оценка, аддитивность, качество данных и решения на основании анализа.
- Пробелы и обязательные проверки: [GAP-08](GAPS.md#gap-08), [GAP-10](GAPS.md#gap-10), [GAP-12](GAPS.md#gap-12), [GAP-13](GAPS.md#gap-13), [GAP-14](GAPS.md#gap-14), [GAP-19](GAPS.md#gap-19), [GAP-21](GAPS.md#gap-21), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-15

**Стратегическое мышление. От видения будущего к системе управленческих решений**

Каталожный slug: `strategic-thinking`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 08,05 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Фрагментарная база; не публиковать коммерческие кейсы.

- Основные источники: [SRC-017](../SOURCES.md#src-017), [SRC-030](../SOURCES.md#src-030), [SRC-083](../SOURCES.md#src-083), [SRC-076](../SOURCES.md#src-076), [SRC-031](../SOURCES.md#src-031).
- Дополнительные материалы: [SRC-005](../SOURCES.md#src-005), [SRC-069](../SOURCES.md#src-069), [SRC-077](../SOURCES.md#src-077), [SRC-085](../SOURCES.md#src-085), [SRC-103](../SOURCES.md#src-103).
- Тематические узлы: [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-38](KNOWLEDGE-MAP.md#km-38), [KM-39](KNOWLEDGE-MAP.md#km-39).
- Практический результат следующего содержательного цикла: Конкурентные альтернативы, позиционирование, целевое состояние, ресурсы, исполнение и обратная связь; отдельные проверенные кейсы.
- Пробелы и обязательные проверки: [GAP-15](GAPS.md#gap-15), [GAP-20](GAPS.md#gap-20), [GAP-23](GAPS.md#gap-23), [GAP-28](GAPS.md#gap-28), [GAP-29](GAPS.md#gap-29).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-16

**Экономика технологического проекта. От идеи к жизнеспособному стартапу**

Каталожный slug: `technological-project-economics`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 07,04,05,08,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Публичная редакция 1.2.1 по корневому каталогу; архивная версия требует сверки.

- Основные источники: [SRC-004](../SOURCES.md#src-004), [SRC-081](../SOURCES.md#src-081), [SRC-082](../SOURCES.md#src-082), [SRC-083](../SOURCES.md#src-083), [SRC-084](../SOURCES.md#src-084), [SRC-085](../SOURCES.md#src-085), [SRC-086](../SOURCES.md#src-086), [SRC-087](../SOURCES.md#src-087).
- Дополнительные материалы: [SRC-059](../SOURCES.md#src-059), [SRC-060](../SOURCES.md#src-060), [SRC-061](../SOURCES.md#src-061), [SRC-064](../SOURCES.md#src-064), [SRC-066](../SOURCES.md#src-066), [SRC-067](../SOURCES.md#src-067), [SRC-069](../SOURCES.md#src-069), [SRC-076](../SOURCES.md#src-076), [SRC-005](../SOURCES.md#src-005).
- Тематические узлы: [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-18](KNOWLEDGE-MAP.md#km-18), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-20](KNOWLEDGE-MAP.md#km-20), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-25](KNOWLEDGE-MAP.md#km-25), [KM-30](KNOWLEDGE-MAP.md#km-30), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-39](KNOWLEDGE-MAP.md#km-39).
- Практический результат следующего содержательного цикла: Сначала миграция и QA публичной редакции без незаметной замены. Затем связь с лекциями и инженерным эффектом; проверяемые модели спроса, ценности, бизнеса, финансов и гипотез.
- Пробелы и обязательные проверки: [GAP-03](GAPS.md#gap-03), [GAP-12](GAPS.md#gap-12), [GAP-14](GAPS.md#gap-14), [GAP-15](GAPS.md#gap-15), [GAP-23](GAPS.md#gap-23), [GAP-30](GAPS.md#gap-30).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-17

**Основы управления проектами. От проблемы к управляемому результату**

Каталожный slug: `project-management`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 08,06 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Практика школьных проектов; полнота проектного корпуса не установлена.

- Основные источники: [SRC-031](../SOURCES.md#src-031), [SRC-036](../SOURCES.md#src-036), [SRC-067](../SOURCES.md#src-067), [SRC-068](../SOURCES.md#src-068), [SRC-087](../SOURCES.md#src-087).
- Дополнительные материалы: [SRC-005](../SOURCES.md#src-005), [SRC-061](../SOURCES.md#src-061), [SRC-062](../SOURCES.md#src-062), [SRC-076](../SOURCES.md#src-076), [SRC-077](../SOURCES.md#src-077), [SRC-103](../SOURCES.md#src-103).
- Тематические узлы: [KM-10](KNOWLEDGE-MAP.md#km-10), [KM-22](KNOWLEDGE-MAP.md#km-22), [KM-23](KNOWLEDGE-MAP.md#km-23), [KM-29](KNOWLEDGE-MAP.md#km-29), [KM-30](KNOWLEDGE-MAP.md#km-30), [KM-31](KNOWLEDGE-MAP.md#km-31), [KM-38](KNOWLEDGE-MAP.md#km-38).
- Практический результат следующего содержательного цикла: Результат, границы, стейкхолдеры, роли, работы, зависимости, риски, управление изменениями, план/факт. Различение проектного и образовательного результата.
- Пробелы и обязательные проверки: [GAP-15](GAPS.md#gap-15), [GAP-16](GAPS.md#gap-16), [GAP-24](GAPS.md#gap-24), [GAP-28](GAPS.md#gap-28).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-18

**Экономическая эффективность инженерных решений. Как измерить и обосновать ценность технологии**

Каталожный slug: `engineering-economics`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 04,05,08,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Выраженный собственный корпус; необходима независимая проверка шкалы и эффектов.

- Основные источники: [SRC-059](../SOURCES.md#src-059), [SRC-060](../SOURCES.md#src-060), [SRC-061](../SOURCES.md#src-061), [SRC-063](../SOURCES.md#src-063), [SRC-064](../SOURCES.md#src-064), [SRC-066](../SOURCES.md#src-066), [SRC-084](../SOURCES.md#src-084).
- Дополнительные материалы: [SRC-081](../SOURCES.md#src-081), [SRC-082](../SOURCES.md#src-082), [SRC-085](../SOURCES.md#src-085), [SRC-065](../SOURCES.md#src-065), [SRC-087](../SOURCES.md#src-087).
- Тематические узлы: [KM-07](KNOWLEDGE-MAP.md#km-07), [KM-08](KNOWLEDGE-MAP.md#km-08), [KM-12](KNOWLEDGE-MAP.md#km-12), [KM-13](KNOWLEDGE-MAP.md#km-13), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-21](KNOWLEDGE-MAP.md#km-21), [KM-24](KNOWLEDGE-MAP.md#km-24), [KM-25](KNOWLEDGE-MAP.md#km-25).
- Практический результат следующего содержательного цикла: Модель использующей системы, эффект технологии, база сравнения, измерение ресурсов, чистая выгода и затраты, уровень воздействия; отделить экономику пользователя от стартапа.
- Пробелы и обязательные проверки: [GAP-12](GAPS.md#gap-12), [GAP-14](GAPS.md#gap-14), [GAP-15](GAPS.md#gap-15), [GAP-21](GAPS.md#gap-21), [GAP-30](GAPS.md#gap-30).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

### EL-19

**Основы аналитической и исследовательской работы. От вопроса к доказательному выводу**

Каталожный slug: `analytical-research-work`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 09,03,06 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Богатая основа исследовательских вопросов; причинная эффективность не установлена.

- Основные источники: [SRC-014](../SOURCES.md#src-014), [SRC-002](../SOURCES.md#src-002), [SRC-094](../SOURCES.md#src-094), [SRC-114](../SOURCES.md#src-114), [SRC-115](../SOURCES.md#src-115), [SRC-116](../SOURCES.md#src-116), [SRC-117](../SOURCES.md#src-117), [SRC-087](../SOURCES.md#src-087).
- Дополнительные материалы: [SRC-056](../SOURCES.md#src-056), [SRC-097](../SOURCES.md#src-097), [SRC-113](../SOURCES.md#src-113), [SRC-032](../SOURCES.md#src-032), [SRC-038](../SOURCES.md#src-038), [SRC-039](../SOURCES.md#src-039), [SRC-107](../SOURCES.md#src-107), [SRC-111](../SOURCES.md#src-111), [SRC-118](../SOURCES.md#src-118).
- Тематические узлы: [KM-05](KNOWLEDGE-MAP.md#km-05), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-19](KNOWLEDGE-MAP.md#km-19), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-27](KNOWLEDGE-MAP.md#km-27), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-29](KNOWLEDGE-MAP.md#km-29), [KM-35](KNOWLEDGE-MAP.md#km-35), [KM-36](KNOWLEDGE-MAP.md#km-36), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-40](KNOWLEDGE-MAP.md#km-40), [KM-41](KNOWLEDGE-MAP.md#km-41).
- Практический результат следующего содержательного цикла: Вопрос, источники, доказательный вывод, работа с допущениями и данными, исследовательский дизайн, критерии качества; опубликованные тезисы как исторический источник, не доказательство.
- Пробелы и обязательные проверки: [GAP-05](GAPS.md#gap-05), [GAP-07](GAPS.md#gap-07), [GAP-17](GAPS.md#gap-17), [GAP-18](GAPS.md#gap-18), [GAP-19](GAPS.md#gap-19), [GAP-21](GAPS.md#gap-21), [GAP-22](GAPS.md#gap-22), [GAP-23](GAPS.md#gap-23), [GAP-25](GAPS.md#gap-25), [GAP-27](GAPS.md#gap-27), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 4, 7–9 (языки, модели данных и обратная связь). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

### EL-20

**Интеллектуальная работа с искусственным интеллектом. Как использовать ИИ для усиления собственного мышления**

Каталожный slug: `ai-assisted-thinking`. Это целевое направление, а не утверждение о наличии каталога книги в репозитории. Профильная работа: 10,06,07,09 (по DIALOGUES.md, с учётом согласования автора).

Состояние: Накопленная практика и гипотеза производительности; стандартизация не завершена.

- Основные источники: [SRC-075](../SOURCES.md#src-075), [SRC-095](../SOURCES.md#src-095), [SRC-002](../SOURCES.md#src-002), [SRC-001](../SOURCES.md#src-001), [SRC-006](../SOURCES.md#src-006).
- Дополнительные материалы: [SRC-027](../SOURCES.md#src-027), [SRC-048](../SOURCES.md#src-048), [SRC-069](../SOURCES.md#src-069), [SRC-074](../SOURCES.md#src-074), [SRC-076](../SOURCES.md#src-076), [SRC-085](../SOURCES.md#src-085), [SRC-088](../SOURCES.md#src-088), [SRC-115](../SOURCES.md#src-115), [SRC-118](../SOURCES.md#src-118).
- Тематические узлы: [KM-02](KNOWLEDGE-MAP.md#km-02), [KM-03](KNOWLEDGE-MAP.md#km-03), [KM-09](KNOWLEDGE-MAP.md#km-09), [KM-26](KNOWLEDGE-MAP.md#km-26), [KM-28](KNOWLEDGE-MAP.md#km-28), [KM-31](KNOWLEDGE-MAP.md#km-31), [KM-33](KNOWLEDGE-MAP.md#km-33), [KM-34](KNOWLEDGE-MAP.md#km-34), [KM-35](KNOWLEDGE-MAP.md#km-35), [KM-36](KNOWLEDGE-MAP.md#km-36), [KM-37](KNOWLEDGE-MAP.md#km-37), [KM-42](KNOWLEDGE-MAP.md#km-42).
- Практический результат следующего содержательного цикла: Управление контекстом и источниками, постановка задачи, модель и проверка, авторство, воспроизводимость, разграничение продукта ИИ и самостоятельной способности. Кейс EL-16 из GENESIS.md.
- Пробелы и обязательные проверки: [GAP-01](GAPS.md#gap-01), [GAP-03](GAPS.md#gap-03), [GAP-05](GAPS.md#gap-05), [GAP-20](GAPS.md#gap-20), [GAP-23](GAPS.md#gap-23), [GAP-25](GAPS.md#gap-25), [GAP-26](GAPS.md#gap-26), [GAP-33](GAPS.md#gap-33), [GAP-34](GAPS.md#gap-34).

Критерий передачи в EL: выбранные версии открыты профильным направлением, составлена карта разделов и проверяемых примеров, существенные пробелы явно обозначены, права подтверждены для публикуемого содержания. Не копировать исторические формулировки без проверки.

Дополнение v0.3: трактат, гл. 9 (правила и информационная связь; современная аналогия, не источник по генеративному ИИ). Использовать после профильной проверки; не воспроизводить оригинал без разрешения соавторов.

## Обратный указатель SRC → EL

Индекс построен механически из основных и дополнительных списков выше, поэтому не образует второй реестр. Для одного источника возможны разные маршруты. Полный текст и ограничения — в SOURCES.md. Связи не означают, что весь источник относится к книге.

| SRC | Основные маршруты | Дополнительные маршруты |
|---|---|---|
| [SRC-001](../SOURCES.md#src-001) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-20](CATALOG-MAPPING.md#el-20) | [EL-01](CATALOG-MAPPING.md#el-01), [EL-13](CATALOG-MAPPING.md#el-13) |
| [SRC-002](../SOURCES.md#src-002) | [EL-19](CATALOG-MAPPING.md#el-19), [EL-20](CATALOG-MAPPING.md#el-20) | — |
| [SRC-003](../SOURCES.md#src-003) | — | — |
| [SRC-004](../SOURCES.md#src-004) | [EL-09](CATALOG-MAPPING.md#el-09), [EL-16](CATALOG-MAPPING.md#el-16) | [EL-10](CATALOG-MAPPING.md#el-10) |
| [SRC-005](../SOURCES.md#src-005) | [EL-10](CATALOG-MAPPING.md#el-10) | [EL-09](CATALOG-MAPPING.md#el-09), [EL-15](CATALOG-MAPPING.md#el-15), [EL-16](CATALOG-MAPPING.md#el-16), [EL-17](CATALOG-MAPPING.md#el-17) |
| [SRC-006](../SOURCES.md#src-006) | [EL-20](CATALOG-MAPPING.md#el-20) | — |
| [SRC-007](../SOURCES.md#src-007) | — | — |
| [SRC-008](../SOURCES.md#src-008) | — | — |
| [SRC-009](../SOURCES.md#src-009) | — | — |
| [SRC-010](../SOURCES.md#src-010) | — | — |
| [SRC-011](../SOURCES.md#src-011) | [EL-01](CATALOG-MAPPING.md#el-01), [EL-06](CATALOG-MAPPING.md#el-06) | [EL-02](CATALOG-MAPPING.md#el-02) |
| [SRC-012](../SOURCES.md#src-012) | [EL-01](CATALOG-MAPPING.md#el-01), [EL-04](CATALOG-MAPPING.md#el-04), [EL-06](CATALOG-MAPPING.md#el-06) | — |
| [SRC-013](../SOURCES.md#src-013) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07) | [EL-14](CATALOG-MAPPING.md#el-14) |
| [SRC-014](../SOURCES.md#src-014) | [EL-19](CATALOG-MAPPING.md#el-19) | [EL-11](CATALOG-MAPPING.md#el-11) |
| [SRC-015](../SOURCES.md#src-015) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07) | [EL-14](CATALOG-MAPPING.md#el-14) |
| [SRC-016](../SOURCES.md#src-016) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11), [EL-12](CATALOG-MAPPING.md#el-12) | — |
| [SRC-017](../SOURCES.md#src-017) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-12](CATALOG-MAPPING.md#el-12), [EL-15](CATALOG-MAPPING.md#el-15) | [EL-11](CATALOG-MAPPING.md#el-11) |
| [SRC-018](../SOURCES.md#src-018) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-14](CATALOG-MAPPING.md#el-14) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04) |
| [SRC-019](../SOURCES.md#src-019) | [EL-01](CATALOG-MAPPING.md#el-01), [EL-06](CATALOG-MAPPING.md#el-06) | [EL-05](CATALOG-MAPPING.md#el-05) |
| [SRC-020](../SOURCES.md#src-020) | — | — |
| [SRC-021](../SOURCES.md#src-021) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11), [EL-13](CATALOG-MAPPING.md#el-13) | [EL-02](CATALOG-MAPPING.md#el-02) |
| [SRC-022](../SOURCES.md#src-022) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-06](CATALOG-MAPPING.md#el-06) | — |
| [SRC-023](../SOURCES.md#src-023) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07) | [EL-04](CATALOG-MAPPING.md#el-04) |
| [SRC-024](../SOURCES.md#src-024) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07), [EL-08](CATALOG-MAPPING.md#el-08) | [EL-13](CATALOG-MAPPING.md#el-13) |
| [SRC-025](../SOURCES.md#src-025) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07) | [EL-14](CATALOG-MAPPING.md#el-14) |
| [SRC-026](../SOURCES.md#src-026) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11) | — |
| [SRC-027](../SOURCES.md#src-027) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-08](CATALOG-MAPPING.md#el-08), [EL-11](CATALOG-MAPPING.md#el-11), [EL-12](CATALOG-MAPPING.md#el-12) | [EL-07](CATALOG-MAPPING.md#el-07), [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-028](../SOURCES.md#src-028) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11), [EL-14](CATALOG-MAPPING.md#el-14) | — |
| [SRC-029](../SOURCES.md#src-029) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-06](CATALOG-MAPPING.md#el-06), [EL-14](CATALOG-MAPPING.md#el-14) | [EL-11](CATALOG-MAPPING.md#el-11) |
| [SRC-030](../SOURCES.md#src-030) | [EL-15](CATALOG-MAPPING.md#el-15) | — |
| [SRC-031](../SOURCES.md#src-031) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11), [EL-13](CATALOG-MAPPING.md#el-13), [EL-15](CATALOG-MAPPING.md#el-15), [EL-17](CATALOG-MAPPING.md#el-17) | — |
| [SRC-032](../SOURCES.md#src-032) | [EL-06](CATALOG-MAPPING.md#el-06) | [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-033](../SOURCES.md#src-033) | [EL-07](CATALOG-MAPPING.md#el-07), [EL-08](CATALOG-MAPPING.md#el-08) | — |
| [SRC-034](../SOURCES.md#src-034) | [EL-07](CATALOG-MAPPING.md#el-07), [EL-08](CATALOG-MAPPING.md#el-08) | — |
| [SRC-035](../SOURCES.md#src-035) | [EL-13](CATALOG-MAPPING.md#el-13) | — |
| [SRC-036](../SOURCES.md#src-036) | [EL-13](CATALOG-MAPPING.md#el-13), [EL-17](CATALOG-MAPPING.md#el-17) | — |
| [SRC-037](../SOURCES.md#src-037) | — | — |
| [SRC-038](../SOURCES.md#src-038) | — | [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-039](../SOURCES.md#src-039) | — | [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-040](../SOURCES.md#src-040) | — | [EL-06](CATALOG-MAPPING.md#el-06) |
| [SRC-041](../SOURCES.md#src-041) | — | — |
| [SRC-042](../SOURCES.md#src-042) | — | [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-043](../SOURCES.md#src-043) | — | [EL-02](CATALOG-MAPPING.md#el-02), [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-044](../SOURCES.md#src-044) | — | [EL-06](CATALOG-MAPPING.md#el-06) |
| [SRC-045](../SOURCES.md#src-045) | — | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07), [EL-13](CATALOG-MAPPING.md#el-13) |
| [SRC-046](../SOURCES.md#src-046) | — | — |
| [SRC-047](../SOURCES.md#src-047) | — | — |
| [SRC-048](../SOURCES.md#src-048) | — | [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-049](../SOURCES.md#src-049) | — | — |
| [SRC-050](../SOURCES.md#src-050) | — | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07), [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-051](../SOURCES.md#src-051) | — | [EL-06](CATALOG-MAPPING.md#el-06), [EL-12](CATALOG-MAPPING.md#el-12) |
| [SRC-052](../SOURCES.md#src-052) | — | — |
| [SRC-053](../SOURCES.md#src-053) | — | [EL-06](CATALOG-MAPPING.md#el-06) |
| [SRC-054](../SOURCES.md#src-054) | — | [EL-02](CATALOG-MAPPING.md#el-02), [EL-06](CATALOG-MAPPING.md#el-06), [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-055](../SOURCES.md#src-055) | — | [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-056](../SOURCES.md#src-056) | [EL-01](CATALOG-MAPPING.md#el-01), [EL-06](CATALOG-MAPPING.md#el-06) | [EL-12](CATALOG-MAPPING.md#el-12), [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-057](../SOURCES.md#src-057) | [EL-06](CATALOG-MAPPING.md#el-06) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-07](CATALOG-MAPPING.md#el-07), [EL-09](CATALOG-MAPPING.md#el-09), [EL-10](CATALOG-MAPPING.md#el-10) |
| [SRC-058](../SOURCES.md#src-058) | [EL-06](CATALOG-MAPPING.md#el-06) | [EL-01](CATALOG-MAPPING.md#el-01) |
| [SRC-059](../SOURCES.md#src-059) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-18](CATALOG-MAPPING.md#el-18) | [EL-16](CATALOG-MAPPING.md#el-16) |
| [SRC-060](../SOURCES.md#src-060) | [EL-18](CATALOG-MAPPING.md#el-18) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-14](CATALOG-MAPPING.md#el-14), [EL-16](CATALOG-MAPPING.md#el-16) |
| [SRC-061](../SOURCES.md#src-061) | [EL-18](CATALOG-MAPPING.md#el-18) | [EL-16](CATALOG-MAPPING.md#el-16), [EL-17](CATALOG-MAPPING.md#el-17) |
| [SRC-062](../SOURCES.md#src-062) | — | [EL-17](CATALOG-MAPPING.md#el-17) |
| [SRC-063](../SOURCES.md#src-063) | [EL-18](CATALOG-MAPPING.md#el-18) | — |
| [SRC-064](../SOURCES.md#src-064) | [EL-18](CATALOG-MAPPING.md#el-18) | [EL-14](CATALOG-MAPPING.md#el-14), [EL-16](CATALOG-MAPPING.md#el-16) |
| [SRC-065](../SOURCES.md#src-065) | — | [EL-18](CATALOG-MAPPING.md#el-18) |
| [SRC-066](../SOURCES.md#src-066) | [EL-18](CATALOG-MAPPING.md#el-18) | [EL-16](CATALOG-MAPPING.md#el-16) |
| [SRC-067](../SOURCES.md#src-067) | [EL-17](CATALOG-MAPPING.md#el-17) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-13](CATALOG-MAPPING.md#el-13), [EL-16](CATALOG-MAPPING.md#el-16) |
| [SRC-068](../SOURCES.md#src-068) | [EL-17](CATALOG-MAPPING.md#el-17) | — |
| [SRC-069](../SOURCES.md#src-069) | [EL-12](CATALOG-MAPPING.md#el-12) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11), [EL-15](CATALOG-MAPPING.md#el-15), [EL-16](CATALOG-MAPPING.md#el-16), [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-070](../SOURCES.md#src-070) | — | — |
| [SRC-071](../SOURCES.md#src-071) | — | — |
| [SRC-072](../SOURCES.md#src-072) | — | — |
| [SRC-073](../SOURCES.md#src-073) | — | [EL-06](CATALOG-MAPPING.md#el-06) |
| [SRC-074](../SOURCES.md#src-074) | [EL-12](CATALOG-MAPPING.md#el-12) | [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-075](../SOURCES.md#src-075) | [EL-12](CATALOG-MAPPING.md#el-12), [EL-20](CATALOG-MAPPING.md#el-20) | [EL-02](CATALOG-MAPPING.md#el-02) |
| [SRC-076](../SOURCES.md#src-076) | [EL-08](CATALOG-MAPPING.md#el-08), [EL-09](CATALOG-MAPPING.md#el-09), [EL-10](CATALOG-MAPPING.md#el-10), [EL-12](CATALOG-MAPPING.md#el-12), [EL-15](CATALOG-MAPPING.md#el-15) | [EL-06](CATALOG-MAPPING.md#el-06), [EL-11](CATALOG-MAPPING.md#el-11), [EL-16](CATALOG-MAPPING.md#el-16), [EL-17](CATALOG-MAPPING.md#el-17), [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-077](../SOURCES.md#src-077) | — | [EL-05](CATALOG-MAPPING.md#el-05), [EL-09](CATALOG-MAPPING.md#el-09), [EL-10](CATALOG-MAPPING.md#el-10), [EL-15](CATALOG-MAPPING.md#el-15), [EL-17](CATALOG-MAPPING.md#el-17) |
| [SRC-078](../SOURCES.md#src-078) | — | [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-079](../SOURCES.md#src-079) | — | [EL-08](CATALOG-MAPPING.md#el-08), [EL-12](CATALOG-MAPPING.md#el-12) |
| [SRC-080](../SOURCES.md#src-080) | — | — |
| [SRC-081](../SOURCES.md#src-081) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-16](CATALOG-MAPPING.md#el-16) | [EL-11](CATALOG-MAPPING.md#el-11), [EL-18](CATALOG-MAPPING.md#el-18) |
| [SRC-082](../SOURCES.md#src-082) | [EL-14](CATALOG-MAPPING.md#el-14), [EL-16](CATALOG-MAPPING.md#el-16) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-03](CATALOG-MAPPING.md#el-03), [EL-04](CATALOG-MAPPING.md#el-04), [EL-11](CATALOG-MAPPING.md#el-11), [EL-18](CATALOG-MAPPING.md#el-18) |
| [SRC-083](../SOURCES.md#src-083) | [EL-11](CATALOG-MAPPING.md#el-11), [EL-12](CATALOG-MAPPING.md#el-12), [EL-15](CATALOG-MAPPING.md#el-15), [EL-16](CATALOG-MAPPING.md#el-16) | — |
| [SRC-084](../SOURCES.md#src-084) | [EL-16](CATALOG-MAPPING.md#el-16), [EL-18](CATALOG-MAPPING.md#el-18) | [EL-05](CATALOG-MAPPING.md#el-05), [EL-12](CATALOG-MAPPING.md#el-12) |
| [SRC-085](../SOURCES.md#src-085) | [EL-05](CATALOG-MAPPING.md#el-05), [EL-07](CATALOG-MAPPING.md#el-07), [EL-08](CATALOG-MAPPING.md#el-08), [EL-09](CATALOG-MAPPING.md#el-09), [EL-10](CATALOG-MAPPING.md#el-10), [EL-14](CATALOG-MAPPING.md#el-14), [EL-16](CATALOG-MAPPING.md#el-16) | [EL-15](CATALOG-MAPPING.md#el-15), [EL-18](CATALOG-MAPPING.md#el-18), [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-086](../SOURCES.md#src-086) | [EL-14](CATALOG-MAPPING.md#el-14), [EL-16](CATALOG-MAPPING.md#el-16) | — |
| [SRC-087](../SOURCES.md#src-087) | [EL-05](CATALOG-MAPPING.md#el-05), [EL-16](CATALOG-MAPPING.md#el-16), [EL-17](CATALOG-MAPPING.md#el-17), [EL-19](CATALOG-MAPPING.md#el-19) | [EL-14](CATALOG-MAPPING.md#el-14), [EL-18](CATALOG-MAPPING.md#el-18) |
| [SRC-088](../SOURCES.md#src-088) | — | [EL-06](CATALOG-MAPPING.md#el-06), [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-089](../SOURCES.md#src-089) | — | — |
| [SRC-090](../SOURCES.md#src-090) | — | — |
| [SRC-091](../SOURCES.md#src-091) | — | — |
| [SRC-092](../SOURCES.md#src-092) | — | [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07), [EL-08](CATALOG-MAPPING.md#el-08) |
| [SRC-093](../SOURCES.md#src-093) | — | [EL-06](CATALOG-MAPPING.md#el-06), [EL-12](CATALOG-MAPPING.md#el-12) |
| [SRC-094](../SOURCES.md#src-094) | [EL-19](CATALOG-MAPPING.md#el-19) | [EL-01](CATALOG-MAPPING.md#el-01) |
| [SRC-095](../SOURCES.md#src-095) | [EL-20](CATALOG-MAPPING.md#el-20) | — |
| [SRC-096](../SOURCES.md#src-096) | — | — |
| [SRC-097](../SOURCES.md#src-097) | — | [EL-07](CATALOG-MAPPING.md#el-07), [EL-14](CATALOG-MAPPING.md#el-14), [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-098](../SOURCES.md#src-098) | — | — |
| [SRC-099](../SOURCES.md#src-099) | [EL-01](CATALOG-MAPPING.md#el-01) | [EL-04](CATALOG-MAPPING.md#el-04) |
| [SRC-100](../SOURCES.md#src-100) | — | — |
| [SRC-101](../SOURCES.md#src-101) | [EL-05](CATALOG-MAPPING.md#el-05) | — |
| [SRC-102](../SOURCES.md#src-102) | [EL-05](CATALOG-MAPPING.md#el-05) | — |
| [SRC-103](../SOURCES.md#src-103) | [EL-05](CATALOG-MAPPING.md#el-05) | [EL-09](CATALOG-MAPPING.md#el-09), [EL-15](CATALOG-MAPPING.md#el-15), [EL-17](CATALOG-MAPPING.md#el-17) |
| [SRC-104](../SOURCES.md#src-104) | [EL-05](CATALOG-MAPPING.md#el-05) | — |
| [SRC-105](../SOURCES.md#src-105) | — | [EL-06](CATALOG-MAPPING.md#el-06) |
| [SRC-106](../SOURCES.md#src-106) | — | — |
| [SRC-107](../SOURCES.md#src-107) | — | [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-108](../SOURCES.md#src-108) | — | — |
| [SRC-109](../SOURCES.md#src-109) | — | — |
| [SRC-110](../SOURCES.md#src-110) | — | — |
| [SRC-111](../SOURCES.md#src-111) | — | [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-112](../SOURCES.md#src-112) | — | — |
| [SRC-113](../SOURCES.md#src-113) | — | [EL-01](CATALOG-MAPPING.md#el-01), [EL-05](CATALOG-MAPPING.md#el-05), [EL-19](CATALOG-MAPPING.md#el-19) |
| [SRC-114](../SOURCES.md#src-114) | [EL-19](CATALOG-MAPPING.md#el-19) | — |
| [SRC-115](../SOURCES.md#src-115) | [EL-02](CATALOG-MAPPING.md#el-02), [EL-05](CATALOG-MAPPING.md#el-05), [EL-19](CATALOG-MAPPING.md#el-19) | [EL-14](CATALOG-MAPPING.md#el-14), [EL-20](CATALOG-MAPPING.md#el-20) |
| [SRC-116](../SOURCES.md#src-116) | [EL-19](CATALOG-MAPPING.md#el-19) | — |
| [SRC-117](../SOURCES.md#src-117) | [EL-19](CATALOG-MAPPING.md#el-19) | — |
| [SRC-118](../SOURCES.md#src-118) | [EL-01](CATALOG-MAPPING.md#el-01), [EL-02](CATALOG-MAPPING.md#el-02), [EL-04](CATALOG-MAPPING.md#el-04), [EL-11](CATALOG-MAPPING.md#el-11), [EL-14](CATALOG-MAPPING.md#el-14) | [EL-03](CATALOG-MAPPING.md#el-03), [EL-06](CATALOG-MAPPING.md#el-06), [EL-07](CATALOG-MAPPING.md#el-07), [EL-13](CATALOG-MAPPING.md#el-13), [EL-19](CATALOG-MAPPING.md#el-19), [EL-20](CATALOG-MAPPING.md#el-20) |

У 91 SRC есть как минимум один прямой или дополнительный EL-маршрут. Записи без маршрута пока остаются в инвентаризации: возможно, это организационный материал, ограниченные данные, версия для сверки или источник, нуждающийся в углублении. Не принуждать все источники иметь книжного потребителя: исследовательские и архивные документы имеют самостоятельное назначение.

## Рекомендуемая последовательность использования

1. EL-06 остаётся ранее согласованным следующим издательским приоритетом: передать пакет исходников, карту содержания и ключевые пробелы. Не ждать завершения всех 20 маршрутов.
2. EL-16: сверка и миграция публичной 1.2.1 — самостоятельная задача, блокируемая GAP-03 до установления редакции; материалы лекций дополняют, а не незаметно заменяют издание.
3. EL-14 и EL-18 имеют выраженные собственные содержательные линии; использовать для проверки переносимости карты между разными областями после проверки метрик и инженерного эффекта.
4. EL-09/EL-10, EL-11/EL-15 и EL-05 требуют самостоятельного поиска и наполнения недостающих разделов. Трактат по математической логике зарегистрирован в v0.3 (SRC-118); дальнейшие научные разработки и другие рукописи регистрировать после получения.

Это рекомендации направления 01, не изменение решений 00. Для самостоятельного старта конкретной книги нужен её собственный CONCEPT/SOURCES/CONTENTS, где цитируются существующие SRC, а не создаётся конкурирующая нумерация.
