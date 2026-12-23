---
title: Получить MIME-типы исходных файлов Transformation::getInputContentTypes
description: Метод Transformation::getInputContentTypes возвращает MIME-типы файлов, которые нужно преобразовать для просмотрщика ui.viewer.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Transformation::getInputContentTypes` возвращает список MIME-типов исходных файлов. По этому списку ядро выбирает правило преобразования. Наследник переопределяет метод.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Transformation\Transformation`:

```php
public static function getInputContentTypes()
```

## Возвращаемое значение

Метод возвращает массив строк, например `['application/msword']`. В базовом классе метод возвращает пустой массив. Если не переопределить метод, ядро не выбирает правило.

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\Transformation\TransformerManager` вызывает метод у каждого правила по очереди, пока не найдет подходящее. Сначала он проверяет готовые классы `Document` и `Video`, затем классы из обработчиков события.

## Особенности

- Ядро строго сравнивает MIME-тип файла со строками списка. При сохранении файла ядро приводит тип к нижнему регистру и убирает параметры, поэтому пишите `text/plain`, а не `text/plain; charset=utf-8`.
- Для некоторых расширений метод [MimeType::getByFilename](../../../../web/mime-type/get-by-filename.md) возвращает тип с заглавными буквами, например `application/vnd.ms-word.document.macroEnabled.12` для `docm`. Для таких форматов укажите в списке оба варианта — тип из `getByFilename` и тот же тип в нижнем регистре. Иначе ядро не найдет правило при поиске по расширению.
- Если MIME-тип файла не подошел ни одному правилу, ядро определяет тип по расширению имени методом `MimeType::getByFilename` и повторяет поиск.
- Не добавляйте в список `application/octet-stream`. Метод `MimeType::getByFilename` возвращает этот тип для всех неизвестных расширений, поэтому ядро отправит на преобразование и файлы других форматов.
- Просмотрщик преобразует не каждый файл, тип которого есть в списке. Например, в списке класса `Document` есть тип `text/plain`, но отрисовщик `Code` открывает текст без преобразования.

## Примеры

**Пример.** Код проверяет, какие типы преобразует класс `Document`:

```php
<?php
use Bitrix\Main\UI\Viewer\Transformation\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$types = Document::getInputContentTypes();

foreach (['application/msword', 'application/zip'] as $type)
{
    echo $type . ' — ' . (in_array($type, $types, true) ? 'да' : 'нет') . "\n";
}
```

Код выведет:

```text
application/msword — да
application/zip — нет
```

## Смотрите также

- [Transformation::getOutputContentType](get-output-content-type.md)
- [Как подключить правило](index.md#register)
