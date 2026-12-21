---
title: Получить объект метода Binder::getInstance
description: Метод Binder::getInstance возвращает объект, метод которого вызывает Binder, или null, если Binder создали для функции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getInstance` возвращает объект, который передали в [buildForMethod](build-for-method.md).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function getInstance()
```

## Возвращаемое значение

Метод возвращает объект из [buildForMethod](build-for-method.md). Для объекта, который создали методом [buildForFunction](build-for-function.md), метод возвращает `null`.

## Примеры

**Пример.** Код выводит класс объекта метода и результат для функции:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$methodBinder = Binder::buildForMethod(new \ArrayObject([1, 2]), 'count');
$functionBinder = Binder::buildForFunction('strtoupper');

echo get_class($methodBinder->getInstance()) . ' ';
var_dump($functionBinder->getInstance());
```

Код выведет `ArrayObject NULL`.

## Смотрите также

- [Binder::getMethod](get-method.md)
- [Binder::buildForMethod](build-for-method.md)
