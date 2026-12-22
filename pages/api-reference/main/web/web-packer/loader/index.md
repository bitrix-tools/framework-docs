---
title: Loader — загрузчик собранного файла WebPacker
description: Класс Bitrix\Main\Web\WebPacker\Loader выдает тег script или JS-код, который асинхронно подключает собранный файл пакета к странице.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс собирает фрагмент страницы, который подключает готовый файл пакета: тег `<script>` или только JS-код загрузки. Загрузчик возвращает [FileController::getLoader](../file-controller/get-loader.md) после сборки файла.

Берите загрузчик, когда файл уже сохранен и его нужно вывести на странице: в шаблоне компонента, в обработчике события или в собственном HTML-ответе.

Адрес файла загрузчик читает у [Output\File](../output/file/index.md) через `getUri`. Пока файл не сохранен, загрузчик выдает пустую строку вместо JS-кода.

Скрипт подключается асинхронно: код создает тег `<script>` с атрибутом `async` и вставляет его перед первым скриптом страницы.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает загрузчик для файла вывода | |
| [setCacheTtl](set-cache-ttl.md) | Задает период, с которым меняется параметр в адресе файла | |
| [setSkipMoving](set-skip-moving.md) | Запрещает переносить тег в конец страницы | |
| [setTagAttributes](set-tag-attributes.md) | Задает атрибуты тега `script` | |
| [getFileUrl](get-file-url.md) | Возвращает адрес собранного файла | |
| [getString](get-string.md) | Возвращает тег `script` с кодом загрузки | |
| [getStringJs](get-string-js.md) | Возвращает только код загрузки | |

## Примеры

**Пример.** Код собирает файл через [FileController](../file-controller/index.md) и выводит тег скрипта вместе с адресом файла:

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

    $loader = $controller->getLoader()->setCacheTtl(3600);
    $normalize = static fn(string $value): string => preg_replace(
        "#(https?://[^/]+)?(/upload/main)/[^/']+/[^/']+#",
        'https://example.ru$2/<SUBDIR>/<FILE>',
        $value
    );

    echo $normalize($loader->getString()), PHP_EOL;
    echo 'Адрес: ' . $normalize($loader->getFileUrl()), PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Например:

```text
<script>
	(function(w,d,u){
		var s=d.createElement('script');s.async=true;s.src=u+'?'+(Date.now()/3600000|0);
		var h=d.getElementsByTagName('script')[0];h.parentNode.insertBefore(s,h);
	})(window,document,'https://example.ru/upload/main/<SUBDIR>/<FILE>');
</script>
Адрес: https://example.ru/upload/main/<SUBDIR>/<FILE>
```

Каталог `<SUBDIR>` и имя `<FILE>` ядро создает само при сохранении файла, поэтому в выводе стоят условные обозначения, а адрес сайта заменен на `example.ru`.

## Смотрите также

- [FileController — сборка пакета в файл](../file-controller/index.md)
- [Output\File — вывод сборки в файл](../output/file/index.md)
