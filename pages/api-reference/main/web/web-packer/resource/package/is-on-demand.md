---
title: Проверить режим загрузки по адресу Package::isOnDemand
description: Метод Package::isOnDemand возвращает true, если в пакете включен режим загрузки ресурсов по адресу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Package::isOnDemand` проверяет, включен ли в пакете режим загрузки ресурсов по адресу.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public function isOnDemand()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `true` | Режим включен методом [onDemand](on-demand.md) |
| `false` | Режим не включали |

## Особенности

Метод только читает флаг. После вызова [onDemand](on-demand.md) он всегда возвращает `true`: выключить режим у класса нечем.

## Примеры

**Пример.** Код выводит значение флага до и после включения режима:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = new Package();

var_export($package->isOnDemand());
echo PHP_EOL;

$package->onDemand();

var_export($package->isOnDemand());
```

Код выведет:

```text
false
true
```

## Смотрите также

- [Package::onDemand](on-demand.md)
- [Package::toArray](to-array.md)
