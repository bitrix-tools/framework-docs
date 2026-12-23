---
title: Archive — ответ с zip-архивом из файлов сайта
description: Класс Bitrix\Main\Engine\Response\Zip\Archive отдает клиенту zip-архив из файлов сайта. PHP передает только список файлов, а модуль mod_zip веб-сервера nginx собирает архив.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\Zip`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Archive` — HTTP-ответ, который отдает клиенту несколько файлов сайта одним zip-архивом. PHP не упаковывает файлы и не читает их содержимое. Ответ передает веб-серверу список файлов, а модуль mod_zip веб-сервера nginx собирает из них архив. Поэтому архив из больших файлов не занимает память PHP.

Действие контроллера возвращает объект `Archive`, или код передает его в [Application::end](../../../../application/end.md). Порядок работы:

1. Создайте ответ конструктором `new Archive($name)`. Аргумент задает имя файла архива для скачивания.
2. Создайте элементы архива методами [EntryBuilder](../entry-builder/index.md) и добавьте их методом [addEntry](add-entry.md).
3. Проверьте методом [isEmpty](is-empty.md), что в архиве есть элементы, и отправьте ответ.

Архив принимает элементы трех классов:

- [FileEntry](../file-entry/index.md) — файл сайта,
- [Bitrix\Main\Engine\Response\Zip\DirectoryEntry](../directory-entry/index.md) — пустой каталог,
- `Bitrix\Main\Engine\Response\Zip\ArchiveEntry` — устаревший класс элемента. Для новых архивов создавайте элементы через `EntryBuilder`.

Для одного файла архив не нужен. Используйте ответ [BFile](../../b-file/index.md).

Подробнее — в разделе [Zip-архив](../../../../../../framework/request-response.md#response-zip) статьи «Request и Response».

## Что нужно на сервере {#server}

Ответ рассчитан на модуль mod_zip веб-сервера nginx. Конструктор добавляет заголовок `X-Archive-Files: zip`. Константа класса `MOD_ZIP_HEADER_NAME` хранит имя заголовка. Метод `send` записывает в тело ответа список файлов, по строке на элемент:

```text
<CRC32> <размер в байтах> <адрес файла от корня сайта> <путь в архиве>
```

Например, `- 23 /upload/demo_api/d40/units.csv docs/units.csv`. Если контрольная сумма неизвестна, на ее месте стоит `-`.

Чтобы клиент получил архив, настройте сервер так:

- Ответ PHP проходит через nginx с подключенным модулем mod_zip.
- Веб-сервер nginx отдает каждый файл из списка по его адресу. Модуль берет файлы по этим адресам и упаковывает их в архив.
- Для файлов в облачном хранилище nginx обрабатывает адреса вида `/upload/bx_cloud_upload/https.<хост>/<путь>` и забирает файл из хранилища.

Настройка `bx_cloud_upload` модуля `main` задает префикс адреса облачного файла, по умолчанию — `/upload/bx_cloud_upload/`. Быстрая отдача облачных файлов в `CFile` через заголовок `X-Accel-Redirect` строит адрес с тем же префиксом и той же заменой `https://` на `https.`. Если сервер уже отдает облачные файлы так, тот же `location` может обслужить и архив. Проверьте архив с облачным файлом на своем сервере.

Без mod_zip клиент получит не архив, а текстовый список файлов. Браузер сохранит его под именем архива. Ответ не задает заголовок `Content-Type`, поэтому клиент получит тип, который PHP ставит по умолчанию, обычно `text/html; charset=UTF-8`.

Модуль `main` не проверяет, есть ли на сервере mod_zip. Модуль `disk` проверяет сервер тестовым запросом в методе `isModInstalled` класса `Bitrix\Disk\ZipNginx\Configuration`.

{% note warning "" %}

Если отправить пустой архив, клиент не получит ответа. В пустом архиве остается заголовок `X-Archive-Files`, а тело ответа пустое. Модуль mod_zip считает пустой список файлов ошибкой и закрывает соединение, а в журнале ошибок nginx появляется запись `mod_zip: invalid file list from upstream`. Проверьте архив методом [isEmpty](is-empty.md) и для пустого архива верните другой ответ, например ошибку.

{% endnote %}

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [addEntry](add-entry.md) | Добавляет элемент в архив | |
| [isEmpty](is-empty.md) | Проверяет, что в архиве нет элементов | |

## Наследование {#inheritance}

Класс наследует [HttpResponse](../../../../http-response/index.md). Класс `HttpResponse` наследует абстрактный класс `Bitrix\Main\Response`.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct(string $name)` | Запоминает имя архива и добавляет заголовок `X-Archive-Files: zip`. Статус ответа и заголовок `Content-Type` не задает |
| `send()` | Если в архиве есть элементы, добавляет заголовок `Content-Disposition` и записывает в тело список файлов. Метод заменяет тело, которое задали раньше методом `setContent`. Затем отправляет ответ, как [HttpResponse](../../../../http-response/index.md). Метод отправляет пустой архив без `Content-Disposition` и с прежним телом, по умолчанию пустым |

Метод `send` строит заголовок `Content-Disposition` по шаблону `attachment; filename="<имя латиницей>"; filename*=utf-8''<имя в кодировке URL>`. Функция `CUtil::translit` переводит имя в латиницу по правилам языка текущего сайта. Функция заменяет пробелы дефисами и оставляет точку. Например, для имени `Отчет за май.zip` на русском языке получится `otchet-za-may.zip`.

### Унаследованные методы {#inherited-methods}

Методы заголовков, cookie и статуса работают как в классе [HttpResponse](../../../../http-response/index.md#methods).

Методы `setContent`, `appendContent`, `getContent` и `clear` работают как в классе `Bitrix\Main\Response`. Они перечислены на странице [HttpResponse](../../../../http-response/index.md#inherited-methods).

## Наследник класса {#extend}

Класс можно наследовать. Метод `send` вызывает два защищенных метода. Наследник может переопределить их:

| Метод | Что делает |
| --- | --- |
| `getFileList(): string` | Возвращает тело ответа — строки списка, разделенные символом `\n`. Переопределите, чтобы изменить список перед отправкой |
| `setContentDispositionHeader(): void` | Добавляет заголовок `Content-Disposition` с именем архива. Переопределите, чтобы задать имя по-другому |

Наследнику доступны защищенные свойства: `$name` — имя архива, `$entries` — массив добавленных элементов.

Например, класс `Bitrix\Disk\ZipNginx\Archive` модуля `disk` наследует `Archive`. Для пустого архива метод `send` этого класса удаляет заголовок `X-Archive-Files` и отдает пустой zip-архив вместо списка файлов.

## Примеры

**Пример 1.** Действие контроллера отдает файлы из таблицы файлов одним архивом и пропускает файлы, которых нет. Если не нашлось ни одного файла, действие возвращает ошибку. Код создает файл через `CFile`, запускает действие из консоли для этого файла и для файла, которого нет, и удаляет файл в конце:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;
use Bitrix\Main\Error;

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

    public function downloadAction(array $fileIds): ?Archive
    {
        $archive = new Archive('units.zip');
        $builder = new EntryBuilder();

        foreach ($fileIds as $fileId)
        {
            $entry = $builder->createFromFileId((int)$fileId, 'units/' . (int)$fileId . '.csv');
            if ($entry !== null)
            {
                $archive->addEntry($entry);
            }
        }

        if ($archive->isEmpty())
        {
            $this->addError(new Error('Files not found', 'FILES_NOT_FOUND'));

            return null;
        }

        return $archive;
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
    $controller = new DemoUnitController();

    $response = $controller->run('download', [['fileIds' => [$fileId, 999999999]]]);
    echo get_class($response) . PHP_EOL;

    $response = $controller->run('download', [['fileIds' => [999999999]]]);
    var_dump($response);
    echo $controller->getErrors()[0]->getMessage();
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет:

```text
Bitrix\Main\Engine\Response\Zip\Archive
NULL
Files not found
```

Действие не проверяет права пользователя на файлы. В рабочем коде проверьте их до вызова `createFromFileId`.

**Пример 2.** Код показывает заголовки и тело ответа, которые получит nginx. Код создает элементы напрямую, поэтому файлы для примера не нужны. Метод `send` очищает буфер вывода, поэтому код выводит заголовки после отправки. Запустите код из командной строки:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;
use Bitrix\Main\Engine\Response\Zip\FileEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$archive = new Archive('price.zip');
$archive->addEntry(new FileEntry('price/readme.txt', '/upload/demo_api/readme.txt', 5));
$archive->addEntry((new EntryBuilder())->createEmptyDirectory('price/empty/'));

$archive->send();

echo PHP_EOL;
echo 'X-Archive-Files: ' . $archive->getHeaders()->get('X-Archive-Files') . PHP_EOL;
echo 'Content-Disposition: ' . $archive->getHeaders()->get('Content-Disposition');
```

Код выведет:

```text
- 5 /upload/demo_api/readme.txt price/readme.txt
0 0 @directory price/empty/
X-Archive-Files: zip
Content-Disposition: attachment; filename="price.zip"; filename*=utf-8''price.zip
```

Первые две строки — тело ответа. Пустой каталог в списке получает адрес `@directory`, размер и контрольную сумму `0`.

## Смотрите также

- [EntryBuilder](../entry-builder/index.md)
- [FileEntry](../file-entry/index.md)
- [HttpResponse](../../../../http-response/index.md)
- [BFile](../../b-file/index.md)
- [Request и Response](../../../../../../framework/request-response.md#response-zip)
