---
title: Получить код загрузки Loader::getStringJs
description: Метод Loader::getStringJs возвращает JS-код, который асинхронно подключает собранный файл, или пустую строку, если файл не сохранен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Loader::getStringJs` возвращает только код загрузки, без тега `<script>`. Его берут, когда тег формируют сами, например выводят скрипт в собственном шаблоне.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function getStringJs()
```

## Возвращаемое значение

Строка с JS-кодом. Код создает тег `<script>` с атрибутом `async`, подставляет адрес файла и параметр для сброса кеша браузера и вставляет тег перед первым скриптом страницы.

| Значение | Когда |
| --- | --- |
| Пустая строка | Файл не сохранен: адрес файла пуст |
| Код загрузки | Файл сохранен |

## Особенности

- Параметр кеша считается от периода из [setCacheTtl](set-cache-ttl.md): `Date.now()` делится на период в миллисекундах, дробная часть отбрасывается.
- Код написан как самовызывающаяся функция: он выполняется сразу при подключении и не оставляет глобальных переменных.
- Адрес файла попадает в код в одинарных кавычках и не экранируется. Адрес строит [Output\File::getUri](../output/file/get-uri.md).

## Примеры

**Пример.** Код собирает файл и выводит код загрузки с периодом кеша в один час:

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

    echo preg_replace(
        "#(https?://[^/]+)?(/upload/main)/[^/']+/[^/']+#",
        'https://example.ru$2/<SUBDIR>/<FILE>',
        $controller->getLoader()->setCacheTtl(3600)->getStringJs()
    ), PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Например:

```text
	(function(w,d,u){
		var s=d.createElement('script');s.async=true;s.src=u+'?'+(Date.now()/3600000|0);
		var h=d.getElementsByTagName('script')[0];h.parentNode.insertBefore(s,h);
	})(window,document,'https://example.ru/upload/main/<SUBDIR>/<FILE>');
```

## Смотрите также

- [Получить тег скрипта Loader::getString](get-string.md)
- [Задать период кеша Loader::setCacheTtl](set-cache-ttl.md)
