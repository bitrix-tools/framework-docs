---
title: Создать загрузчик Loader::__construct
description: Конструктор Loader принимает вывод сборки в файл и создает загрузчик, который выдает тег script и адрес этого файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает загрузчик для файла вывода: тег и адрес загрузчик берет у переданного [Output\File](../output/file/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function __construct(Output\File $file)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file\* | [Output\File](../output/file/index.md) | Вывод сборки, из которого загрузчик читает адрес файла |

## Возвращаемое значение

Объект `Loader`. Значения по умолчанию: период кеша 60 секунд, перенос скрипта разрешен, атрибутов тега нет.

## Особенности

- Конструктор не сохраняет файл и не проверяет, что он существует. Адрес читается при каждом вызове `getFileUrl` и `getStringJs`.
- Обычно загрузчик не создают напрямую, а берут у [FileController::getLoader](../file-controller/get-loader.md): контроллер уже настроил вывод на нужный файл.
- Вывод `Output\File` можно подготовить самому через [Output\File::setId](../output/file/set-id.md) и [Output\File::setName](../output/file/set-name.md).

## Примеры

**Пример.** Код создает загрузчик на пустом выводе и выводит класс объекта и адрес файла:

```php
<?php
use Bitrix\Main\Web\WebPacker\Loader;
use Bitrix\Main\Web\WebPacker\Output\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$loader = new Loader(new File());

echo get_class($loader), PHP_EOL;
var_dump($loader->getFileUrl());
```

Код выведет:

```text
Bitrix\Main\Web\WebPacker\Loader
string(0) ""
```

## Смотрите также

- [Loader — загрузчик собранного файла WebPacker](index.md)
- [Получить адрес файла Loader::getFileUrl](get-file-url.md)
- [FileController::getLoader](../file-controller/get-loader.md)
