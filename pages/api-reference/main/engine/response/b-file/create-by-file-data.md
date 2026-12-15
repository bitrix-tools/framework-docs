---
title: Создать ответ по описанию файла BFile::createByFileData
description: Метод BFile::createByFileData создает ответ по массиву описания файла, который вернул CFile::GetFileArray, без повторного запроса к таблице файлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BFile::createByFileData` создает ответ по массиву описания файла. Вызывайте его, когда массив уже получили, например методом `CFile::GetFileArray`. Тогда метод не обращается к таблице файлов повторно.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\BFile`:

```php
public static function createByFileData(array $file, $name = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file\* | `array` | Задает описание файла в формате `CFile::GetFileArray`. Ответ берет имя из ключа `ORIGINAL_NAME`, MIME-тип — из ключа `CONTENT_TYPE` |
| name | `string` или `null` | Задает имя файла для скачивания. По умолчанию — `null`, и ответ берет имя из ключа `ORIGINAL_NAME` |

Тип `name` описывает назначение аргумента. Сигнатура PHP объявляет только тип `file`.

## Возвращаемое значение

Метод возвращает новый объект `BFile`.

## Особенности

- Метод не проверяет массив. Если в нем нет ключей `ORIGINAL_NAME` и `CONTENT_TYPE`, ответ получит пустое имя и MIME-тип `null`.
- Метод создает объект класса `BFile`, даже если его вызвать у наследника.

## Примеры

**Пример.** Код получает описание файла и создает ответ с другим именем для скачивания:

```php
<?php
use Bitrix\Main\Engine\Response\BFile;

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
    $file = \CFile::GetFileArray($fileId);
    $response = BFile::createByFileData($file, 'units.csv');

    echo $response->getName() . ' ' . $file['ORIGINAL_NAME'];
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет `units.csv demo_api_units.csv`.

## Смотрите также

- [BFile::createByFileId](create-by-file-id.md)
- [BFile::getFile](get-file.md)
