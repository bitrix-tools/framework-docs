---
title: Получить имя поля ColumnExpression::getDefinition
description: Метод ColumnExpression::getDefinition возвращает имя поля, которое хранит объект в значении условия фильтра ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ColumnExpression::getDefinition` возвращает имя поля, которое передали в [конструктор](construct.md) или в метод [setDefinition](set-definition.md). Метод нужен, чтобы узнать, с каким полем сравнивает условие, например условие из `whereColumn`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression`:

```php
public function getDefinition()
```

## Возвращаемое значение

Метод возвращает строку — имя поля или цепочку через точку.

## Особенности

- По этому имени запрос находит поле ORM-класса и подставляет в SQL его выражение.
- Если поле условия передали объектом `ColumnExpression`, метод [Condition::getDefinition](../../condition/get-definition.md) тоже возвращает это имя.
- Запрос строит условие связи [Reference](../../../../fields/relations/reference/index.md) по копии условия. В копии запрос заменяет имена с префиксами `this.` и `ref.` полными путями к полям. Имена в исходном условии связи не меняются.

## Примеры

**Пример.** Код выводит поле, оператор и второе поле условия `whereColumn`:

```php
<?php
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$condition = Query::filter()->whereColumn('SORT', '>', 'CULTURE_ID')->getConditions()[0];

echo $condition->getColumn() . ' ' . $condition->getOperator() . ' ' . $condition->getValue()->getDefinition();
```

Код выведет `SORT > CULTURE_ID`.

## Смотрите также

- [ColumnExpression::setDefinition](set-definition.md)
- [Condition::getValue](../../condition/get-value.md)
