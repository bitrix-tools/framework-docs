---
title: Получить ошибки ErrorableImplementation::getErrors
description: Метод ErrorableImplementation::getErrors возвращает массив ошибок из свойства errorCollection или пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ErrorableImplementation::getErrors` реализует метод [Errorable::getErrors](../errorable/get-errors.md). Он возвращает ошибки из свойства `$errorCollection` объекта.

Сигнатура метода в трейте `Bitrix\Main\ErrorableImplementation`:

```php
public function getErrors()
```

## Возвращаемое значение

Метод возвращает массив объектов [Error](../error/index.md) в порядке добавления. Если ошибок нет или свойство не содержит объект [ErrorCollection](../error-collection/index.md), метод возвращает пустой массив.

## Примеры

**Пример.** Класс копит ошибки проверки и отдает их методом трейта:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;
use Bitrix\Main\Errorable;
use Bitrix\Main\ErrorableImplementation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitValidator implements Errorable
{
    use ErrorableImplementation;

    public function __construct()
    {
        $this->errorCollection = new ErrorCollection();
    }

    public function validate(string $code, string $sort): void
    {
        if ($code === '')
        {
            $this->errorCollection->setError(new Error('Unit code is required', 'UNIT_CODE_EMPTY'));
        }
        if (!is_numeric($sort))
        {
            $this->errorCollection->setError(new Error('Sort must be a number', 'UNIT_SORT_INVALID'));
        }
    }
}

$validator = new DemoUnitValidator();
$validator->validate('', 'first');

foreach ($validator->getErrors() as $error)
{
    echo $error->getCode() . PHP_EOL;
}
```

Код выведет `UNIT_CODE_EMPTY` и `UNIT_SORT_INVALID`.

## Смотрите также

- [ErrorableImplementation::hasErrors](has-errors.md)
- [ErrorableImplementation::getErrorByCode](get-error-by-code.md)
