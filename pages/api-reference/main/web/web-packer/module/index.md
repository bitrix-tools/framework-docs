---
title: Module — модуль JS-пакета WebPacker
description: Класс Bitrix\Main\Web\WebPacker\Module связывает имя модуля JS-пакета с набором ресурсов и профилем сборки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Module` описывает один модуль JS-пакета: имя, пакет ресурсов [Package](../resource/package/index.md) и профиль сборки [Resource\Profile](../resource/profile/index.md). Модули объединяет в один JS-файл [Builder](../builder/index.md) или [FileController](../file-controller/index.md), который наследует `Builder`.

Модуль добавляют в сборку методом [Builder::addModule](../builder/add-module.md) или `FileController::addModule`. Имя модуля — ключ, по которому [Builder::getModule](../builder/get-module.md) находит модуль в сборке. Расширения, добавленные методом [Builder::addExtension](../builder/add-extension.md), сборка тоже превращает в модули: [Builder::getModules](../builder/get-modules.md) возвращает и их.

Объект приводится к строке методом `__toString` — он возвращает имя модуля.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает модуль с именем, пакетом и профилем | |
| [getName](get-name.md) | Возвращает имя модуля | |
| [setPackage](set-package.md) | Задает пакет ресурсов | |
| [getPackage](get-package.md) | Возвращает пакет ресурсов | |
| [setProfile](set-profile.md) | Задает профиль сборки | |
| [getProfile](get-profile.md) | Возвращает профиль сборки | |

## Примеры

**Пример.** Код создает модуль и задает ему пакет цепочкой вызовов, затем выводит имя модуля и число ресурсов:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())
    ->addAsset((new JsAsset())->setContent("console.log('demo');"));

$module = (new Module('demo.module'))->setPackage($package);

echo $module->getName() . PHP_EOL;
echo count($module->getPackage()->getAssets()) . PHP_EOL;
```

Код выведет:

```text
demo.module
1
```

## Смотрите также

- [Package — набор ресурсов модуля](../resource/package/index.md)
- [FileController — сборка пакета в файл](../file-controller/index.md)
