---
title: File — ответ с файлом с диска
description: Класс Bitrix\Main\Engine\Response\File отдает клиенту файл с диска сервера по полному пути. Действие контроллера возвращает его как ответ.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `File` — HTTP-ответ, который отдает клиенту файл с диска сервера. Действие контроллера возвращает объект `File`, и ядро отправляет файл вместо JSON. Конструктор принимает полный путь к файлу, имя для скачивания и MIME-тип.

Файл должен лежать внутри корня сайта или во временном каталоге из константы `BX_TEMPORARY_FILES_DIRECTORY`. Если файл лежит в другом месте или по пути нет файла, клиент получит пустой ответ.

Браузер всегда скачивает файл с диска, даже если вызвать [showInline](show-inline.md) с `true`. Метод [setCacheTime](set-cache-time.md) разрешает браузеру кешировать файл.

Для файла, сохраненного через `CFile`, используйте наследника [BFile](../b-file/index.md). Класс `BFile` находит файл по ID или по массиву описания и может показать изображение в браузере.

Подробнее — в разделе [File](../../../../../framework/request-response.md#response-file) статьи «Request и Response» и в разделе [Вернуть файлы](../../../../../framework/controllers.md#return-files) статьи «Контроллеры».

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getPath](get-path.md) | Возвращает путь к файлу | |
| [setPath](set-path.md) | Задает путь к файлу | |
| [getName](get-name.md) | Возвращает имя файла для скачивания | |
| [setName](set-name.md) | Задает имя файла для скачивания | |
| [getContentType](get-content-type.md) | Возвращает MIME-тип ответа | |
| [setContentType](set-content-type.md) | Задает MIME-тип ответа | |
| [isShowInline](is-show-inline.md) | Проверяет, просит ли ответ браузер показать файл, а не скачать | |
| [showInline](show-inline.md) | Задает, просить ли браузер показать файл, а не скачать | |
| [getCacheTime](get-cache-time.md) | Возвращает время кеширования файла в браузере | |
| [setCacheTime](set-cache-time.md) | Задает время кеширования файла в браузере | |

## Наследование {#inheritance}

Класс наследует [HttpResponse](../../../http-response/index.md), а тот — абстрактный класс `Bitrix\Main\Response`.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct($path, $name = null, $contentType = 'application/octet-stream')` | Запоминает путь, имя и MIME-тип. Без имени берет имя файла из пути. Конструктор не проверяет, есть ли файл |
| `send()` | Отдает файл методом `CFile::ViewByUser`, а не тело ответа. Собирает заголовки `Content-Type`, `Content-Disposition` и `Cache-Control` из свойств объекта. Отключает быструю отдачу файла через веб-сервер. После отправки файла завершает работу приложения. Если файла нет или он лежит вне корня сайта и временного каталога, метод ничего не отправляет |

### Унаследованные методы {#inherited-methods}

Методы заголовков, cookie и статуса класс получает от [HttpResponse](../../../http-response/index.md#methods).

Если действие контроллера вернуло объект `File`, ядро делает его текущим ответом приложения. Тогда клиент получит заголовки, которые добавили в объект методом [addHeader](../../../http-response/add-header.md). Если передать объект в `Application::end` напрямую, клиент не получит эти заголовки.

Методы `setContent`, `appendContent`, `getContent` и `clear` работают как в классе `Bitrix\Main\Response`. Класс `File` не отправляет тело ответа.

## Наследники

Класс [BFile](../b-file/index.md) наследует `File`. Класс `BFile` отдает файл из таблицы файлов — файл, который сохранили через `CFile`.

## Примеры

**Пример.** Действие контроллера отдает файл с диска под именем `units.csv`. Код создает временный файл в корне сайта, запускает действие из консоли и удаляет файл в конце:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\File;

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

    public function downloadAction(): File
    {
        $path = Application::getDocumentRoot() . '/upload/demo_api_units.csv';

        return new File($path, 'units.csv', 'text/csv');
    }
}

$path = Application::getDocumentRoot() . '/upload/demo_api_units.csv';
file_put_contents($path, "code;title\nkg;Kilogram\n");

try
{
    $response = (new DemoUnitController())->run('download', [[]]);

    echo get_class($response) . ' ' . $response->getName() . ' ' . $response->getContentType();
}
finally
{
    unlink($path);
}
```

Код выведет `Bitrix\Main\Engine\Response\File units.csv text/csv`.

## Смотрите также

- [HttpResponse](../../../http-response/index.md)
- [BFile](../b-file/index.md)
- [Controller](../../controller/index.md)
- [Request и Response](../../../../../framework/request-response.md#response-file)
- [Контроллеры](../../../../../framework/controllers.md#return-files)
