---
title: Задать формат Converter::setFormat
description: Метод Converter::setFormat заменяет формат преобразования объекта Converter и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::setFormat` заменяет формат преобразования. Новый формат действует для следующих вызовов [process](process.md). Метод не сохраняет константы старого формата. Чтобы добавить константу, объедините ее с результатом [getFormat](get-format.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Converter`:

```php
public function setFormat($format)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| format\* | `int` | Задает формат — константы класса, объединенные оператором `\|` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его, и метод не проверяет значение.

## Возвращаемое значение

Метод возвращает текущий объект `Converter`, поэтому вызов можно продолжить цепочкой.

## Примеры

**Пример.** Код переводит ключи в camelCase, затем добавляет к формату константу `VALUES`. После этого те же преобразования получают и значения:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = new Converter(Converter::KEYS | Converter::TO_CAMEL | Converter::LC_FIRST);
echo json_encode($converter->process(['UNIT_CODE' => 'BASE_UNIT'])) . "\n";

$data =
    $converter
        ->setFormat($converter->getFormat() | Converter::VALUES)
        ->process(['UNIT_CODE' => 'BASE_UNIT'])
;

echo json_encode($data);
```

Код выведет:

```text
{"unitCode":"BASE_UNIT"}
{"unitCode":"baseUnit"}
```

## Смотрите также

- [Converter::getFormat](get-format.md)
- [Converter::__construct](construct.md)
