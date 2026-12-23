---
title: Создать поле для цепочки вызовов FileInput::createInstance
description: Статический метод FileInput::createInstance создает поле выбора файлов и возвращает объект, поэтому show можно вызвать в той же цепочке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `FileInput::createInstance` создает поле так же, как [конструктор](construct.md), и возвращает объект. Метод [show](show.md) можно вызвать в той же цепочке.

Сигнатура метода в классе `Bitrix\Main\UI\FileInput`:

```php
public static function createInstance($params = array(), $hashIsID = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params | `array` | Настройки поля из раздела [Настройки поля](construct.md#settings). По умолчанию — пустой массив |
| hashIsID | `bool` | Не влияет на результат. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает объект `FileInput`.

## Примеры

**Пример.** Код выводит поле, которое принимает одно изображение:

```php
<?php
use Bitrix\Main\UI\FileInput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo FileInput::createInstance([
    'name' => 'DOCUMENT_PREVIEW',
    'id' => 'document_preview',
    'upload' => true,
    'allowUpload' => FileInput::UPLOAD_IMAGES,
    'maxCount' => 1,
])->show();
```

Код выведет HTML-разметку поля.

## Смотрите также

- [FileInput::__construct](construct.md)
- [FileInput::show](show.md)
- [Поле выбора файлов FileInput](../../../../ui/file-input.md)
