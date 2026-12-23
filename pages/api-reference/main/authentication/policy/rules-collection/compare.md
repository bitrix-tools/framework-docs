---
title: Сравнить политики безопасности RulesCollection::compare
description: Метод RulesCollection::compare проверяет, есть ли в переданной политике хотя бы одно правило строже, чем в текущей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RulesCollection::compare` проверяет, есть ли в переданной политике хотя бы одно правило строже, чем в текущей.

Сигнатура метода в классе `Bitrix\Main\Authentication\Policy\RulesCollection`:

```php
public function compare(RulesCollection $policy)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| policy\* | `RulesCollection` | Политика, с которой нужно сравнить текущую |

## Возвращаемое значение

Метод возвращает `true`, если хотя бы одно правило переданной политики строже. Если таких правил нет, метод возвращает `false`.

## Особенности

- Результат `true` не означает, что переданная политика строже целиком. Если в каждой политике есть свое более строгое правило, метод вернет `true` при сравнении в обе стороны.
- Для одинаковых политик метод возвращает `false`.

## Примеры

**Пример.** Код сравнивает политику по умолчанию с высоким уровнем безопасности в обе стороны:

```php
<?php
use Bitrix\Main\Authentication\Policy\RulesCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$policy = RulesCollection::createByPreset();
$high = RulesCollection::createByPreset(RulesCollection::PRESET_HIGH);

var_dump($policy->compare($high));
var_dump($high->compare($policy));
```

Код выведет `bool(true)` и `bool(false)`. В высоком уровне есть правила строже, чем в политике по умолчанию. В политике по умолчанию нет правил строже, чем в высоком уровне.

## Смотрите также

- [RulesCollection::createByPreset](create-by-preset.md)
- [Rule::compare](../rule/compare.md)
