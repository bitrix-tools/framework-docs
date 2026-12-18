---
title: Задать категорию письма Context::setCategory
description: Метод Context::setCategory записывает категорию письма, например внешнюю рассылку, и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setCategory` записывает категорию письма. Категорию задают константой класса, например `CAT_EXTERNAL` для внешнего письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setCategory($category)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| category\* | `int` | Категория письма. Обычно константа `CAT_EXTERNAL` |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Категорию задают, чтобы пометить письмо как внешнее. Модуль `sender` ставит `CAT_EXTERNAL` в контексте массовой рассылки, модули `crm` и `bizproc` — в контексте писем из активностей.

## Примеры

**Пример.** Код задает категорию внешнего письма и выводит сохраненное значение:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
$context->setCategory(Context::CAT_EXTERNAL);

echo $context->getCategory() . PHP_EOL;
```

Код выведет:

```text
1
```

## Смотрите также

- [Context::getCategory](get-category.md)
- [Context](index.md)
