---
title: Добавить модуль в сборку Builder::addModule
description: Метод Builder::addModule добавляет модуль JS-пакета в сборку и возвращает текущий сборщик.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::addModule` добавляет в сборку готовый [Module](../module/index.md) — с пакетом ресурсов и профилем.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function addModule(Module $module)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| module\* | `Bitrix\Main\Web\WebPacker\Module` | Модуль с именем, пакетом ресурсов и профилем |

## Возвращаемое значение

Текущий объект `Builder` — для цепочки вызовов.

## Особенности

- Метод только записывает модуль в список: ресурсы читаются при сборке, а не при добавлении.
- Имена модулей не проверяются на повторы. Два модуля с одним именем попадут в пакет оба, а [getModule](get-module.md) вернет первый.
- В списке сборки модули идут в порядке добавления.

## Примеры

**Пример.** Код добавляет два модуля и выводит их имена в порядке добавления:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = (new Builder())
    ->addModule(new Module('demo.first'))
    ->addModule(new Module('demo.second'));

foreach ($builder->getModules() as $module)
{
    echo $module->getName() . PHP_EOL;
}

var_dump($builder->addModule(new Module('demo.third')) === $builder);
```

Код выведет:

```text
demo.first
demo.second
bool(true)
```

## Смотрите также

- [Module — модуль JS-пакета WebPacker](../module/index.md)
- [Builder::getModules](get-modules.md)
- [Builder::addExtension](add-extension.md)
