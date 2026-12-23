---
title: Получить сущность-посредник ManyToMany::getMediatorEntity
description: Метод ManyToMany::getMediatorEntity возвращает сущность-посредник и строит ее при первом вызове.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::getMediatorEntity` возвращает сущность-посредник, через которую ORM работает с таблицей связи. Если посредник не задан, метод строит его при первом вызове.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function getMediatorEntity()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Entity` — сущность-посредник.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Не задано ни имя таблицы, ни существующий посредник. Текст исключения — `Table Name for mediator entity of relation ... was not found` |
| `Bitrix\Main\ArgumentException` | Класс посредника задан строкой через `configureMediatorEntity`, но такого класса нет. ORM компилирует посредника под этим именем, а `Entity::compileEntity` принимает только имя из латинских букв, цифр и подчеркиваний и сообщает `Invalid entity className` |

## Особенности

Посредника метод получает по шагам. Сначала проверяет, не построен ли он уже. Затем, если класс задан методом [configureMediatorEntity](configure-mediator-entity.md) и существует, берет его через `Entity::getInstance`. Иначе ему нужна таблица из метода [configureMediatorTableName](configure-mediator-table-name.md) — без нее метод выбрасывает исключение.

Имя автоматического посредника строится по шаблону `MediatorFrom<сущность>To<связанная сущность>Via<поле>Table`, например `MediatorFromDemoBookToDemoAuthorViaAuthorsTable`. Класс создается в памяти вызовом `Entity::compileEntity` с именем таблицы. В базу данных метод не ходит, таблицу создают отдельно.

Поля автоматического посредника метод собирает из первичных ключей обеих сущностей. Столбец получает тот же класс поля, что и ключ, и признак первичного ключа. Имя столбца по умолчанию — `<имя ссылки>_<имя поля ключа>`. Свои имена задают методы [configureLocalPrimary](configure-local-primary.md) и [configureRemotePrimary](configure-remote-primary.md).

К двум столбцам посредник добавляет две ссылки `Reference` — на текущую и на связанную сущность. Тип соединения ссылок берет из поля, по умолчанию `LEFT`. Имена ссылок задают методы [configureLocalReference](configure-local-reference.md) и [configureRemoteReference](configure-remote-reference.md).

Построенный посредник запоминается, поэтому настройки `configure*` после первого вызова не действуют. Своя сущность-посредник есть у каждого поля `ManyToMany`, даже если таблица связи общая.

Метод требует, чтобы поле было привязано к сущности. Поле, созданное через `new` и не попавшее в карту, заканчивается ошибкой вызова `getEntity()`.

Запрос строит соединение через посредника вызовами `getMediatorEntity`, [getLocalReference](get-local-reference.md) и [getRemoteReference](get-remote-reference.md). Объект ORM добавляет и удаляет записи таблицы связи в методе `save`.

## Примеры

**Пример.** Код описывает демо-сущности книги и авторы и выводит класс, таблицу, первичный ключ и поля автоматического посредника:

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
$mediator = $field->getMediatorEntity();

echo $mediator->getDataClass() . PHP_EOL;
echo $mediator->getDBTableName() . PHP_EOL;
echo implode(',', $mediator->getPrimaryArray()) . PHP_EOL;

foreach ($mediator->getFields() as $mediatorField)
{
    echo $mediatorField->getName() . ' ' . get_class($mediatorField) . PHP_EOL;
}
```

Код выведет `\MediatorFromDemoBookToDemoAuthorViaAuthorsTable`, `demo_book_author` и `DEMO_BOOK_ID,DEMO_AUTHOR_ID`, затем четыре поля посредника:

```text
DEMO_BOOK_ID Bitrix\Main\ORM\Fields\IntegerField
DEMO_BOOK Bitrix\Main\ORM\Fields\Relations\Reference
DEMO_AUTHOR_ID Bitrix\Main\ORM\Fields\IntegerField
DEMO_AUTHOR Bitrix\Main\ORM\Fields\Relations\Reference
```

## Смотрите также

- [ManyToMany::configureMediatorEntity](configure-mediator-entity.md)
- [ManyToMany::getLocalReference](get-local-reference.md)
- [Связи между сущностями](../../../../../../orm/entity-relations.md)
