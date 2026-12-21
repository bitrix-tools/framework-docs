---
title: Проверить требование двух кодов OtpAlgorithm::isTwoCodeRequired
description: Метод OtpAlgorithm::isTwoCodeRequired сообщает, нужны ли два кода для синхронизации устройства.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::isTwoCodeRequired` сообщает, требуется ли для синхронизации два кода вместо одного. По этому признаку интерфейс решает, сколько полей показать пользователю.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function isTwoCodeRequired()
```

## Возвращаемое значение

Метод возвращает `true`, если для синхронизации нужны два кода, и `false`, если достаточно одного. В базовом классе значение — `true`.

## Особенности

- `HotpAlgorithm` значение не меняет, поэтому для него нужны два кода.
- `TotpAlgorithm` задает `false`: для синхронизации по времени достаточно одного кода.
- Значение не зависит от данных пользователя: это свойство самого алгоритма.

## Примеры

**Пример.** Код выводит требование для двух алгоритмов:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;
use Bitrix\Main\Security\Mfa\TotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new HotpAlgorithm())->isTwoCodeRequired());
var_dump((new TotpAlgorithm())->isTwoCodeRequired());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [OtpAlgorithm::getSyncParameters](get-sync-parameters.md)
