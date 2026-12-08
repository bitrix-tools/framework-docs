---
title: ErrorableImplementation — готовая реализация Errorable
description: Трейт Bitrix\Main\ErrorableImplementation добавляет в класс методы getErrors, getErrorByCode и hasErrors, которые читают ошибки из свойства errorCollection.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Трейт `ErrorableImplementation` подключают в класс, который реализует интерфейс [Errorable](../errorable/index.md), чтобы не писать методы интерфейса вручную. Трейт добавляет методы [getErrors](get-errors.md) и [getErrorByCode](get-error-by-code.md), а также метод [hasErrors](has-errors.md), которого в интерфейсе нет.

Методы трейта читают ошибки из защищенного свойства `$errorCollection`. Трейт объявляет свойство, но не создает коллекцию и не добавляет в нее ошибки. Это делает сам класс:

- создает объект [ErrorCollection](../error-collection/index.md) в конструкторе и записывает его в `$this->errorCollection`,
- добавляет ошибки своими методами, например через [ErrorCollection::setError](../error-collection/set-error.md).

Пока в свойстве нет объекта `ErrorCollection`, методы трейта работают так, будто ошибок нет.

Трейт не объявляет интерфейс `Errorable`. Укажите `implements Errorable` в объявлении класса, иначе контроллер не заберет ошибки объекта.

## Методы трейта

| Метод | Описание | С версии |
| --- | --- | --- |
| [hasErrors](has-errors.md) | Проверяет, есть ли ошибки | |
| [getErrors](get-errors.md) | Возвращает все ошибки | |
| [getErrorByCode](get-error-by-code.md) | Возвращает первую ошибку с заданным кодом | |

## Примеры

**Пример.** Класс проверяет код единицы измерения и копит ошибки в коллекции. Трейт дает методы `Errorable` и `hasErrors`:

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

    public function validate(string $code): bool
    {
        if ($code === '')
        {
            $this->errorCollection->setError(new Error('Unit code is required', 'UNIT_CODE_EMPTY'));
        }

        return !$this->hasErrors();
    }
}

$validator = new DemoUnitValidator();
var_dump($validator->validate(''));

foreach ($validator->getErrors() as $error)
{
    echo $error->getCode() . ' ' . $error->getMessage();
}
```

Код выведет `bool(false)` и `UNIT_CODE_EMPTY Unit code is required`.

## Смотрите также

- [Errorable](../errorable/index.md)
- [ErrorCollection](../error-collection/index.md)
- [Error](../error/index.md)
