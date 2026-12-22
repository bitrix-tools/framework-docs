---
title: Получить адрес файла File::getUri
description: Метод Output\File::getUri возвращает адрес сохраненного файла сборки или пустую строку, если файла нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getUri` возвращает адрес файла сборки для страницы.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function getUri()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| Пустая строка | ID не задан или записи `b_file` с таким ID нет |
| Адрес с сайтом | `CFile::GetFileArray` вернул путь в поле `SRC`: к относительному пути добавляется адрес сайта |
| Адрес из `SRC` без изменений | В `SRC` уже полный адрес с `http` или `https` — он возвращается как есть |
| Адрес из каталога загрузки | Поле `SRC` пустое: адрес собирается из каталога загрузки, подкаталога и имени файла |

Адрес сайта берет [Builder::getDefaultSiteUri](../../builder/get-default-site-uri.md).

## Особенности

- Объект не запоминает адрес: при каждом вызове он запрашивает данные файла через `CFile::GetFileArray`. Сами записи `b_file` кеширует ядро.
- Каталог загрузки берется из [setUploadDir](set-upload-dir.md), а если он не задан — из опции `main` с кодом `upload_dir`.
- Для нормализации адреса метод проверяет только начало строки: адрес, который начинается с `http://` или `https://`, возвращается без изменений.

## Примеры

**Пример.** Код смотрит адрес до сохранения файла и после:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\File;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = (new Builder())->addModule(
    new Module(
        'demo.module',
        (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"))
    )
);

$file = (new File())->setModuleId('main')->setName('demo_uri.js');

try
{
    echo 'Без файла: ', var_export($file->getUri(), true), PHP_EOL;

    $file->output($builder);

    echo 'С файлом: ', preg_replace(
        "#(https?://[^/]+)?(/upload/main)/[^/']+/[^/']+#",
        'https://example.ru$2/<SUBDIR>/<FILE>',
        $file->getUri()
    ), PHP_EOL;
}
finally
{
    $file->remove();
}
```

Например:

```text
Без файла: ''
С файлом: https://example.ru/upload/main/<SUBDIR>/<FILE>
```

## Смотрите также

- [Задать каталог загрузки File::setUploadDir](set-upload-dir.md)
- [Builder::getDefaultSiteUri](../../builder/get-default-site-uri.md)
- [Получить адрес файла Loader::getFileUrl](../../loader/get-file-url.md)
