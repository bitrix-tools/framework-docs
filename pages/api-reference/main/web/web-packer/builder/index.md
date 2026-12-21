---
title: Builder — сборка JS-пакета WebPacker
description: Класс Bitrix\Main\Web\WebPacker\Builder собирает модули с ресурсами в одну строку JS и отдает результат через выбранный вывод.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Builder` собирает ресурсы модулей в одну строку JS. Модуль — объект [Module](../module/index.md) с пакетом ресурсов [Package](../resource/package/index.md): скриптами, стилями, версткой и языковыми фразами.

Модули добавляют методом [addModule](add-module.md), готовые расширения — методом [addExtension](add-extension.md): сборка сама превращает их в модули. Строку пакета отдает [stringify](stringify.md), результат сборки — [build](build.md).

Класс наследует [FileController](../file-controller/index.md): он собирает пакет в файл и выдает загрузчик для страницы.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [build](build.md) | Собирает пакет и отдает результат через вывод | |
| [setOutput](set-output.md) | Задает вывод сборки | |
| [getOutput](get-output.md) | Возвращает вывод сборки | |
| [addModule](add-module.md) | Добавляет модуль в сборку | |
| [addExtension](add-extension.md) | Добавляет расширение и его зависимости | |
| [hasCoreExtension](has-core-extension.md) | Проверяет, добавлено ли расширение `ui.webpacker` | |
| [useMinification](use-minification.md) | Задает признак минификации | |
| [getModules](get-modules.md) | Возвращает модули сборки | |
| [getModule](get-module.md) | Возвращает модуль по имени | |
| [stringify](stringify.md) | Возвращает содержимое пакета строкой | |
| [getDefaultSiteUri](get-default-site-uri.md) | Возвращает адрес сайта для адресов файлов | |

## Примеры

**Пример.** Код собирает пакет модуля `demo.module` и выводит начало собранного кода и имя модуля в сборке:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$builder = (new Builder())->addModule(new Module('demo.module', $package));

$lines = explode("\n", $builder->stringify());
echo $lines[0] . PHP_EOL;
echo $lines[2] . PHP_EOL;

var_dump($builder->getModule('demo.module')->getName());
```

Код выведет:

```text
;(function () {
console.log('demo');
string(11) "demo.module"
```

Собранный код длиннее выведенных строк: каждое замыкание обернуто в свое, поэтому строки между обертками пропущены.

## Смотрите также

- [Module — модуль JS-пакета WebPacker](../module/index.md)
- [Package — набор ресурсов модуля](../resource/package/index.md)
- [FileController — сборка пакета в файл](../file-controller/index.md)
- [Result — результат сборки WebPacker](../output/result/index.md)
