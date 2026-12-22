---
title: Задать период кеша Loader::setCacheTtl
description: Метод Loader::setCacheTtl задает период в секундах, за который меняется параметр адреса файла и браузер заново запрашивает собранный скрипт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Loader::setCacheTtl` задает период кеша: к адресу файла добавляется параметр, который меняется раз в указанное число секунд.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function setCacheTtl($cacheTtl)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cacheTtl\* | `int` | Период в секундах. Значение приводится к целому |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Период по умолчанию — 60 секунд.
- В браузере параметр считается как частное от текущего времени: `Date.now()` делится на период в миллисекундах. Пока период не истек, браузер берет файл из кеша, после — запрашивает заново.
- Ноль заменяется одной секундой, поэтому кеш при таком периоде обновляется почти на каждом запросе. Отрицательное значение метод не проверяет, передавайте положительное число.

## Примеры

**Пример.** Код выводит делитель из кода загрузки для трех периодов:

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

    $loader = $controller->getLoader();

    foreach ([60, 3600, 0] as $ttl)
    {
        $loader->setCacheTtl($ttl);
        preg_match('#Date\.now\(\)/(\d+)\|0#', $loader->getStringJs(), $match);

        echo 'ttl ' . $ttl . ': делитель ' . $match[1] . PHP_EOL;
    }
}
finally
{
    $controller->delete();
}
```

Код выведет:

```text
ttl 60: делитель 60000
ttl 3600: делитель 3600000
ttl 0: делитель 1000
```

## Смотрите также

- [Получить код загрузки Loader::getStringJs](get-string-js.md)
- [Loader — загрузчик собранного файла WebPacker](index.md)
