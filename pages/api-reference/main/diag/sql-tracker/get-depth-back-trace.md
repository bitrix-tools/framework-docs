---
title: Получить глубину стека SqlTracker::getDepthBackTrace
description: Метод SqlTracker::getDepthBackTrace возвращает глубину стека вызовов, которую трекер пишет в журнал запросов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::getDepthBackTrace` возвращает глубину стека вызовов. Глубину использует [writeFileLog](write-file-log.md), когда пишет в файл стек вызовов запроса.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function getDepthBackTrace()
```

## Возвращаемое значение

Метод возвращает глубину стека целым числом. Значение по умолчанию — `10`, его задает [конструктор](construct.md), если в конфигурации ядра нет ключа `depth_back_trace`.

## Примеры

**Пример.** Код печатает глубину по умолчанию и глубину после изменения:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();

echo $tracker->getDepthBackTrace() . PHP_EOL;

$tracker->setDepthBackTrace(3);
echo $tracker->getDepthBackTrace();
```

Код выведет текущую глубину и `3`. Например:

```text
10
3
```

## Смотрите также

- [SqlTracker::setDepthBackTrace](set-depth-back-trace.md)
- [SqlTracker::writeFileLog](write-file-log.md)
