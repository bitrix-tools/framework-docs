---
title: Проверить ядро загрузчика Builder::hasCoreExtension
description: Метод Builder::hasCoreExtension сообщает, добавлено ли в сборку расширение ui.webpacker, без которого пакет не принимает стили, верстку и языковые фразы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::hasCoreExtension` проверяет, добавлено ли в сборку расширение `ui.webpacker` — ядро загрузчика `webPacker`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function hasCoreExtension()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `true` | Расширение `ui.webpacker` добавили методом [addExtension](add-extension.md) — само или как зависимость |
| `false` | Расширение не добавляли |

## Особенности

- Метод смотрит только список расширений. Модуль с именем `ui.webpacker`, добавленный через [addModule](add-module.md), значения не меняет.
- От результата зависит сборка: без ядра пакет со стилями, версткой или языковыми фразами бросает `\Bitrix\Main\InvalidOperationException`. Подробнее — на страницах [build](build.md) и [stringify](stringify.md).
- С ядром сборка добавляет в начало кода строку `var webPacker = {"address": …}` и создает модуль в JS вызовом `new webPacker.module(…)`.
- Метод вызывается из сборки: `Converter::stringify` спрашивает его перед разбором ресурсов.

## Примеры

**Пример.** Код проверяет признак у нового сборщика, после добавления расширения и после добавления одноименного модуля:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Builder())->hasCoreExtension());
var_dump((new Builder())->addExtension('ui.webpacker', false)->hasCoreExtension());
var_dump((new Builder())->addModule(new Module('ui.webpacker'))->hasCoreExtension());
```

Код выведет:

```text
bool(false)
bool(true)
bool(false)
```

## Смотрите также

- [Builder::addExtension](add-extension.md)
- [Builder::stringify](stringify.md)
