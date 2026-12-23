---
title: FileRemoved — файл, который пользователь убрал из загрузки
description: 'Класс Bitrix\Main\UI\Uploader\FileRemoved описывает файл, который пользователь убрал из поля загрузки до сохранения формы.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Uploader`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileRemoved` описывает файл, который пользователь убрал из поля загрузки. Подсистема [Uploader](../../../../../ui/uploader.md) создает такой объект вместо [File](../file/index.md), если в данных файла из запроса есть ключ `removed`.

Код приложения обычно не создает объект сам. Обработчик события `onPackageIsFinished` получает данные убранного файла, а свойство `$files` класса `Package` содержит сам объект. Проверяйте такие данные и объекты, чтобы не сохранить файл, от которого пользователь отказался.

Класс не наследует `File` и объявляет только часть методов этого класса. Перед вызовом других методов, например `getFile`, проверьте тип объекта оператором `instanceof`.

## Как отличить убранный файл {#detect}

В ответе пакета ключ `status` убранного файла равен `uploaded`, как у загруженного. Причина в том, что метод [isUploaded](is-uploaded.md) всегда возвращает `true`. Пакет учитывает такой файл как обработанный и не ждет его данные.

Проверяйте ключ `uploadStatus`. У убранного файла он равен `removed`, а ключа `files` с временными файлами в данных нет.

**Пример.** Обработчик события `onPackageIsFinished` не включает в список убранные файлы и файлы с ошибкой. Переменная `$uploader` содержит объект `Bitrix\Main\UI\Uploader\Uploader`:

```php
$uploader->setHandler(
    'onPackageIsFinished',
    function (&$log, &$cidLog, &$post, &$response, &$error)
    {
        $uploadedFiles = [];

        foreach ($response as $fileId => $file)
        {
            if ($file['uploadStatus'] === 'removed' || $file['status'] !== 'uploaded')
            {
                continue;
            }

            $uploadedFiles[$fileId] = $file;
        }

        // Обработайте $uploadedFiles
    }
);
```

Массив `$response` содержит только файлы текущего запроса. Если браузер отправил пакет несколькими запросами, файлов из предыдущих запросов в нем нет. Чтобы обработать каждый загруженный файл, используйте событие `onFileIsUploaded`. Для убранного файла подсистема не вызывает это событие.

## Что происходит с файлом на диске {#storage}

Класс только отвязывает файл от поля загрузки в сессии. Он не удаляет загруженные данные из временного каталога. Подсистема создает этот каталог на 12 часов. После этого срока ядро само удаляет каталог.

Класс не удаляет файл, который код уже сохранил в файловое хранилище. Чтобы удалить такой файл, сначала проверьте право пользователя на него, а затем вызовите `CFile::Delete`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект и отвязывает файл от поля загрузки | |
| [getId](get-id.md) | Возвращает идентификатор файла из запроса | |
| [getHash](get-hash.md) | Возвращает хеш файла | |
| [getName](get-name.md) | Возвращает имя файла | |
| [toArray](to-array.md) | Возвращает все данные файла массивом | |
| [isUploaded](is-uploaded.md) | Всегда возвращает `true` | |
| [hasError](has-error.md) | Всегда возвращает `false` | |

## Примеры

**Пример.** Код привязывает файл к полю загрузки, создает объект убранного файла и проверяет привязку. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

```php
<?php
use Bitrix\Main\UI\FileInputUtility;
use Bitrix\Main\UI\Uploader\FileRemoved;
use Bitrix\Main\UI\Uploader\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPackage extends Package
{
    public function __construct(string $cid)
    {
        $this->setCid($cid);
    }
}

$cid = FileInputUtility::instance()->registerControl('', 'demo_api_documents');

$fileInput = FileInputUtility::instance();
$fileInput->registerFile($cid, 'file1700000000');

$file = new FileRemoved(new DemoPackage($cid), [
    'id' => 'file1700000000',
    'name' => 'report.pdf',
]);

echo $file->getName() . PHP_EOL;
var_dump($fileInput->checkFile($cid, $file->getHash()));
```

Код выведет:

```text
report.pdf
bool(false)
```

## Смотрите также

- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
- [File](../file/index.md)
- [FileInputUtility](../../file-input-utility/index.md)
