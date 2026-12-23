---
title: Получить поле ошибки FieldError::getField
description: Метод FieldError::getField возвращает объект поля ORM, значение которого не прошло проверку. Имя поля дает getName, название — getTitle.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FieldError::getField` возвращает поле ORM, к которому относится ошибка. По полю код приложения находит, какое значение формы или массива данных не прошло проверку.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\FieldError`:

```php
public function getField()
```

## Возвращаемое значение

Метод возвращает объект [`Bitrix\Main\ORM\Fields\Field`](../field/index.md), переданный в конструктор. Для ошибок, которые создает ядро ORM, это поле из описания таблицы `getMap`.

Для вывода у объекта поля есть два метода.

- `getName` — возвращает имя поля, например `CODE`.
- `getTitle` — возвращает название поля. Если название не задано методом `configureTitle` и не найдено в языковых файлах, возвращает имя поля.

## Примеры

**Пример.** Код пробует добавить запись с пустым обязательным полем и слишком длинным значением. Для каждой ошибки код выводит код и имя поля. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\FieldError;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;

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
            (new StringField('NAME'))->addValidator(new LengthValidator(null, 10)),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $result = DemoUnitTable::add(['NAME' => 'Kilogram per cubic meter']);

    foreach ($result->getErrors() as $error)
    {
        if ($error instanceof FieldError)
        {
            echo $error->getCode() . ' ' . $error->getField()->getName() . "\n";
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
BX_EMPTY_REQUIRED CODE
BX_INVALID_VALUE NAME
```

## Смотрите также

- [AddResult](../../data/add-result/index.md)
- [Error::getCode](../../../error/get-code.md)
