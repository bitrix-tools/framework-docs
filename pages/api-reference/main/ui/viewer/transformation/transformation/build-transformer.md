---
title: Создать объект для отправки файла на преобразование Transformation::buildTransformer
description: Метод Transformation::buildTransformer создает объект модуля transformer, который отправляет файл на преобразование.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно. Для работы метода нужен модуль `transformer`

{% endnote %}

Метод `Transformation::buildTransformer` создает объект, который отправит файл на преобразование. Метод абстрактный — наследник обязан его реализовать. Сам метод не отправляет файл.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Transformation\Transformation`:

```php
abstract public function buildTransformer()
```

## Возвращаемое значение

Метод возвращает объект класса, который наследует `Bitrix\Transformer\FileTransformer`.

| Класс | Результат |
| --- | --- |
| `Document` | Объект `Bitrix\Transformer\DocumentTransformer` |
| `Video` | Объект `Bitrix\Transformer\VideoTransformer` |

В своем правиле создайте один из этих объектов. Для форматов, которые открывает офисный пакет, подходит `DocumentTransformer`, для видео — `VideoTransformer`.

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\Transformation\TransformerManager` вызывает метод после того, как нашел правило и проверил размер файла. Затем класс вызывает метод `transform` полученного объекта.

Если `buildTransformer` вернул `null`, ядро не отправляет файл, а возвращает ошибку `Could not build transformer`. Возвращайте `null`, если преобразование отключено в настройках вашего модуля.

## Особенности

Перед вызовом метода ядро само подключает модуль `transformer`. Если вызываете метод в своем коде, подключите модуль методом [Loader::includeModule](../../../../loader/include-module.md). Без модуля PHP не найдет класс и остановит скрипт с ошибкой.

## Примеры

**Пример.** Код создает объект для преобразования документов. Объект не отправляет файлы, пока код не вызовет его метод `transform`:

```php
<?php
use Bitrix\Main\Loader;
use Bitrix\Main\UI\Viewer\Transformation\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

if (Loader::includeModule('transformer'))
{
    echo get_class((new Document())->buildTransformer());
}
else
{
    echo 'Модуль transformer не установлен';
}
```

Если модуль установлен, код выведет `Bitrix\Transformer\DocumentTransformer`.

## Смотрите также

- [Transformation::getOutputExtension](get-output-extension.md)
- [Как ядро преобразует файл](index.md#process)
