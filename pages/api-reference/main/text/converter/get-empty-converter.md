---
title: Получить объект без преобразования Converter::getEmptyConverter
description: Статический метод Converter::getEmptyConverter возвращает объект EmptyConverter, методы которого возвращают значение без изменений. Объект один на запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Converter::getEmptyConverter` возвращает объект `Bitrix\Main\Text\EmptyConverter`. Методы `encode` и `decode` этого объекта возвращают значение без изменений. Объект передают в методы, которые принимают объект `Converter`, когда значения кодировать не требуется.

Сигнатура метода в классе `Bitrix\Main\Text\Converter`:

```php
public static function getEmptyConverter()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Text\EmptyConverter`.

## Особенности

Метод создает объект при первом вызове. Следующие вызовы возвращают тот же объект.

## Примеры

**Пример.** Код выбирает объект по месту вывода. Для HTML код экранирует значения, для выгрузки в JSON оставляет без изменений:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$forHtml = false;

$converter = $forHtml
    ? Converter::getHtmlConverter()
    : Converter::getEmptyConverter();

echo $converter->encode('<b>кг</b>');
```

Код выведет `<b>кг</b>` без изменений.

## Смотрите также

- [Converter::getHtmlConverter](get-html-converter.md)
- [Converter::getXmlConverter](get-xml-converter.md)
