---
title: Получить тег скрипта Loader::getString
description: Метод Loader::getString возвращает готовый тег script с атрибутами и кодом, который асинхронно подключает собранный файл.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Loader::getString` возвращает тег `<script>` с кодом загрузки файла и заданными атрибутами. Его вставляют в HTML страницы как есть.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function getString()
```

## Возвращаемое значение

Строка с тегом `<script>`. Внутри тега — код [getStringJs](get-string-js.md), в открывающем теге — атрибуты из [setTagAttributes](set-tag-attributes.md) и атрибут `data-skip-moving` от [setSkipMoving](set-skip-moving.md).

| Значение | Когда |
| --- | --- |
| Тег с пустым содержимым | Файл не сохранен: код загрузки пуст |
| Тег с кодом загрузки | Файл сохранен |

## Особенности

- Открывающий тег, код загрузки и закрывающий тег стоят на отдельных строках.
- Метод не проверяет, что страница уже содержит хотя бы один тег `<script>`: код загрузки вставляет новый тег перед первым найденным.
- Тег можно вывести до или после основного содержимого. Если не нужен перенос в конец страницы, включите [setSkipMoving](set-skip-moving.md).

## Примеры

**Пример.** Код собирает файл, включает период кеша в один час, задает атрибут `data-loader` и выводит тег:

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

    $loader = $controller->getLoader()
        ->setCacheTtl(3600)
        ->setTagAttributes(['data-loader' => 'demo']);

    echo preg_replace(
        "#(https?://[^/]+)?(/upload/main)/[^/']+/[^/']+#",
        'https://example.ru$2/<SUBDIR>/<FILE>',
        $loader->getString()
    ), PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Например:

```text
<script data-loader="demo">
	(function(w,d,u){
		var s=d.createElement('script');s.async=true;s.src=u+'?'+(Date.now()/3600000|0);
		var h=d.getElementsByTagName('script')[0];h.parentNode.insertBefore(s,h);
	})(window,document,'https://example.ru/upload/main/<SUBDIR>/<FILE>');
</script>
```

## Смотрите также

- [Получить код загрузки Loader::getStringJs](get-string-js.md)
- [Задать атрибуты тега Loader::setTagAttributes](set-tag-attributes.md)
- [FileController::getLoader](../file-controller/get-loader.md)
