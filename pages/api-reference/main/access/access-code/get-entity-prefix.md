---
title: Получить префикс кода доступа AccessCode::getEntityPrefix
description: Метод AccessCode::getEntityPrefix возвращает префикс кода доступа, например DR для кода DR15. Префикс различает коды, у которых один тип объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCode::getEntityPrefix` возвращает префикс кода доступа — буквы перед идентификатором, например `DR` у кода `DR15`. По префиксу различают коды, у которых один тип объекта, например `D` и `DR`.

Сигнатура метода в классе `Bitrix\Main\Access\AccessCode`:

```php
public function getEntityPrefix(): string
```

## Возвращаемое значение

Метод возвращает префикс кода. Суффикс, например `_K` у кода `SG7_K`, в префикс не входит. Если конструктор не распознал код, метод возвращает пустую строку.

## Примеры

**Пример.** Пример разбирает два кода отдела с одним типом объекта и выводит тип и префикс каждого:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['D15', 'DR15'] as $code)
{
    $accessCode = new AccessCode($code);
    echo $accessCode->getEntityType() . ' ' . $accessCode->getEntityPrefix() . PHP_EOL;
}
```

Код выведет:

```text
departments D
departments DR
```

## Смотрите также

- [AccessCode::getEntityType](get-entity-type.md)
- [AccessCode::getSignature](get-signature.md)
