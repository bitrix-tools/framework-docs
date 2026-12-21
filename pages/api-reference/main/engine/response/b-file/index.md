---
title: BFile — ответ с файлом из таблицы файлов
description: Класс Bitrix\Main\Engine\Response\BFile отдает клиенту файл, сохраненный через CFile, по ID или по массиву описания файла. Действие контроллера возвращает его как ответ.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `BFile` — HTTP-ответ, который отдает клиенту файл из таблицы файлов, то есть файл, сохраненный методом `CFile::SaveFile`. Действие контроллера возвращает объект `BFile`, и ядро отправляет файл вместо JSON.

Ответ создают статические методы:

- [createByFileId](create-by-file-id.md) — по ID файла,
- [createByFileData](create-by-file-data.md) — по массиву описания файла, например из `CFile::GetFileArray`.

По умолчанию браузер скачивает файл под исходным именем. Имя для скачивания задает второй аргумент обоих методов. Метод `showInline(true)` просит браузер показать файл, а метод `setCacheTime` разрешает браузеру кешировать его.

Для файла с диска, который не сохраняли через `CFile`, используйте родительский класс [Bitrix\Main\Engine\Response\File](../file/index.md).

Подробнее — в разделе [BFile](../../../../../framework/request-response.md#response-bfile) статьи «Request и Response» и в разделе [Вернуть файлы](../../../../../framework/controllers.md#return-files) статьи «Контроллеры».

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createByFileId](create-by-file-id.md) | Создает ответ по ID файла | |
| [createByFileData](create-by-file-data.md) | Создает ответ по массиву описания файла | |
| [getFile](get-file.md) | Возвращает массив описания файла | |

## Наследование

Класс наследует [Bitrix\Main\Engine\Response\File](../file/index.md). Класс `File` наследует [HttpResponse](../../../http-response/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct(array $file, $name = null)` | Принимает массив описания файла вместо пути. Без имени берет имя из ключа `ORIGINAL_NAME`, MIME-тип — из ключа `CONTENT_TYPE`. Путь ответа остается `null`. Конструктор не проверяет массив. Без этих ключей имя будет пустой строкой, а тип — `null` |
| `send()` | Класс не переопределяет метод, но меняет защищенные методы `prepareFile` и `prepareOptions`, которые он вызывает. Поэтому `send` отдает файл из массива описания методом `CFile::ViewByUser`, а не файл по пути `getPath`. В отличие от `File`, не отключает быструю отдачу файла. Быструю отдачу включает настройка `bx_fast_download` модуля `main` |

### Унаследованные методы

Методы `getName`, `setName`, `getContentType`, `setContentType`, `isShowInline`, `showInline`, `getCacheTime`, `setCacheTime`, `getPath` и `setPath` работают как в классе `File`. Путь из `setPath` на отправку `BFile` не влияет.

Методы заголовков, cookie и статуса класс получает от [HttpResponse](../../../http-response/index.md#methods).

## Наследники

Класс [Bitrix\Main\Engine\Response\ResizedImage](../resized-image/index.md) наследует `BFile`. Он отдает изображение, уменьшенное до заданных размеров.

## Примеры

**Пример.** Действие контроллера возвращает файл по ID под именем `units.csv`. Код создает файл через `CFile`, запускает действие из консоли и удаляет файл в конце:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\BFile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return [
            'download' => [
                'prefilters' => [],
            ],
        ];
    }

    public function downloadAction(int $fileId): BFile
    {
        return BFile::createByFileId($fileId, 'units.csv');
    }
}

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
    $response = (new DemoUnitController())->run('download', [['fileId' => $fileId]]);

    echo get_class($response) . ' ' . $response->getName() . ' ' . $response->getContentType();
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет `Bitrix\Main\Engine\Response\BFile units.csv text/csv`.

## Смотрите также

- [HttpResponse](../../../http-response/index.md)
- [Controller](../../controller/index.md)
- [Request и Response](../../../../../framework/request-response.md#response-bfile)
- [Контроллеры](../../../../../framework/controllers.md#return-files)
