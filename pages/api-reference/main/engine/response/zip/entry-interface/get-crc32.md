---
title: Получить контрольную сумму EntryInterface::getCrc32
description: Метод EntryInterface::getCrc32 возвращает контрольную сумму CRC32 файла или пустую строку, если сумма неизвестна.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryInterface::getCrc32` возвращает контрольную сумму CRC32 файла. Архив ставит ее первым значением в строку списка файлов.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\Zip\EntryInterface`:

```php
public function getCrc32(): string;
```

## Возвращаемое значение

Метод возвращает строку с суммой в шестнадцатеричном виде, например `9c3c2ede`. Если сумма неизвестна, верните пустую строку или `-`. Архив сам заменяет пустую строку на `-`.

| Класс | Что возвращает метод |
| --- | --- |
| [FileEntry](../file-entry/get-crc32.md) | Сумму, которую передали в конструктор. По умолчанию — `-` |
| [DirectoryEntry](../directory-entry/get-crc32.md) | Всегда `0` |

## Что должна сделать реализация {#contract}

Вернуть сумму содержимого, которое веб-сервер отдаст по адресу из метода [getServerRelativeUrl](get-server-relative-url.md). Архив не проверяет сумму. Если сумма неверная, программа распаковки сообщит об ошибке в файле.

Чтобы посчитать сумму, PHP читает файл целиком. Поэтому сохраните сумму вместе с файлом или верните пустую строку. Не считайте сумму в методе при каждой отправке.

## Примеры

**Пример.** Элемент хранит готовую сумму или `null`. Код выводит результат метода для файла с готовой суммой и для файла без суммы:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoCrcEntry implements EntryInterface
{
    public function __construct(private readonly ?string $crc32)
    {
    }

    public function getPath(): string
    {
        return 'units.csv';
    }

    public function getSize(): int
    {
        return 23;
    }

    public function getServerRelativeUrl(): string
    {
        return '/upload/demo_api/units.csv';
    }

    public function getCrc32(): string
    {
        return $this->crc32 ?? '';
    }
}

$crc32 = hash('crc32b', "code;title\nkg;Kilogram\n");

var_dump((new DemoCrcEntry($crc32))->getCrc32());
var_dump((new DemoCrcEntry(null))->getCrc32());
```

Код выведет:

```text
string(8) "9c3c2ede"
string(0) ""
```

## Смотрите также

- [EntryInterface::getSize](get-size.md)
- [Как архив вызывает методы](index.md#calls)
