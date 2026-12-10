---
title: Получить идентификатор из кода доступа AccessCode::getEntityId
description: Метод AccessCode::getEntityId возвращает идентификатор объекта из кода доступа целым числом, например 15 для кода DR15.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCode::getEntityId` возвращает идентификатор объекта из кода доступа, например `15` у кода `DR15`. Тип объекта возвращает метод [getEntityType](get-entity-type.md).

Сигнатура метода в классе `Bitrix\Main\Access\AccessCode`:

```php
public function getEntityId(): int
```

## Возвращаемое значение

Метод возвращает число из кода, приведенное к целому. Метод возвращает `0`, если в коде нет числа, например у кода `AE`, или если конструктор не распознал код.

## Особенности

Код `AE` и код `AE0` дают одинаковый идентификатор `0`. Отличить код без числа от кода с нулем можно только по исходной строке.

## Примеры

**Пример.** Код выводит идентификаторы из нескольких кодов доступа:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['DR15', 'SG7_K', 'AE', 'X1'] as $code)
{
    echo $code . ': ' . (new AccessCode($code))->getEntityId() . PHP_EOL;
}
```

Код выведет:

```text
DR15: 15
SG7_K: 7
AE: 0
X1: 0
```

## Смотрите также

- [AccessCode::getEntityType](get-entity-type.md)
- [AccessCode::getSignature](get-signature.md)
