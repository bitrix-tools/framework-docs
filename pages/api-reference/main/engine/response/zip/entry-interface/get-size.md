---
title: Получить размер файла EntryInterface::getSize
description: Метод EntryInterface::getSize возвращает размер файла в байтах для списка файлов zip-архива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryInterface::getSize` возвращает размер файла в байтах. Архив ставит размер вторым значением в строку списка файлов.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\Zip\EntryInterface`:

```php
public function getSize(): int;
```

## Возвращаемое значение

Метод возвращает целое число — размер в байтах.

| Класс | Что возвращает метод |
| --- | --- |
| [FileEntry](../file-entry/get-size.md) | Размер, который передали в конструктор |
| [DirectoryEntry](../directory-entry/get-size.md) | Всегда `0` |

## Что должна сделать реализация {#contract}

Вернуть размер файла, который веб-сервер отдаст по адресу из метода [getServerRelativeUrl](get-server-relative-url.md). Архив не сверяет размер с файлом. Если размер не совпадет, клиент получит поврежденный архив.

Когда размер хранится в таблице, обновляйте его вместе с файлом. Метод объявляет тип возврата `int`, поэтому приводите значение из базы данных к целому числу.

## Примеры

**Пример.** Элемент получает размер строкой, как его возвращает база данных, и приводит строку к целому числу:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoRowEntry implements EntryInterface
{
    public function __construct(private readonly array $row)
    {
    }

    public function getPath(): string
    {
        return $this->row['NAME'];
    }

    public function getSize(): int
    {
        return (int)$this->row['SIZE'];
    }

    public function getServerRelativeUrl(): string
    {
        return '/upload/demo_api/units.csv';
    }

    public function getCrc32(): string
    {
        return '';
    }
}

$entry = new DemoRowEntry(['NAME' => 'units.csv', 'SIZE' => '23']);

var_dump($entry->getSize());
```

Код выведет `int(23)`.

## Смотрите также

- [EntryInterface::getCrc32](get-crc32.md)
- [Как архив вызывает методы](index.md#calls)
