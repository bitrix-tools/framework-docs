---
title: Получить MIME-тип результата Transformation::getOutputContentType
description: Метод Transformation::getOutputContentType возвращает MIME-тип преобразованного файла, по которому ядро выбирает тип просмотрщика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Transformation::getOutputContentType` возвращает MIME-тип, который получит файл после преобразования. Метод абстрактный — наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Transformation\Transformation`:

```php
abstract public function getOutputContentType()
```

## Возвращаемое значение

Метод возвращает MIME-тип строкой.

| Класс | Результат |
| --- | --- |
| `Document` | `application/pdf` |
| `Video` | `video/mp4` |

## Когда ядро вызывает метод {#calls}

Класс [ItemAttributes](../../item-attributes/index.md) вызывает метод, если установлен модуль `transformer`, а ни один отрисовщик не открывает исходный файл. По MIME-типу результата класс находит отрисовщик и записывает код его типа в атрибут `data-viewer-type`. Поэтому документ DOCX получает тип `document` еще до преобразования.

## Особенности

- Тип должен соответствовать расширению из метода [getOutputExtension](get-output-extension.md). При сохранении копии ядро не вызывает `getOutputContentType`, а определяет MIME-тип по расширению. Если значения расходятся, просмотрщик ожидает один формат, а получает другой. Чтобы значения совпадали, получайте тип методом [MimeType::getByFileExtension](../../../../web/mime-type/get-by-file-extension.md).
- Для MIME-типа результата нужен отрисовщик. Если отрисовщика нет, файл получит тип `unknown`, и просмотрщик покажет заглушку.

## Примеры

**Пример.** Правило `DemoNoteTransformation` определяет MIME-тип по расширению результата:

```php
<?php
use Bitrix\Main\UI\Viewer\Transformation\Transformation;
use Bitrix\Main\Web\MimeType;
use Bitrix\Transformer\DocumentTransformer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoNoteTransformation extends Transformation
{
    public function getOutputContentType()
    {
        return MimeType::getByFileExtension($this->getOutputExtension());
    }

    public function getOutputExtension()
    {
        return 'pdf';
    }

    public function buildTransformer()
    {
        return new DocumentTransformer();
    }
}

echo (new DemoNoteTransformation())->getOutputContentType();
```

Код выведет `application/pdf`.

## Смотрите также

- [Transformation::getOutputExtension](get-output-extension.md)
- [Как ядро выбирает отрисовщик](../../renderer/renderer/index.md#selection)
