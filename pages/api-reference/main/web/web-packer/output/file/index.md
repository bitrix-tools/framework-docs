---
title: File — вывод сборки WebPacker в файл
description: Класс Bitrix\Main\Web\WebPacker\Output\File сохраняет собранный пакет в файл модуля через CFile и выдает адрес этого файла.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker\Output`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс записывает собранный пакет в файл портала и возвращает адрес файла для загрузчика на странице. Вывод в файл — режим по умолчанию у [FileController](../../file-controller/index.md): контроллер сам создает объект `File` и настраивает его методами `setId`, `setModuleId`, `setDir` и `setName`.

Свой объект `File` создают, когда файл нужно сохранить в нестандартном месте или под своим именем: например, из обработчика, который собирает пакет без контроллера.

Файл хранится в `b_file` с кодом модуля и типом содержимого. Адрес для страницы выдает [getUri](get-uri.md), а тег скрипта — [Loader](../../loader/index.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [removeById](remove-by-id.md) | Удаляет файл по ID | |
| [setContent](set-content.md) | Запоминает содержимое сборки | |
| [setId](set-id.md) | Задает ID прошлого файла | |
| [getId](get-id.md) | Возвращает ID файла | |
| [setModuleId](set-module-id.md) | Задает модуль файла | |
| [setUploadDir](set-upload-dir.md) | Задает каталог загрузки для адреса | |
| [setDir](set-dir.md) | Задает подкаталог файла | |
| [setName](set-name.md) | Задает имя файла | |
| [setType](set-type.md) | Задает тип содержимого | |
| [remove](remove.md) | Удаляет сохраненный файл | |
| [getUri](get-uri.md) | Возвращает адрес файла | |

## Реализация методов базового класса {#implemented-methods}

Базовый класс `Bitrix\Main\Web\WebPacker\Output\Base` собственной страницы не имеет. Его метод `output` возвращает [Output\Result](../result/index.md) с содержимым сборки.

| Метод | Особенность реализации |
| --- | --- |
| `output` | Сохраняет содержимое в файл модуля и возвращает `Result` с ID файла и содержимым. Без модуля бросает `SystemException` с текстом `Module ID is empty.`, без имени — `File name is empty.`. Прежний файл по ID удаляется. Тип содержимого берется из `setType`, а без него определяется по расширению имени; неизвестное расширение дает `text/plain`. Если ID не получен, в результат добавляется ошибка `Empty file ID.` |

## Особенности

- Сеттеры только запоминают значения и возвращают текущий объект. Файл появляется при вызове `output`.
- Файл записывается через `CFile::SaveFile` в каталог модуля. Имя файла ядро заменяет на собственное, если на портале выключено сохранение исходных имен.
- Содержимое из [setContent](set-content.md) в файл не попадает: `output` записывает результат сборки.
- Адрес файла строится при каждом вызове [getUri](get-uri.md) по записи `b_file`.

## Примеры

**Пример.** Код собирает пакет через [FileController](../../file-controller/index.md) и выводит класс вывода, признак сохранения и адрес файла:

```php
<?php
use Bitrix\Main\Web\WebPacker\FileController;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\File;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$controller = (new FileController())
    ->configureFile(null, 'main', 'demo_webpacker', 'demo_file.js')
    ->addModule(
        new Module(
            'demo.module',
            (new Package())->addAsset(
                (new JsAsset())->setContent("console.log('demo');")
            )
        )
    );

try
{
    $result = $controller->build();
    $output = $controller->getOutput();

    echo $output instanceof File ? 'Вывод в файл' : 'Другой вывод', PHP_EOL;
    echo 'ID больше нуля: ', $result->getId() > 0 ? 'да' : 'нет', PHP_EOL;
    echo 'Адрес: ', preg_replace(
        "#(https?://[^/]+)?(/upload/main)/[^/']+/[^/']+#",
        'https://example.ru$2/<SUBDIR>/<FILE>',
        $output->getUri()
    ), PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Например:

```text
Вывод в файл
ID больше нуля: да
Адрес: https://example.ru/upload/main/<SUBDIR>/<FILE>
```

Каталог и имя файла ядро создает само, поэтому в выводе стоят условные обозначения.

## Смотрите также

- [FileController — сборка пакета в файл](../../file-controller/index.md)
- [Loader — загрузчик собранного файла WebPacker](../../loader/index.md)
- [Result — результат сборки WebPacker](../result/index.md)
