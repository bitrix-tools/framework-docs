---
title: Получить пакет ресурсов Module::getPackage
description: Метод Module::getPackage возвращает пакет ресурсов модуля или null, если пакет не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Module::getPackage` возвращает пакет ресурсов модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Module`:

```php
public function getPackage()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `Bitrix\Main\Web\WebPacker\Resource\Package` | Пакет задали в конструкторе или методом [setPackage](set-package.md) |
| `null` | Пакет не задавали |

## Особенности

Метод отдает сам объект пакета, а не копию: ресурсы, добавленные в пакет после вызова, видны модулю.

## Примеры

**Пример.** Код выводит значение пакета до его задания, затем число ресурсов после:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$module = new Module('demo.module');
var_export($module->getPackage());
echo PHP_EOL;

$module->setPackage(
    (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"))
);

echo count($module->getPackage()->getAssets()) . PHP_EOL;
```

Код выведет:

```text
NULL
1
```

## Смотрите также

- [Module::setPackage](set-package.md)
