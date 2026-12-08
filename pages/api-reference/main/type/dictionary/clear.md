---
title: Очистить словарь Dictionary::clear
description: Метод Dictionary::clear удаляет все значения словаря.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::clear` удаляет все значения словаря. После вызова словарь пустой.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function clear()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Наследники `ParameterDictionary`, например [Request](../../request/index.md) и [HttpRequest](../../http-request/index.md), не запрещают вызов `clear`. Метод без исключения очищает общий словарь запроса, который читают `get` и `[]`. Методы `getQueryList`, `getPostList`, `getQuery` и `getPost` возвращают прежние параметры.

## Примеры

**Пример.** Код очищает словарь и проверяет, что значений не осталось:

```php
<?php
use Bitrix\Main\Type\Dictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = new Dictionary(['kg' => 'Kilogram', 'm' => 'Meter']);

$units->clear();

var_dump($units->isEmpty());
```

Код выведет `bool(true)`.

## Смотрите также

- [Dictionary::isEmpty](is-empty.md)
- [Dictionary::setValues](set-values.md)
