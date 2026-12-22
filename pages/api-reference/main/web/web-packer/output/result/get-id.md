---
title: Получить ID файла сборки Result::getId
description: Метод Result::getId возвращает идентификатор файла, в который сохранена сборка пакета, или null, если файл не сохранялся.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getId` возвращает ID файла сборки — идентификатор записи в таблице `b_file`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\Result`:

```php
public function getId()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `int` | Сборка сохранила файл: вывод [Output\File](../file/index.md) у [FileController](../../file-controller/index.md) |
| `null` | Сборку сделали с выводом по умолчанию `Output\Base` или файл не сохранился |

## Особенности

- Значение хранится в том виде, в каком его записал [setId](set-id.md), без приведения типа.
- Метод не читает файл и не проверяет, что запись с таким ID есть в `b_file`.

## Примеры

**Пример.** Код выводит ID у собранного пакета и у нового объекта:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\Result;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$result = (new Builder())
    ->addModule(new Module('demo.module', $package))
    ->build();

var_dump($result->getId());
var_dump((new Result())->getId());
```

Код выведет:

```text
NULL
NULL
```

## Смотрите также

- [Result::setId](set-id.md)
- [Result::getContent](get-content.md)
