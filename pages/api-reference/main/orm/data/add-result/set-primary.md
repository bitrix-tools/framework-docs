---
title: Задать первичный ключ AddResult::setPrimary
description: Метод AddResult::setPrimary сохраняет в результат первичный ключ записи массивом имя поля => значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AddResult::setPrimary` сохраняет первичный ключ записи в результат. Метод `DataManager::add` вызывает его после успешного добавления. В своем коде метод нужен, если код сам собирает результат добавления, а у записи составной ключ или ключ не в поле `ID`.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\AddResult`:

```php
public function setPrimary($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `array` | Задает первичный ключ массивом `имя поля => значение`. Метод не проверяет тип и заменяет ранее сохраненный ключ |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код сохраняет составной ключ и ключ из одного поля и выводит результат [getId](get-id.md):

```php
<?php
use Bitrix\Main\ORM\Data\AddResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new AddResult();

$result->setPrimary(['UNIT' => 'kg', 'LANG' => 'en']);
var_dump($result->getId());

$result->setPrimary(['CODE' => 'kg']);
var_dump($result->getId());
```

Код выведет:

```text
array(2) {
  ["UNIT"]=>
  string(2) "kg"
  ["LANG"]=>
  string(2) "en"
}
string(2) "kg"
```

## Смотрите также

- [AddResult::getPrimary](get-primary.md)
- [AddResult::setId](set-id.md)
