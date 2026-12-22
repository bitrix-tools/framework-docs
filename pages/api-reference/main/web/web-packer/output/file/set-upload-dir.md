---
title: Задать каталог загрузки File::setUploadDir
description: Метод Output\File::setUploadDir задает каталог загрузки, из которого собирается адрес файла, если CFile::GetFileArray не вернул готовый путь.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setUploadDir` задает каталог загрузки, который используется при сборке адреса файла.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setUploadDir($uploadDir)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uploadDir\* | `string` | Каталог загрузки относительно корня сайта, например `upload` |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Каталог нужен только для случая, когда в результате `CFile::GetFileArray` пустое поле `SRC`. Тогда [getUri](get-uri.md) собирает путь из каталога загрузки, подкаталога и имени файла.
- Если `SRC` заполнено, каталог на адрес не влияет: сохраненный файл всегда получает готовый путь.
- Каталог не задан — берется значение опции `main` с кодом `upload_dir`, по умолчанию `upload`.
- На место сохранения файла метод не влияет: файл пишется в каталог модуля.

## Примеры

**Пример.** Код собирает файл, запоминает адрес и проверяет, что после смены каталога адрес не изменился:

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

$file = (new File())->setModuleId('main')->setName('demo_upload.js');

try
{
    $result = $file->output($builder);
    $record = \CFile::GetFileArray($result->getId());

    echo 'SRC записи заполнен: ', $record['SRC'] ? 'да' : 'нет', PHP_EOL;

    $before = $file->getUri();
    $file->setUploadDir('demo_upload');

    echo 'Адрес не изменился: ', $before === $file->getUri() ? 'да' : 'нет', PHP_EOL;
}
finally
{
    $file->remove();
}
```

Код выведет:

```text
SRC записи заполнен: да
Адрес не изменился: да
```

## Смотрите также

- [Получить адрес файла File::getUri](get-uri.md)
- [Задать подкаталог файла File::setDir](set-dir.md)
