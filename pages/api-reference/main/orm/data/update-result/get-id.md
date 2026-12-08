---
title: Получить идентификатор измененной записи UpdateResult::getId
description: Метод UpdateResult::getId возвращает значение первичного ключа измененной записи или массив для составного ключа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.9.1

{% endnote %}

Метод `UpdateResult::getId` возвращает идентификатор записи, которую изменил [DataManager::update](../data-manager/update.md). Идентификатор — значение первичного ключа, сохраненного в результате.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\UpdateResult`:

```php
public function getId()
```

## Возвращаемое значение

Значение зависит от первичного ключа, сохраненного в результате:

- Ключ из одного поля — значение этого поля, например целое число для поля `ID`.
- Составной ключ — массив `имя поля => значение`, как у [getPrimary](get-primary.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | В результате нет первичного ключа или ключ задали не массивом |

## Особенности

Метод передает ключ в функцию PHP `count` без проверки. Если ключа нет, PHP выбрасывает `TypeError`, а не возвращает `null`, как [AddResult::getId](../add-result/get-id.md).

Метод `DataManager::update` сохраняет ключ только после записи в базу данных. Ключа в результате нет в таких случаях:

- изменение завершилось ошибкой — проверки поля или обработчика события,
- обработчики событий убрали все поля, и записывать нечего,
- `DataManager::updateMulti` изменил две и более записи,
- код вызвал метод `save` у объекта ORM без изменений.

Перед вызовом `getId` проверьте [isSuccess](../../../result/is-success.md). Для `updateMulti` и `save` проверьте [getPrimary](get-primary.md) на `null`.

## Примеры

**Пример.** Код дважды меняет поле `CODE` единицы измерения. После первого изменения он выводит идентификатор записи. Второе изменение не проходит проверку обязательного поля, поэтому код выводит код ошибки и не вызывает `getId`. Блок `finally` удаляет таблицу:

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

    foreach (['kilogram', ''] as $code)
    {
        $result = DemoUnitTable::update($id, ['CODE' => $code]);
        if ($result->isSuccess())
        {
            var_dump($result->getId());
        }
        else
        {
            echo $result->getErrors()[0]->getCode() . "\n";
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
int(1)
BX_EMPTY_REQUIRED
```

## Смотрите также

- [UpdateResult::getPrimary](get-primary.md)
- [AddResult::getId](../add-result/get-id.md)
- [DataManager::update](../data-manager/update.md)
