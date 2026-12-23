---
title: Создать атрибуты по массиву данных без исключения ItemAttributes::tryBuildByFileData
description: Метод ItemAttributes::tryBuildByFileData создает атрибуты просмотрщика по массиву данных файла, а для массива без ID возвращает объект с типом unknown.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ItemAttributes::tryBuildByFileData` создает атрибуты просмотрщика по массиву данных файла. Если в массиве нет ключа `ID` или его значение пустое, вместо исключения метод возвращает объект с типом `unknown`.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public static function tryBuildByFileData(array $fileData, $sourceUri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileData\* | `array` | Задает данные файла с ключами таблицы файлов, например результат `CFile::GetFileArray` |
| sourceUri\* | `string` или `Uri` | Задает адрес, по которому браузер получит файл. Попадает в атрибут `data-src` |

Тип `sourceUri` описывает назначение аргумента. Сигнатура PHP объявляет только тип `fileData`. Какие ключи массива читает класс — на странице [buildByFileData](build-by-file-data.md).

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали. Для массива с непустым `ID` результат тот же, что у [buildByFileData](build-by-file-data.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Обработчик события [onPreviewRendererBuildList](../renderer/renderer/index.md#register) или [onTransformationBuildList](../transformation/transformation/index.md#register) модуля `main` вернул не массив либо массив с неподходящим классом |
| `\TypeError` | Код передал в `fileData` не массив, например `false` из метода `CFile::GetFileArray`, когда файла нет |

## Особенности

Перед вызовом приведите результат `CFile::GetFileArray` к массиву, например `$file ?: []`. Тогда для удаленного файла метод вернет объект с типом `unknown`. Если раньше в том же скрипте файл с MIME-типом `application/octet-stream` получил другой тип, метод вернет объект с этим типом, а не с `unknown`. Подробнее — на странице [buildAsUnknownType](build-as-unknown-type.md).

## Примеры

**Пример.** Код обрабатывает два массива. Во втором данных файла нет:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$files = [
    [
        'ID' => 15,
        'CONTENT_TYPE' => 'application/pdf',
        'ORIGINAL_NAME' => 'contract.pdf',
    ],
    [],
];

foreach ($files as $file)
{
    echo ItemAttributes::tryBuildByFileData($file, '/local/show-file.php')->getViewerType() . ' ';
}
```

Код выведет `document unknown`.

## Смотрите также

- [ItemAttributes::buildByFileData](build-by-file-data.md)
- [ItemAttributes::tryBuildByFileId](try-build-by-file-id.md)
- [ItemAttributes::buildAsUnknownType](build-as-unknown-type.md)
