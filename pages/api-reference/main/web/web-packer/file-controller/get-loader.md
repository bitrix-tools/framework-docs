---
title: Получить загрузчик файла FileController::getLoader
description: Метод FileController::getLoader возвращает загрузчик, который выдает тег script, JS-код загрузки и адрес собранного файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileController::getLoader` возвращает загрузчик файла — объект [Loader](../loader/index.md) для того файла, который задан методом [configureFile](configure-file.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\FileController`:

```php
public function getLoader()
```

## Возвращаемое значение

Объект [Bitrix\Main\Web\WebPacker\Loader](../loader/index.md). Метод создает его один раз и возвращает тот же объект при повторном вызове.

| Метод загрузчика | Что возвращает |
| --- | --- |
| `getString` | Тег `<script>` с кодом асинхронной загрузки файла |
| `getStringJs` | Только JS-код загрузки, без тега |
| `getFileUrl` | Адрес собранного файла |
| `setCacheTtl` | Период в секундах, с которым меняется параметр в адресе для сброса кеша браузера. По умолчанию — 60 |

## Особенности

- Адрес файла загрузчик берет из записи `b_file` по ID. Если файл еще не сохранен, `getStringJs` возвращает пустую строку, а `getString` — пустой тег `<script>`.
- Адрес строится от значения `main.webpacker.last_site_url` в файле `.settings.php`, а если его нет — от текущего сайта. Значение возвращает [Builder::getDefaultSiteUri](../builder/get-default-site-uri.md).
- Код загрузки вставляет тег `<script>` с атрибутом `async` и дописывает к адресу параметр, который меняется раз в период кеша.
- Метод назначает свой внутренний файл [Output\File](../output/file/index.md) выводом сборки. Объект, переданный в `setOutput`, после вызова заменяется.

## Примеры

**Пример.** Код собирает файл и выводит начало кода загрузки:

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
    $result = $controller->build();

    $loader = $controller->getLoader()->setCacheTtl(86400);

    echo mb_substr($loader->getStringJs(), 0, 80) . PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Код выведет:

```text
	(function(w,d,u){
		var s=d.createElement('script');s.async=true;s.src=u+'?'+(D
```

Первые 80 символов кода загрузки: остаток обрезан функцией `mb_substr`.

## Смотрите также

- [FileController::configureFile](configure-file.md)
- [FileController — сборка пакета в файл](index.md)
