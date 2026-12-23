---
title: Получить предельный размер файла Renderer::getSizeRestriction
description: Метод Renderer::getSizeRestriction возвращает в байтах предельный размер файла, который отрисовщик открывает в просмотрщике.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getSizeRestriction` возвращает предельный размер файла. Файл, размер которого больше предельного, просмотрщик не открывает и показывает заглушку с кнопкой скачивания. Переопределите метод, если большие файлы могут перегрузить браузер.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Renderer\Renderer`:

```php
public static function getSizeRestriction()
```

## Возвращаемое значение

Метод возвращает размер в байтах или `null`, если ограничения нет. В базовом классе метод возвращает `null`.

Отрисовщики `Code` и `Markdown` возвращают `2097152` — 2 Мб. Остальные встроенные отрисовщики не ограничивают размер.

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\PreviewManager` вызывает метод, когда выбирает отрисовщик и знает размер файла. Если размер больше предельного, вместо найденного отрисовщика ядро берет `RestrictedBySize` с кодом типа `unknown`. Файл, размер которого равен предельному, проходит проверку.

Класс [ItemAttributes](../../item-attributes/index.md) берет размер из ключа `FILE_SIZE` в данных файла и передает его при выборе отрисовщика. Без этого ключа ядро не проверяет ограничение.

{% note warning "" %}

Ограничение действует, только когда ядро готовит атрибуты файла. Когда браузер запрашивает разметку и данные, ядро не проверяет размер. Если обработка большого файла в методе [render](render.md) или [getData](get-data.md) опасна для сервера, проверяйте размер внутри этих методов.

{% endnote %}

## Примеры

**Пример.** Код проверяет, какой отрисовщик ядро выберет для текстовых файлов. Размер первого файла равен предельному, размер второго больше на один байт. У третьего файла нет ключа `size`:

```php
<?php
use Bitrix\Main\UI\Viewer\PreviewManager;
use Bitrix\Main\UI\Viewer\Renderer\Code;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$limit = Code::getSizeRestriction();
$file = ['contentType' => 'text/plain', 'originalName' => 'units.txt'];

$previewManager = new PreviewManager();

echo $previewManager->getRenderClassByFile($file + ['size' => $limit]) . "\n";
echo $previewManager->getRenderClassByFile($file + ['size' => $limit + 1]) . "\n";
echo $previewManager->getRenderClassByFile($file) . "\n";
```

Код выведет:

```text
Bitrix\Main\UI\Viewer\Renderer\Code
Bitrix\Main\UI\Viewer\Renderer\RestrictedBySize
Bitrix\Main\UI\Viewer\Renderer\Code
```

## Смотрите также

- [Как ядро выбирает отрисовщик](index.md#selection)
- [Transformation::getInputMaxSize](../../transformation/transformation/get-input-max-size.md)
