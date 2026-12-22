---
title: Создать поле со склейкой строк Expression::concat
description: Метод Expression::concat создает поле ExpressionField, которое склеивает значения нескольких полей функцией из SqlHelper — в MySQL это CONCAT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::concat` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md), которое склеивает значения нескольких полей. Метод берет выражение у текущего соединения через [SqlHelper::getConcatFunction](../../../db/sql-helper/get-concat-function.md). В MySQL это `CONCAT(%s, %s)`, в PostgreSQL — `%s || %s`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function concat()
```

## Параметры

Сигнатура не объявляет параметров. Метод читает аргументы вызова через `func_get_args`.

| Аргументы | Тип | Описание |
| --- | --- | --- |
| Имена полей | `string` | Задают поля сущности в порядке склейки, по одному имени в аргументе, например `concat('LID', 'NAME')`. Поле можно указать через связь, например `CULTURE.NAME` |
| Массив имен | `array` | Задает поля сущности одним массивом в порядке склейки, например `concat(['LID', 'NAME'])` |

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_CONCAT`.

## Особенности

- Метод принимает только имена полей. Чтобы вставить между значениями разделитель, создайте поле конструктором, например `new ExpressionField('TITLE', "CONCAT(%s, ' - ', %s)", ['LID', 'NAME'])`. В MySQL такое поле вернет `en - English`.
- Вызов без аргументов создает поле с пустым выражением. В SQL-запросе от такого поля остается только псевдоним без выражения. Когда код выполняет этот запрос, ORM выбрасывает `Bitrix\Main\DB\SqlQueryException`. Передавайте хотя бы одно поле.

## Примеры

**Пример.** Код склеивает идентификатор и название языка:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = Query::expr()->concat('LID', 'NAME');

echo $field->getExpression() . "\n";

$rows =
    LanguageTable::query()
        ->setSelect(['TITLE' => $field])
        ->setOrder(['LID' => 'ASC'])
        ->fetchAll()
;

foreach ($rows as $row)
{
    echo $row['TITLE'] . "\n";
}
```

На сайте с MySQL и языками `English` и `Russian` код выведет:

```text
CONCAT(%s, %s)
enEnglish
ruRussian
```

## Смотрите также

- [SqlHelper::getConcatFunction](../../../db/sql-helper/get-concat-function.md)
- [ExpressionField](../../fields/expression-field/index.md)
