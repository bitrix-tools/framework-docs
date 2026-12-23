---
title: Создать трекер SqlTracker::__construct
description: Конструктор SqlTracker::__construct создает трекер и читает глубину стека вызовов из секции exception_handling файла .settings.php. По умолчанию глубина — 10 уровней.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `SqlTracker::__construct` создает пустой трекер и читает глубину стека вызовов из конфигурации ядра. Глубина нужна методу [writeFileLog](write-file-log.md), когда трекер пишет стек вызовов в файл.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function __construct()
```

## Возвращаемое значение

Метод не возвращает значение. Он создает объект с пустым списком запросов, нулевым временем и нулевым счетчиком.

## Особенности

- Глубину стека конструктор берет из ключа `depth_back_trace` секции `exception_handling` файла `.settings.php`. Если ключа нет, остается значение по умолчанию — 10 уровней.
- Значение из конфигурации конструктор приводит к целому числу.
- В прикладном коде конструктор обычно не нужен: объект возвращает [Connection::startTracker](../../db/connection/start-tracker.md).

## Примеры

**Пример.** Код создает трекер напрямую и печатает глубину стека:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();

echo $tracker->getDepthBackTrace();
```

Код выведет глубину стека. Например: `10`.

## Смотрите также

- [SqlTracker::getDepthBackTrace](get-depth-back-trace.md)
- [SqlTracker::setDepthBackTrace](set-depth-back-trace.md)
- [Connection::startTracker](../../db/connection/start-tracker.md)
