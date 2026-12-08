---
title: Проверить, есть ли ошибки ErrorableImplementation::hasErrors
description: Метод ErrorableImplementation::hasErrors возвращает true, если в коллекции ошибок объекта есть хотя бы одна ошибка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ErrorableImplementation::hasErrors` проверяет, есть ли у объекта ошибки. Метода нет в интерфейсе [Errorable](../errorable/index.md), его добавляет трейт.

Сигнатура метода в трейте `Bitrix\Main\ErrorableImplementation`:

```php
public function hasErrors()
```

## Возвращаемое значение

Метод возвращает `true`, если в свойстве `$errorCollection` есть хотя бы одна ошибка. Если коллекция пустая или свойство не содержит объект [ErrorCollection](../error-collection/index.md), метод возвращает `false`.

## Примеры

**Пример.** Класс не создает коллекцию, пока не появится первая ошибка. Код вызывает метод `hasErrors` до и после первой ошибки:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;
use Bitrix\Main\Errorable;
use Bitrix\Main\ErrorableImplementation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitImport implements Errorable
{
    use ErrorableImplementation;

    public function fail(string $message): void
    {
        $this->errorCollection ??= new ErrorCollection();
        $this->errorCollection->setError(new Error($message));
    }
}

$import = new DemoUnitImport();
var_dump($import->hasErrors());

$import->fail('Unit file is empty');
var_dump($import->hasErrors());
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [ErrorableImplementation::getErrors](get-errors.md)
- [Result::isSuccess](../result/is-success.md)
