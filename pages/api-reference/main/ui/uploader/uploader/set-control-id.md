---
title: Задать идентификатор поля загрузки Uploader::setControlId
description: Метод Uploader::setControlId меняет идентификатор поля загрузки после создания приемника.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Uploader::setControlId` меняет идентификатор поля загрузки после создания приемника.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public function setControlId($controlId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controlId\* | `string` | Идентификатор поля загрузки |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Временное хранилище файлов класс выбирает в конструкторе, и метод его не меняет. Если идентификатор известен заранее, передайте его в параметре `controlId` [конструктора](construct.md).
- Метод не меняет параметр `controlId`, который возвращает [getParam](get-param.md). Текущее значение хранит свойство `$controlId`.

## Примеры

**Пример.** Код меняет идентификатор поля и читает его из свойства объекта:

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uploader = new Uploader(['controlId' => 'documentScan']);
$uploader->setControlId('documentPreview');

echo $uploader->controlId;
```

Код выведет `documentPreview`.

## Смотрите также

- [Uploader::__construct](construct.md)
- [Uploader::checkPost](check-post.md)
