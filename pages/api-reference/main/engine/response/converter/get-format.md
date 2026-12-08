---
title: Получить формат Converter::getFormat
description: Метод Converter::getFormat возвращает формат преобразования — битовую маску, которую задали в конструкторе или методом setFormat.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::getFormat` возвращает формат преобразования. Формат задают в [конструкторе](construct.md) или методом [setFormat](set-format.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Converter`:

```php
public function getFormat()
```

## Возвращаемое значение

Метод возвращает формат в том виде, в котором его задали. Обычно это целое число — битовая маска из констант класса.

## Примеры

**Пример.** Код проверяет, что формат объекта из `toJson` равен `OUTPUT_JSON_FORMAT` и включает константу `KEYS`:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = Converter::toJson();

var_dump(
    $converter->getFormat() === Converter::OUTPUT_JSON_FORMAT,
    ($converter->getFormat() & Converter::KEYS) !== 0
);
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [Converter::setFormat](set-format.md)
