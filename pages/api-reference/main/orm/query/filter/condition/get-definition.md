---
title: Получить определение поля условия Condition::getDefinition
description: Метод Condition::getDefinition возвращает определение поля условия фильтра ORM. Для поля в объекте ColumnExpression метод возвращает имя поля из объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::getDefinition` возвращает определение поля условия — то, по чему запрос находит поле ORM-класса. Метод работает как [getColumn](get-column.md), но вместо объекта [ColumnExpression](../expressions/column-expression/index.md) в поле условия возвращает имя поля из этого объекта.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function getDefinition()
```

## Возвращаемое значение

Метод возвращает одно из значений:

- строку — имя поля или цепочку через точку, например `GROUP.NAME`,
- объект поля [`Bitrix\Main\ORM\Fields\Field`](../../../fields/field/index.md), например [ExpressionField](../../../fields/expression-field/index.md) из условия `whereExpr`,
- `null`, если у условия нет поля, например в условии `EXISTS`.

Если поле условия — объект [ColumnExpression](../expressions/column-expression/index.md), метод возвращает строку — результат метода [getDefinition](../expressions/column-expression/get-definition.md) этого объекта.

## Особенности

Метод [Query::setFilterHandlerChains](../../query/set-filter-handler-chains.md) читает определение каждого условия, когда запрос строит SQL, и меняет условия фильтра на месте:

- Регистрирует объект поля как runtime-поле и заменяет его в условии именем поля. После этого для условия `whereExpr` метод `getDefinition` возвращает строку `TMP_…`.
- Для множественного пользовательского поля ORM-класса, у которого есть поле `<ИМЯ>_SINGLE`, заменяет определение именем `<ИМЯ>_SINGLE`.

Запрос работает с тем же объектом фильтра, который в него передали. Если передать измененный фильтр в другой запрос, второй запрос не найдет поле `TMP_…` и выбросит исключение `Bitrix\Main\SystemException`. Чтобы сохранить фильтр в исходном виде, передайте в запрос копию `clone $filter`. При клонировании дерево копирует условия, а условие — объект поля.

## Примеры

**Пример.** Код строит SQL сначала по копии фильтра, потом по самому фильтру и после каждого раза проверяет определение условия `whereExpr`. Код не выполняет запросы:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Fields\Field;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Query::filter()->whereExpr('%s > 0', ['SORT']);
$condition = $filter->getConditions()[0];

LanguageTable::query()->setSelect(['LID'])->where(clone $filter)->getQuery();
echo var_export($condition->getDefinition() instanceof Field, true) . "\n";

LanguageTable::query()->setSelect(['LID'])->where($filter)->getQuery();
echo var_export(str_starts_with($condition->getDefinition(), 'TMP_'), true) . "\n";
```

Код выведет:

```text
true
true
```

После запроса по копии условие хранит объект поля. После запроса по самому фильтру условие хранит строку — временное имя поля.

## Смотрите также

- [Condition::setDefinition](set-definition.md)
- [Condition::getColumn](get-column.md)
- [Query::setFilterHandlerChains](../../query/set-filter-handler-chains.md)
