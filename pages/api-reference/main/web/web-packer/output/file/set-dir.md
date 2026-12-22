---
title: Задать подкаталог файла File::setDir
description: Метод Output\File::setDir задает подкаталог, в который сохраняется файл сборки, когда портал сохраняет исходные имена файлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setDir` задает подкаталог для файла сборки внутри каталога модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setDir($dir)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dir\* | `string` | Подкаталог относительно каталога модуля, например `demo_webpacker` |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Значение передается в сохранение файла. Подкаталог применяется, когда на портале включено сохранение исходных имен файлов (опция `main.save_original_file_name`); иначе ядро создает свой подкаталог внутри каталога модуля и имя файла заменяет на собственное.
- Пустое значение равнозначно отсутствию подкаталога.
- На адрес файла метод напрямую не влияет: адрес строится по записи `b_file`.

## Примеры

**Пример.** Код сохраняет файл с подкаталогом и выводит первый каталог записи:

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

$file = (new File())
    ->setModuleId('main')
    ->setDir('demo_webpacker')
    ->setName('demo_dir.js');

try
{
    $result = $file->output($builder);
    $record = \CFile::GetFileArray($result->getId());

    echo 'Первый каталог записи: ', explode('/', $record['SUBDIR'])[0], PHP_EOL;
    echo 'Каталог из setDir: ',
        str_starts_with($record['SUBDIR'], 'main/demo_webpacker') ? 'применен' : 'не применен',
        PHP_EOL;
}
finally
{
    $file->remove();
}
```

Например:

```text
Первый каталог записи: main
Каталог из setDir: не применен
```

Первый каталог записи — каталог модуля. Подкаталога из `setDir` в записи нет, потому что ядро создало свой. Так бывает, когда сохранение исходных имен файлов выключено.

## Смотрите также

- [Задать имя файла File::setName](set-name.md)
- [Задать каталог загрузки File::setUploadDir](set-upload-dir.md)
