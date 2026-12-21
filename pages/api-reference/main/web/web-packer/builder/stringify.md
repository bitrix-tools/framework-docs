---
title: Получить код пакета строкой Builder::stringify
description: Метод Builder::stringify собирает модули сборки в одну строку JS и оборачивает ее в замыкание.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::stringify` собирает пакет в строку JS и возвращает ее. Файл при этом не создается.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function stringify()
```

## Возвращаемое значение

Строка с кодом пакета. Код каждого модуля обернут в замыкание `;(function () { … })();`, и весь пакет — тоже.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\InvalidOperationException` | В пакете есть стили, верстка или языковые фразы, а расширение `ui.webpacker` не добавлено методом [addExtension](add-extension.md) |

## Особенности

- Код скриптов попадает в строку как есть, а стили, верстка и языковые фразы передаются загрузчику отдельными вызовами: `module.loadResources(…)` и `module.messages = …`.
- С ядром загрузчика строка начинается с `var webPacker = {"address": …}`, где `address` — адрес сайта из [getDefaultSiteUri](get-default-site-uri.md).
- Модуль ядра `ui.webpacker` в строке не создается вызовом `new webPacker.module`: ядро и есть загрузчик.
- Собранный код модулей ядра занимает сотни килобайт. В примерах его проверяют поиском подстроки, а не печатают целиком.
- Ошибка приходит до возврата строки: при отсутствии ядра метод бросает исключение, а не отдает код без стилей.

## Примеры

**Пример.** Код собирает пакет из скрипта и выводит первые строки, конец пакета и сообщение об ошибке для стилей:

```php
<?php
use Bitrix\Main\InvalidOperationException;
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));
$js = (new Builder())->addModule(new Module('demo.module', $package))->stringify();

$lines = explode("\n", $js);
echo $lines[0] . PHP_EOL;
echo $lines[1] . PHP_EOL;
echo $lines[2] . PHP_EOL;
var_dump(str_ends_with($js, '})();'));

$cssPackage = (new Package())
    ->addAsset(Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css'));

try
{
    (new Builder())->addModule(new Module('demo.style', $cssPackage))->stringify();
}
catch (InvalidOperationException $e)
{
    echo $e->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
;(function () {
;(function () {
console.log('demo');
bool(true)
Resource of type `css` not allowed without core extension.
```

## Смотрите также

- [Builder::build](build.md)
- [Builder::addExtension](add-extension.md)
- [Builder::getDefaultSiteUri](get-default-site-uri.md)
