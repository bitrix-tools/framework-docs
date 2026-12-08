---
title: UpdateResult — результат изменения записи ORM
description: Класс Bitrix\Main\ORM\Data\UpdateResult — результат DataManager::update. Хранит первичный ключ записи, число измененных строк или ошибки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Методы [DataManager::update](../data-manager/update.md) и [DataManager::updateMulti](../data-manager/update-multi.md) возвращают объект `UpdateResult`. Тот же объект возвращает метод `save` у объекта ORM, который уже есть в базе данных. После успешного изменения результат хранит первичный ключ записи и число строк, которые изменил запрос. Если изменение не прошло проверку полей или обработчик события вернул ошибку, результат хранит ошибки.

Собственные методы класса работают с первичным ключом и числом измененных строк. Методы родительских классов [ORM\Data\Result](../result/index.md) и [Bitrix\Main\Result](../../../result/index.md) возвращают ошибки, данные и объект ORM записи.

Результат добавления записи — отдельный класс [AddResult](../add-result/index.md).

Старое имя класса `Bitrix\Main\Entity\UpdateResult` работает как псевдоним.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [setAffectedRowsCount](set-affected-rows-count.md) | Сохраняет число строк, которые изменил последний запрос соединения | |
| [getAffectedRowsCount](get-affected-rows-count.md) | Возвращает число измененных строк | |
| [setPrimary](set-primary.md) | Задает первичный ключ | |
| [getPrimary](get-primary.md) | Возвращает первичный ключ массивом | |
| [getId](get-id.md) | Возвращает идентификатор измененной записи | 14.9.1 |

## Прочитать результат изменения

| Что нужно | Где взять |
| --- | --- |
| Успешно ли изменена запись | [isSuccess](../../../result/is-success.md) возвращает `true` или `false` |
| Сколько строк изменил запрос | [getAffectedRowsCount](get-affected-rows-count.md) возвращает число или `null`, если запрос не выполнялся |
| Идентификатор записи | [getId](get-id.md) возвращает значение первичного ключа. Вызывайте его только после успешного изменения |
| Первичный ключ массивом | [getPrimary](get-primary.md) возвращает массив `имя поля => значение`, например `['ID' => 1]` |
| Записанные значения полей | [getData](../../../result/get-data.md) возвращает массив `имя поля => значение` |
| Тексты всех ошибок | [getErrorMessages](../../../result/get-error-messages.md) возвращает массив строк |
| Объекты ошибок | [getErrors](../../../result/get-errors.md) возвращает массив объектов `EntityError` и [FieldError](../../fields/field-error/index.md) |
| Объект ORM записи | [getObject](../result/get-object.md) возвращает объект ORM или `null`, если изменение не прошло, обработчики убрали все поля или `updateMulti` изменил несколько записей |

Успешный результат не означает, что запись существует. Для несуществующего ключа `isSuccess` вернет `true`, а `getAffectedRowsCount` — `0`.

**Пример.** Код изменяет запись и выводит идентификатор и число измененных строк. Затем пробует записать пустое обязательное поле и выводит код ошибки. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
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
    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();

    $result = DemoUnitTable::update($id, ['NAME' => 'Kilogram (SI)']);
    if ($result->isSuccess())
    {
        echo 'ID: ' . $result->getId() . ', rows: ' . $result->getAffectedRowsCount() . "\n";
    }

    $result = DemoUnitTable::update($id, ['CODE' => '']);
    if (!$result->isSuccess())
    {
        echo $result->getErrors()[0]->getCode();
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
ID: 1, rows: 1
BX_EMPTY_REQUIRED
```

Если код не прочитал ошибки результата методами `isSuccess`, `getErrors` или `getErrorMessages`, при уничтожении объекта PHP выдаст предупреждение `E_USER_WARNING`. Подробнее — на странице [ORM\Data\Result](../result/index.md).

## Наследование

Класс наследует [ORM\Data\Result](../result/index.md). Класс `ORM\Data\Result` наследует [Bitrix\Main\Result](../../../result/index.md).

### Унаследованные методы

Методы [getObject](../result/get-object.md) и [setObject](../result/set-object.md) работают как в классе [ORM\Data\Result](../result/index.md). Там же описано, чем `isSuccess`, `getErrors` и `getErrorMessages` результата ORM отличаются от родителя.

Методы [addError](../../../result/add-error.md), [getError](../../../result/get-error.md), [getErrorCollection](../../../result/get-error-collection.md), [getData](../../../result/get-data.md) и другие работают как в классе [Bitrix\Main\Result](../../../result/index.md).

## Смотрите также

- [DataManager::update](../data-manager/update.md)
- [AddResult](../add-result/index.md)
- [ORM\EventResult](../../event-result/index.md)
- [Операции с сущностями и события](../../../../../orm/entity-operations.md)
