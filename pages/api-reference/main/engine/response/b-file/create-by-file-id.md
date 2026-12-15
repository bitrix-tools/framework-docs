---
title: Создать ответ по ID файла BFile::createByFileId
description: Метод BFile::createByFileId находит файл в таблице файлов по ID и создает ответ, который отдаст этот файл клиенту.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BFile::createByFileId` находит файл по ID методом `CFile::GetFileArray` и создает ответ, который отдаст этот файл клиенту.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\BFile`:

```php
public static function createByFileId($fileId, $name = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileId\* | `int` | Задает ID файла в таблице файлов |
| name | `string` или `null` | Задает имя файла для скачивания. По умолчанию — `null`, и ответ берет имя из ключа `ORIGINAL_NAME` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает новый объект `BFile`. Ответ берет MIME-тип из описания файла.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ObjectNotFoundException` | Файла с таким ID нет. Сообщение — `Could not find file (<ID>)` |

## Особенности

- Метод создает объект класса `BFile`, даже если его вызвать у наследника, например `ResizedImage`.
- Метод не проверяет права пользователя на файл. Проверьте их в действии до вызова.

## Примеры

**Пример.** Код создает ответ для существующего файла и для файла, которого нет:

```php
<?php
use Bitrix\Main\Engine\Response\BFile;
use Bitrix\Main\ObjectNotFoundException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fileId = \CFile::SaveFile(
    [
        'name' => 'demo_api_units.csv',
        'type' => 'text/csv',
        'content' => "code;title\nkg;Kilogram\n",
        'MODULE_ID' => 'main',
    ],
    'demo_api'
);

try
{
    $response = BFile::createByFileId($fileId);

    echo $response->getName() . ' ' . $response->getContentType() . PHP_EOL;

    try
    {
        BFile::createByFileId(999999999);
    }
    catch (ObjectNotFoundException $exception)
    {
        echo $exception->getMessage();
    }
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет:

```text
demo_api_units.csv text/csv
Could not find file (999999999)
```

## Смотрите также

- [BFile::createByFileData](create-by-file-data.md)
- [BFile::getFile](get-file.md)
