---
title: Получить адрес файла Loader::getFileUrl
description: Метод Loader::getFileUrl возвращает адрес собранного файла, который читает у вывода Output\File, или пустую строку, если файл не сохранен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Loader::getFileUrl` возвращает адрес файла, для которого создан загрузчик.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function getFileUrl()
```

## Возвращаемое значение

Строка с адресом файла. Адрес строит [Output\File::getUri](../output/file/get-uri.md): к относительному пути добавляется адрес сайта из [Builder::getDefaultSiteUri](../builder/get-default-site-uri.md).

| Значение | Когда |
| --- | --- |
| Пустая строка | Файл не сохранен: у вывода нет ID или записи в `b_file` нет |
| Адрес вида `https://example.ru/upload/main/<SUBDIR>/<FILE>` | Файл сохранен |

## Особенности

- Загрузчик не запоминает адрес: при каждом вызове он запрашивает его у вывода. Сами записи `b_file` кеширует ядро.
- Атрибуты тега и период кеша на адрес не влияют: параметр для сброса кеша браузера дописывается только в JS-коде загрузки.

## Примеры

**Пример.** Код собирает файл и выводит его адрес:

```php
<?php
use Bitrix\Main\Web\WebPacker\FileController;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$controller = (new FileController())
    ->configureFile(null, 'main', 'demo_webpacker', 'demo_loader.js')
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
    $controller->build();

    $url = $controller->getLoader()->getFileUrl();

    echo preg_replace(
        "#(https?://[^/]+)?(/upload/main)/[^/']+/[^/']+#",
        'https://example.ru$2/<SUBDIR>/<FILE>',
        $url
    ), PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Например:

```text
https://example.ru/upload/main/<SUBDIR>/<FILE>
```

Каталог и имя файла ядро создает само, поэтому в выводе стоят условные обозначения.

## Смотрите также

- [Output\File::getUri](../output/file/get-uri.md)
- [Builder::getDefaultSiteUri](../builder/get-default-site-uri.md)
- [Получить код загрузки Loader::getStringJs](get-string-js.md)
