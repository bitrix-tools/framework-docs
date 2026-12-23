---
title: Получить ссылку на свою сущность ManyToMany::getLocalReference
description: Метод ManyToMany::getLocalReference возвращает поле Reference посредника, которое указывает на текущую сущность.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::getLocalReference` возвращает поле [Reference](../reference/index.md) посредника, которое указывает на текущую сущность.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function getLocalReference()
```

## Возвращаемое значение

Метод возвращает поле `Reference` из карты посредника. Поле ищется по имени из метода [getLocalReferenceName](get-local-reference-name.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | У посредника нет поля с этим именем. Например, явный посредник из [configureMediatorEntity](configure-mediator-entity.md) назвал ссылку иначе |
| `Bitrix\Main\ArgumentException` | Посредника нельзя построить — исключения метода [getMediatorEntity](get-mediator-entity.md) |

## Особенности

Метод сначала получает посредника, поэтому настройки поля после первого вызова [getMediatorEntity](get-mediator-entity.md) на результат не влияют.

Через эту ссылку запрос соединяет таблицу связи с текущей сущностью, а объект ORM пишет записи таблицы связи в методе `save`.

## Примеры

**Пример.** Код выводит класс поля, связанную сущность и тип соединения ссылки:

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
                ->configureTableName('demo_book_author'),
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
$reference = $field->getLocalReference();

echo get_class($reference) . PHP_EOL;
echo $reference->getRefEntity()->getFullName() . PHP_EOL;
echo $reference->getJoinType() . PHP_EOL;
```

Код выведет `Bitrix\Main\ORM\Fields\Relations\Reference`, `\DemoBook` и `LEFT`.

## Смотрите также

- [ManyToMany::getRemoteReference](get-remote-reference.md)
- [Reference::__construct](../reference/construct.md)
