---
title: Проверить, включен ли режим основного сервера ConnectionPool::isMasterOnly
description: Метод ConnectionPool::isMasterOnly проверяет, включен ли режим, в котором все SQL-запросы идут на основной сервер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::isMasterOnly` проверяет, включен ли режим основного сервера (master). Метод [useMasterOnly](use-master-only.md) включает и завершает этот режим.

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function isMasterOnly()
```

## Возвращаемое значение

Метод возвращает `true`, если режим включен, и `false`, если выключен.

Значение `false` не означает, что запрос уйдет на подчиненный сервер (slave). Правила выбора — в разделе [Основной и подчиненные серверы](index.md#master-slave).

## Примеры

**Пример.** Код дважды включает режим и завершает его. После каждого завершения код проверяет режим:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = Application::getInstance()->getConnectionPool();

$pool->useMasterOnly(true);
$pool->useMasterOnly(true);

$pool->useMasterOnly(false);
var_dump($pool->isMasterOnly());

$pool->useMasterOnly(false);
var_dump($pool->isMasterOnly());
```

Код выведет `bool(true)` и `bool(false)`.

Режим выключился только после второго вызова с `false`.

## Смотрите также

- [ConnectionPool::useMasterOnly](use-master-only.md)
- [ConnectionPool::isSlavePossible](is-slave-possible.md)
