---
title: AddResult — результат добавления записи ORM
description: Класс Bitrix\Main\ORM\Data\AddResult — результат DataManager::add. Хранит идентификатор новой записи или ошибки с кодом, текстом и полем.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Объект `AddResult` возвращают метод [DataManager::add](../data-manager/add.md) и метод `save` нового объекта ORM. После успешного добавления результат хранит первичный ключ новой записи. Если запись не добавлена, результат хранит ошибки.

Собственные методы класса работают с первичным ключом. Методы родительских классов [ORM\Data\Result](../result/index.md) и [Bitrix\Main\Result](../../../result/index.md) возвращают ошибки, данные и объект ORM записи.

Старое имя класса `Bitrix\Main\Entity\AddResult` работает как псевдоним.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор добавленной записи | |
| [setId](set-id.md) | Задает первичный ключ из одного поля `ID` | |
| [getPrimary](get-primary.md) | Возвращает первичный ключ массивом | |
| [setPrimary](set-primary.md) | Задает первичный ключ | |

## Прочитать результат добавления

Методы для чтения результата собраны в таблице.

| Что нужно | Где взять |
| --- | --- |
| Успешно ли добавлена запись | [isSuccess](../../../result/is-success.md) возвращает `true` или `false` |
| Идентификатор новой записи | [getId](get-id.md) возвращает значение первичного ключа. При ошибке возвращает `null` |
| Первичный ключ массивом | [getPrimary](get-primary.md) возвращает массив `имя поля => значение`, например `['ID' => 1]` |
| Тексты всех ошибок | [getErrorMessages](../../../result/get-error-messages.md) возвращает массив строк |
| Объекты ошибок | [getErrors](../../../result/get-errors.md) возвращает массив объектов `EntityError` и [FieldError](../../fields/field-error/index.md) |
| Код ошибки | Метод [getCode](../../../error/get-code.md) объекта ошибки возвращает строку, например `BX_EMPTY_REQUIRED` |
| Текст одной ошибки | Метод [getMessage](../../../error/get-message.md) объекта ошибки возвращает текст |
| Поле, к которому относится ошибка | Метод [getField](../../fields/field-error/get-field.md) есть только у `FieldError`. Проверьте тип ошибки через `instanceof` |
| Ошибка с нужным кодом | [getErrorCollection](../../../result/get-error-collection.md) возвращает коллекцию, ее метод [getErrorByCode](../../../error-collection/get-error-by-code.md) находит первую ошибку с кодом |
| Объект ORM новой записи | [getObject](../result/get-object.md) возвращает объект ORM или `null` при ошибке |

Класс [FieldError](../../fields/field-error/index.md) объявляет константы для кодов, которые возвращает проверка полей.

- `FieldError::EMPTY_REQUIRED` — код `BX_EMPTY_REQUIRED`, обязательное поле не заполнено.
- `FieldError::INVALID_VALUE` — код `BX_INVALID_VALUE`, значение не прошло валидатор поля.

Ошибки без поля, например `There is no data to add.`, — объекты `EntityError` с кодом `BX_ERROR`.

Текст ошибки при проверке поля зависит от текущего языка. Чтобы реагировать на конкретную ошибку, сравнивайте код, а не текст.

**Пример.** Код добавляет запись, выводит идентификатор, затем пробует добавить запись без обязательного поля и выводит код ошибки и поле. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\FieldError;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            new StringField('NAME'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $result = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram']);
    if ($result->isSuccess())
    {
        echo 'ID: ' . $result->getId() . "\n";
    }

    $result = DemoUnitTable::add(['NAME' => 'No code']);
    if (!$result->isSuccess())
    {
        foreach ($result->getErrors() as $error)
        {
            $fieldName = $error instanceof FieldError ? $error->getField()->getName() : '-';
            echo $error->getCode() . ' ' . $fieldName . "\n";
        }
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
ID: 1
BX_EMPTY_REQUIRED CODE
```

Если код не прочитал ошибки результата методами `isSuccess`, `getErrors` или `getErrorMessages`, при уничтожении объекта PHP выдаст предупреждение `E_USER_WARNING`. Результат метода `save` объекта предупреждение не выдает, потому что `save` сам вызывает `isSuccess`. Подробнее — на странице [ORM\Data\Result](../result/index.md).

## Наследование

Класс наследует [ORM\Data\Result](../result/index.md), тот — [Bitrix\Main\Result](../../../result/index.md).

### Унаследованные методы

Методы [getObject](../result/get-object.md) и [setObject](../result/set-object.md) работают как в классе [ORM\Data\Result](../result/index.md). Там же описано, чем `isSuccess`, `getErrors` и `getErrorMessages` результата ORM отличаются от родителя.

Методы [addError](../../../result/add-error.md), [getError](../../../result/get-error.md), [getErrorCollection](../../../result/get-error-collection.md), [getData](../../../result/get-data.md) и другие работают как в классе [Bitrix\Main\Result](../../../result/index.md).

## Смотрите также

- [DataManager::add](../data-manager/add.md)
- [FieldError](../../fields/field-error/index.md)
- [Error](../../../error/index.md)
- [Операции с сущностями и события](../../../../../orm/entity-operations.md)
