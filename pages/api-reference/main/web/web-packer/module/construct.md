---
title: Создать модуль Module::__construct
description: Метод Module::__construct создает модуль JS-пакета с именем и, если передали, пакетом ресурсов и профилем сборки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Module::__construct` создает модуль JS-пакета. Имя модуля задают всегда, пакет ресурсов и профиль можно передать сразу или задать позже методами [setPackage](set-package.md) и [setProfile](set-profile.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Module`:

```php
public function __construct($name, ?Resource\Package $package = null, ?Resource\Profile $profile = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя модуля. По этому имени сборка находит модуль методом [Builder::getModule](../builder/get-module.md) |
| package | `Bitrix\Main\Web\WebPacker\Resource\Package`<br>`null` | Пакет ресурсов модуля. По умолчанию — `null` |
| profile | [Bitrix\Main\Web\WebPacker\Resource\Profile](../resource/profile/index.md)<br>`null` | Профиль сборки модуля. По умолчанию — `null` |

## Особенности

- Тип имени конструктор не проверяет: значение сохраняется как есть. Если передать не строку, ошибка проявится при сборке.
- Пакет и профиль конструктор сохраняет, только если они переданы. Иначе [getPackage](get-package.md) и [getProfile](get-profile.md) вернут `null`.

## Примеры

**Пример.** Код создает модуль с пакетом и модуль без пакета и выводит имя первого, число его ресурсов и значение пакета второго:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())
    ->addAsset((new JsAsset())->setContent("console.log('demo');"));

$module = new Module('demo.module', $package);

echo $module->getName() . PHP_EOL;
echo count($module->getPackage()->getAssets()) . PHP_EOL;

$empty = new Module('demo.empty');
var_export($empty->getPackage());
```

Код выведет:

```text
demo.module
1
NULL
```

## Смотрите также

- [Module::setPackage](set-package.md)
- [Package — набор ресурсов модуля](../resource/package/index.md)
