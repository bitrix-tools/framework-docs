---
title: Зафиксировать значения после сохранения EntityObject::sysPostSave
description: Метод EntityObject::sysPostSave делает несохраненные значения объекта прочитанными и переводит объект в состояние ACTUAL. В базу данных метод не пишет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::sysPostSave` завершает сохранение объекта — делает несохраненные значения полей прочитанными и переводит объект в состояние `State::ACTUAL`. В базу данных метод ничего не пишет.

Ядро вызывает метод само:

- [save](save.md) — после успешной записи объекта и его связей,
- `save` коллекции — для объектов, которые коллекция обновила одним запросом.

Коду приложения вызывать метод не нужно. Вызов без записи в базу данных сделает объект «актуальным», хотя запись в базе данных не изменилась.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function sysPostSave()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Как метод обрабатывает значения:

- приводит значения скалярных и пользовательских полей к типу поля, прежде чем сделать их прочитанными,
- оставляет значение-выражение `SqlExpression` несохраненным,
- оставляет несохраненным новый связанный объект в поле [Reference](../../fields/relations/reference/index.md),
- убирает значение `null` в ссылке `Reference` из несохраненных значений, а прежний объект остается в прочитанных.

После `save` со значением `SqlExpression` объект будет в состоянии `State::ACTUAL`, но `isChanged` для поля вернет `true`. Геттер вернет объект выражения, а не значение из базы данных.

После `setXxx(null)` и `save` в базе данных `NULL`, но геттер ссылки возвращает прежний объект.

В обоих случаях, чтобы получить значение из базы данных, удалите поле методом [unset](unset.md) и вызовите [fill](fill.md).

## Примеры

**Пример.** Код изменяет название объекта и вызывает метод без записи в базу данных. Объект существует только в памяти, поэтому таблица не нужна:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMeasureTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measures';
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

$measure = DemoMeasureTable::wakeUpObject(['ID' => 5, 'NAME' => 'Kilogram']);
$measure->setName('Gram');
$measure->sysPostSave();

echo $measure->remindActualName() . ' '
    . var_export($measure->isNameChanged(), true) . ' '
    . $measure->sysGetState();
```

Код выведет `Gram false 1`. Значение `1` — состояние `State::ACTUAL`.

## Смотрите также

- [EntityObject::save](save.md)
- [EntityObject::remindActual](remind-actual.md)
