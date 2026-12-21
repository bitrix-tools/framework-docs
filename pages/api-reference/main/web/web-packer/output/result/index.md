---
title: Result — результат сборки WebPacker
description: Класс Bitrix\Main\Web\WebPacker\Output\Result хранит ID файла и содержимое собранного пакета и наследует Bitrix\Main\Result.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker\Output`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Result` возвращает сборка пакета: метод `Builder::build` отдает объект `Result` с содержимым или с ID файла. Читают его после [build](../../builder/build.md), чтобы получить собранный JS или идентификатор файла для загрузчика.

Наследник `\Bitrix\Main\Result`, поэтому успех и ошибки сборки проверяют методами `isSuccess` и `getErrors`.

Что заполнено в объекте, зависит от вывода сборки. Вывод по умолчанию `Output\Base` заполняет только содержимое. Вывод `Output\File` у [FileController](../../file-controller/index.md) дополнительно сохраняет файл и записывает его ID.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает ID файла сборки | |
| [setId](set-id.md) | Задает ID файла сборки | |
| [getContent](get-content.md) | Возвращает содержимое сборки | |
| [setContent](set-content.md) | Задает содержимое сборки | |

## Унаследованные методы {#inherited-methods}

Методы базового класса `\Bitrix\Main\Result` — `isSuccess`, `getErrors`, `getErrorMessages`, `addError` и другие — работают так же, как в родителе. Их описание — на странице [Result](../../../../result/index.md).

## Примеры

**Пример.** Код собирает пакет модуля `demo.module` с выводом по умолчанию и выводит ID, признак успеха и наличие кода модуля в содержимом:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$result = (new Builder())
    ->addModule(new Module('demo.module', $package))
    ->build();

var_dump($result->getId());
var_dump($result->isSuccess());
var_dump(str_contains($result->getContent(), "console.log('demo');"));
```

Код выведет:

```text
NULL
bool(true)
bool(true)
```

ID файла пустой, потому что вывод по умолчанию файл не сохраняет.

## Смотрите также

- [Builder — сборка JS-пакета WebPacker](../../builder/index.md)
- [FileController — сборка пакета в файл](../../file-controller/index.md)
