---
title: Добавить объект в коллекцию Collection::add
description: Метод Collection::add добавляет объект ORM в коллекцию и отмечает его как добавленный.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::add` добавляет объект ORM в коллекцию. Объект должен принадлежать таблице коллекции. Метод не создает запись в базе данных. Новые объекты сохраняет метод [save](save.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function add(EntityObject $object)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| object\* | [EntityObject](../entity-object/index.md) | Задает объект таблицы коллекции |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Объект принадлежит другой таблице |

## Особенности

- Если в коллекции уже есть объект с тем же первичным ключом, метод ничего не делает и не заменяет объект в коллекции.
- Коллекция хранит новый объект без первичного ключа под хешем объекта. Коллекция подписывается на получение ключа и переписывает элемент под ключом после [save](../entity-object/save.md) самого объекта или после установки ключа сеттером. После [save](save.md) коллекции элемент остается под хешем. Подробнее — на странице [sysOnObjectPrimarySet](sys-on-object-primary-set.md).
- Объект получает отметку «добавлен». Метод [save](save.md) не снимает отметку, поэтому [filter](filter.md) для такой коллекции выбрасывает исключение.
- Если объект с этим ключом раньше убрали методом [remove](remove.md), метод возвращает его в коллекцию и снимает отметку об удалении.

## Примеры

**Пример.** Код добавляет в коллекцию языки. Второй объект с ключом `en` не попадает в коллекцию. Код создает объекты без запроса к базе данных:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::createCollection();
$languages->add(LanguageTable::wakeUpObject('en'));
$languages->add(LanguageTable::wakeUpObject('ru'));
$languages->add(LanguageTable::wakeUpObject('en'));

echo count($languages);
```

Код выведет `2`.

## Смотрите также

- [Collection::remove](remove.md)
- [Collection::merge](merge.md)
- [Collection::offsetSet](offset-set.md)
