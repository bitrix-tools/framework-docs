---
title: Задать минификацию Builder::useMinification
description: Метод Builder::useMinification сохраняет признак минификации, но на сборку пакета этот признак не влияет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::useMinification` сохраняет в сборщике признак минификации.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function useMinification($use)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| use\* | `bool` | Признак минификации |

## Возвращаемое значение

Текущий объект `Builder` — для цепочки вызовов.

## Особенности

- Признак только записывается в свойство сборщика: в коде модуля `main` его никто не читает, на собранный пакет он не влияет.
- Прочитать признак нечем: геттера у класса нет.
- Значение не приводится к `bool`: метод записывает параметр как есть.
- Минимизацию ресурсов делает `Asset::getContent`: если рядом с файлом есть версия `.min`, читается она. Об этом — на странице [Asset::getContent](../resource/asset/get-content.md).

## Примеры

**Пример.** Код собирает один и тот же пакет с признаком и без него и сравнивает результаты:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$plain = (new Builder())->addModule(new Module('demo.module', $package))->stringify();
$minified = (new Builder())
    ->addModule(new Module('demo.module', $package))
    ->useMinification(true)
    ->stringify();

var_dump($plain === $minified);
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Builder::stringify](stringify.md)
- [Asset::getContent](../resource/asset/get-content.md)
