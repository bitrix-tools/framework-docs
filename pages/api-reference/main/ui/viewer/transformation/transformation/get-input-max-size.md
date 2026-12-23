---
title: Получить предельный размер исходного файла Transformation::getInputMaxSize
description: Метод Transformation::getInputMaxSize возвращает в байтах предельный размер файла, который ядро отправляет на преобразование.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Transformation::getInputMaxSize` возвращает предельный размер исходного файла. Ядро не отправляет на преобразование файл, размер которого больше предельного. Переопределите метод, чтобы ограничить нагрузку на сервер преобразования.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Transformation\Transformation`:

```php
public function getInputMaxSize()
```

## Возвращаемое значение

Метод возвращает размер в байтах. Значение `0` отключает проверку. В базовом классе метод возвращает `0`.

Готовые классы читают размер в мегабайтах из параметров модуля `main` и переводят его в байты.

| Класс | Параметр | Значение по умолчанию |
| --- | --- | --- |
| `Document` | `max_size_for_document_transformation` | `10`. Если установлен модуль `bitrix24` — `40` |
| `Video` | `max_size_for_video_transformation` | `300` |
| `Video` на платном тарифе облачного Битрикс24 | `max_size_for_video_transformation_paid` | `3072` |

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\Transformation\TransformerManager` вызывает метод перед отправкой файла. Если размер больше предельного, метод `TransformerManager::transform` возвращает ошибку `Too big file for transformation`. Файл, размер которого равен предельному, проходит проверку.

## Особенности

- Модуль `transformer` проверяет размер еще раз по своим ограничениям. `DocumentTransformer` не принимает файлы больше 100 Мб, `VideoTransformer` — больше 3 Гб. Поэтому значение `0` не снимает ограничение полностью.
- Класс [ItemAttributes](../../item-attributes/index.md) не проверяет этот размер. Документ, размер которого больше предельного, получает тип `document`, а просмотрщик показывает ошибку, когда пользователь открывает файл. Чтобы не предлагать просмотр таких файлов, проверьте размер в своем коде.

## Примеры

**Пример.** Функция `demoCanTransform` проверяет, примет ли ядро файл на преобразование. Код вызывает ее для документа размером один байт и для архива. Код не отправляет файлы на преобразование:

```php
<?php
use Bitrix\Main\UI\Viewer\Transformation\TransformerManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function demoCanTransform(array $file): bool
{
    $transformation = (new TransformerManager())->buildTransformationByFile($file);
    if (!$transformation)
    {
        return false;
    }

    $maxSize = $transformation->getInputMaxSize();

    return $maxSize <= 0 || $file['FILE_SIZE'] <= $maxSize;
}

// На сайте возьмите данные файла методом CFile::GetFileArray
var_dump(demoCanTransform([
    'CONTENT_TYPE' => 'application/msword',
    'ORIGINAL_NAME' => 'units.doc',
    'FILE_SIZE' => 1,
]));

var_dump(demoCanTransform([
    'CONTENT_TYPE' => 'application/zip',
    'ORIGINAL_NAME' => 'units.zip',
    'FILE_SIZE' => 1,
]));
```

Код выведет:

```text
bool(true)
bool(false)
```

Второй вызов вернул `false`, потому что ядро не нашло правило для архива.

## Смотрите также

- [Renderer::getSizeRestriction](../../renderer/renderer/get-size-restriction.md)
- [Как ядро преобразует файл](index.md#process)
