---
title: Получить расширение результата Transformation::getOutputExtension
description: Метод Transformation::getOutputExtension возвращает расширение файла, в который модуль transformer преобразует исходный файл.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Transformation::getOutputExtension` возвращает расширение преобразованного файла. Метод абстрактный — наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Transformation\Transformation`:

```php
abstract public function getOutputExtension()
```

## Возвращаемое значение

Метод возвращает расширение в виде строки без точки.

| Класс | Результат |
| --- | --- |
| `Document` | `pdf` |
| `Video` | `mp4` |

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\Transformation\TransformerManager` вызывает метод, когда отправляет файл на преобразование. Класс передает расширение модулю `transformer` как нужный формат.

## Особенности

- Не возвращайте `jpg`. Ядро сохраняет файл JPG как картинку-превью, а не как копию для просмотра. Просмотрщик не найдет копию и покажет ошибку, а при следующем открытии снова отправит файл на преобразование.
- Сервер преобразования должен поддерживать формат результата. Для копии документа используйте `pdf`, для копии видео — `mp4`.

## Примеры

**Пример.** Код выводит расширение результата для двух готовых классов:

```php
<?php
use Bitrix\Main\UI\Viewer\Transformation\Document;
use Bitrix\Main\UI\Viewer\Transformation\Video;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new Document())->getOutputExtension() . "\n";
echo (new Video())->getOutputExtension() . "\n";
```

Код выведет:

```text
pdf
mp4
```

## Смотрите также

- [Transformation::getOutputContentType](get-output-content-type.md)
- [FilePreviewTable](../../file-preview-table/index.md)
