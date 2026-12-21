---
title: Включить загрузку по адресу Package::onDemand
description: Метод Package::onDemand переводит пакет в режим, когда в сборку попадают ресурсы с адресом, а содержимое браузер загружает отдельно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Package::onDemand` включает в пакете режим загрузки ресурсов по адресу. В этом режиме в сборку попадают ресурсы с адресом, а их содержимое браузер загружает отдельно.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public function onDemand()
```

## Возвращаемое значение

Текущий пакет. Это позволяет включить режим цепочкой вызовов.

## Особенности

- Метод только включает режим. Выключить его нельзя: обратного метода у класса нет, флаг меняется только здесь.
- Режим учитывает [toArray](to-array.md): по умолчанию метод пропускает ресурсы без содержимого, после `onDemand` — без адреса. Что именно попадет в записи, видно в примере на странице [toArray](to-array.md).
- На список [getAssets](get-assets.md) режим не влияет: метод отдает все ресурсы пакета.
- Состояние режима возвращает [isOnDemand](is-on-demand.md).

## Примеры

**Пример.** Код выводит состояние режима до и после вызова `onDemand`:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = new Package();
echo $package->isOnDemand() ? 'включен' : 'выключен';

$package
    ->onDemand()
    ->addAsset((new JsAsset())->setContent("console.log('demo');"));

echo PHP_EOL;
echo $package->isOnDemand() ? 'включен' : 'выключен';
```

Код выведет:

```text
выключен
включен
```

## Смотрите также

- [Package::isOnDemand](is-on-demand.md)
- [Package::toArray](to-array.md)
