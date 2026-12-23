---
title: Проверить, строже ли значение Rule::compare
description: Метод Rule::compare проверяет, строже ли переданное значение, чем текущее значение правила.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rule::compare` проверяет, строже ли переданное значение, чем текущее значение правила. Какое значение строже, зависит от правила.

Сигнатура метода в классе `Bitrix\Main\Authentication\Policy\Rule`:

```php
abstract public function compare($value): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение, которое нужно сравнить с текущим |

## Возвращаемое значение

Метод возвращает `true`, если переданное значение строже. Для равного и более мягкого значения метод возвращает `false`. Условия перечислены в разделе [Виды правил](index.md#implementations).

## Примеры

**Пример.** Код сравнивает длину пароля `8` и `4` со значением по умолчанию `6`:

```php
<?php
use Bitrix\Main\Authentication\Policy\RulesCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rule = RulesCollection::createByPreset()['PASSWORD_LENGTH'];

var_dump($rule->compare(8));
var_dump($rule->compare(4));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Rule::getValue](get-value.md)
- [RulesCollection::compare](../rules-collection/compare.md)
