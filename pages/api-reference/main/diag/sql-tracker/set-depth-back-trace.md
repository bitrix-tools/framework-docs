---
title: Задать глубину стека SqlTracker::setDepthBackTrace
description: Метод SqlTracker::setDepthBackTrace задает глубину стека вызовов для записи в журнал запросов. Значение приводится к целому числу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::setDepthBackTrace` задает глубину стека вызовов, которую трекер пишет в журнал запросов.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function setDepthBackTrace($depthBackTrace)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| depthBackTrace\* | `int` | Задает глубину стека вызовов |

Сигнатура PHP не объявляет тип `depthBackTrace`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод приводит значение к целому числу.
- Значение действует на записи, которые [writeFileLog](write-file-log.md) делает после вызова. Уже записанные строки не меняются.
- Метод меняет только глубину стека: список запросов, время и путь журнала остаются.

## Примеры

**Пример.** Код задает глубину и печатает ее:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$tracker->setDepthBackTrace(5);

echo $tracker->getDepthBackTrace();
```

Код выведет `5`.

## Смотрите также

- [SqlTracker::getDepthBackTrace](get-depth-back-trace.md)
- [SqlTracker::writeFileLog](write-file-log.md)
