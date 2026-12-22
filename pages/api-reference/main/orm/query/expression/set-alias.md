---
title: Задать имя поля-выражения Expression::setAlias
description: Метод Expression::setAlias записывает имя, которое получат следующие поля ExpressionField, созданные этим объектом. Метод возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::setAlias` задает имя, которое получат следующие поля-выражения этого объекта. Метод записывает имя в свойство `alias` и возвращает тот же объект, поэтому вызов можно продолжить методом поля — `->setAlias('CNT')->count('ID')`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function setAlias(?string $alias): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| alias\* | `string` или `null` | Задает имя полей. Значение `null` сбрасывает имя, и методы снова создают временное имя |

## Возвращаемое значение

Метод возвращает тот же объект `Expression`.

## Особенности

- Имя остается в объекте, пока код не задаст новое имя. Все следующие поля этого объекта получат то же имя. Перед каждым новым полем задавайте новое имя или сбрасывайте его значением `null`.
- Метод [Query::expr](../query/expr.md) возвращает общий объект и сам записывает в него имя из своего аргумента. Если вызвать `setAlias` у этого объекта, имя сохранится до следующего вызова `Query::expr`.

## Примеры

**Пример.** Код создает объект конструктором, задает имя и создает два поля подряд:

```php
<?php
use Bitrix\Main\ORM\Query\Expression;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$expression = new Expression();

$sum = $expression->setAlias('TOTAL')->sum('SORT');
$max = $expression->max('SORT');
$min = $expression->setAlias(null)->min('SORT');

echo $sum->getName() . ' ' . $max->getName() . ' ' . (str_ends_with($min->getName(), '_MIN') ? 'temporary name' : 'other');
```

Код выведет `TOTAL TOTAL temporary name`.

Второе поле получило то же имя `TOTAL`, потому что имя осталось в объекте. После сброса метод `min` создал временное имя с окончанием `_MIN`.

## Смотрите также

- [Expression::getTmpName](get-tmp-name.md)
- [Query::expr](../query/expr.md)
