---
title: Задать столбец ключа связанной сущности ManyToMany::configureRemotePrimary
description: Метод ManyToMany::configureRemotePrimary связывает поле первичного ключа связанной сущности со столбцом таблицы связи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::configureRemotePrimary` связывает поле первичного ключа связанной сущности со столбцом таблицы связи. Через этот столбец посредник находит записи связанной сущности.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function configureRemotePrimary($fieldName, $mediatorFieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля первичного ключа связанной сущности, например `ID` |
| mediatorFieldName\* | `string` | Задает имя столбца таблицы связи, например `MY_AUTHOR_ID` |

Сигнатура PHP не объявляет типы `fieldName` и `mediatorFieldName`.

## Возвращаемое значение

Метод возвращает объект поля для цепочки вызовов.

## Особенности

По умолчанию столбец таблицы связи называется `<имя ссылки>_<имя поля ключа>`. Имя ссылки возвращает [getRemoteReferenceName](get-remote-reference-name.md). Для сущности `DemoAuthorTable` это `DEMO_AUTHOR`, поэтому столбец называется `DEMO_AUTHOR_ID`. Имена назначает [getMediatorEntity](get-mediator-entity.md) при построении посредника.

Для составного первичного ключа вызовите метод для каждого поля ключа.

Метод действует только на автоматический посредник — столбцы явного класса он не меняет. Настройку применяйте до первого вызова [getMediatorEntity](get-mediator-entity.md).

Столбец в таблице связи должен называться так же. Иначе запрос и сохранение связей обратятся к несуществующему столбцу.

## Примеры

**Пример.** Код задает для ключа автора столбец `MY_AUTHOR_ID` и выводит поля и первичный ключ посредника:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoBookTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_book';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('TITLE'),
            (new ManyToMany('AUTHORS', DemoAuthorTable::class))
                ->configureTableName('demo_book_author')
                ->configureRemotePrimary('ID', 'MY_AUTHOR_ID'),
        ];
    }
}

class DemoAuthorTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_author';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('NAME'),
        ];
    }
}

$field = DemoBookTable::getEntity()->getField('AUTHORS');
$mediator = $field->getMediatorEntity();

echo implode(',', array_keys($mediator->getFields())) . PHP_EOL;
echo implode(',', $mediator->getPrimaryArray()) . PHP_EOL;
```

Код выведет `DEMO_BOOK_ID,DEMO_BOOK,MY_AUTHOR_ID,DEMO_AUTHOR` и `DEMO_BOOK_ID,MY_AUTHOR_ID`.

## Смотрите также

- [ManyToMany::configureLocalPrimary](configure-local-primary.md)
- [ManyToMany::configureRemoteReference](configure-remote-reference.md)
