---
title: Получить параметр загрузки Uploader::getParam
description: Метод Uploader::getParam возвращает параметр, с которым создан приемник файлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Uploader::getParam` возвращает параметр, с которым создан приемник.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public function getParam($key)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Ключ из раздела [Параметры загрузки](construct.md#settings) |

## Возвращаемое значение

Метод возвращает значение параметра. Тип зависит от ключа.

## Особенности

- Ключи `copies` и `storage` есть всегда. Если другой ключ не передали в конструктор, метод вернет `null`, а PHP сообщит об обращении к несуществующему ключу массива.
- Ключ `events` метод не возвращает, даже если его передали в конструктор.

## Примеры

**Пример.** Код читает разрешенный тип файлов:

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uploader = new Uploader([
    'controlId' => 'documentScan',
    'allowUpload' => 'I',
]);

echo $uploader->getParam('allowUpload');
```

Код выведет `I`.

## Смотрите также

- [Uploader::__construct](construct.md)
