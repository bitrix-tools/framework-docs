---
title: Получить метод или функцию Binder::getMethod
description: Метод Binder::getMethod возвращает имя метода из buildForMethod или функцию из buildForFunction в том виде, в каком ее передали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getMethod` возвращает то, что вызывает объект `Binder`, — имя метода или функцию.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function getMethod()
```

## Возвращаемое значение

Метод возвращает значение в том виде, в каком его передали при создании объекта:

- для метода [buildForMethod](build-for-method.md) — строку с именем метода,
- для метода [buildForFunction](build-for-function.md) — замыкание `\Closure` или имя функции.

## Примеры

**Пример.** Код выводит имя метода и класс замыкания:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$methodBinder = Binder::buildForMethod(new \ArrayObject(), 'count');
$functionBinder = Binder::buildForFunction(
    static function (): int
    {
        return 1;
    }
);

echo $methodBinder->getMethod() . ' ' . get_class($functionBinder->getMethod());
```

Код выведет `count Closure`.

## Смотрите также

- [Binder::getInstance](get-instance.md)
