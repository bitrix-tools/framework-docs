---
title: Получить контрольную сумму FileEntry::getCrc32
description: Метод FileEntry::getCrc32 возвращает контрольную сумму CRC32 файла. Если сумма неизвестна, метод возвращает дефис.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileEntry::getCrc32` возвращает контрольную сумму CRC32 файла. Архив ставит ее первым значением в строку списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\FileEntry`:

```php
public function getCrc32(): string
```

## Возвращаемое значение

Метод возвращает строку, которую передали в конструктор, например `a1b2c3d4`. Если сумму не передали, метод возвращает `-`.

Класс [EntryBuilder](../entry-builder/index.md) не считает контрольную сумму, поэтому у его элементов метод всегда возвращает `-`.

## Примеры

**Пример.** Код создает элемент без контрольной суммы и элемент с суммой, посчитанной по строке:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\FileEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$withoutCrc = new FileEntry('units.csv', '/upload/demo_api/units.csv', 23);
$withCrc = new FileEntry('units.csv', '/upload/demo_api/units.csv', 23, hash('crc32b', "code;title\nkg;Kilogram\n"));

echo $withoutCrc->getCrc32() . PHP_EOL;
echo $withCrc->getCrc32();
```

Код выведет:

```text
-
9c3c2ede
```

## Смотрите также

- [FileEntry::__construct](construct.md)
- [FileEntry](index.md)
