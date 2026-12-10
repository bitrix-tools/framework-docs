---
title: HtmlConverter — кодирование значений для HTML
description: Класс Bitrix\Main\Text\HtmlConverter экранирует специальные символы HTML в значениях и возвращает их обратно. Значение типа html класс не меняет.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Text`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `HtmlConverter` кодирует значения для вывода на страницу. Код передает объект класса в методы, которые принимают объект [Converter](../converter/index.md), например в [Result::fetch](../../db/result/fetch.md). Тогда метод экранирует каждое значение строки выборки.

Объект получите методом [Converter::getHtmlConverter](../converter/get-html-converter.md). Метод возвращает один и тот же объект на весь запрос.

От метода [HtmlFilter::encode](../html-filter/encode.md) класс отличается учетом типа текста. Значение типа `html` объект возвращает без изменений, потому что текст уже размечен.

## Наследование

Класс наследует абстрактный класс [Converter](../converter/index.md). Своих методов, которых нет у `Converter`, у класса нет.

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [encode](../converter/encode.md) | Экранирует символы `&`, `<`, `>` и `"` методом [HtmlFilter::encode](../html-filter/encode.md) с параметрами по умолчанию. Одинарную кавычку не меняет. Если `textType` после [initTextType](../converter/init-text-type.md) равен `html`, возвращает значение без изменений. Для `null` возвращает пустую строку, объект возвращает без изменений |
| [decode](../converter/decode.md) | Заменяет HTML-сущности символами функцией `htmlspecialchars_decode`. Если `textType` после [initTextType](../converter/init-text-type.md) равен `html`, возвращает значение без изменений. Для `null` возвращает пустую строку, объект возвращает без изменений |

### Унаследованные методы

Статические методы [getHtmlConverter](../converter/get-html-converter.md), [getXmlConverter](../converter/get-xml-converter.md), [getEmptyConverter](../converter/get-empty-converter.md), [initTextType](../converter/init-text-type.md) и константы `TEXT`, `HTML` работают как в классе `Converter`.

## Примеры

**Пример.** Код экранирует описание типа `text` и выводит без изменений описание типа `html`. Тип текста хранится в колонке `<имя>_TYPE`, как в строке выборки:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = Converter::getHtmlConverter();

$rows = [
    ['DESCRIPTION' => 'Размер < 10 см', 'DESCRIPTION_TYPE' => 'text'],
    ['DESCRIPTION' => '<p>Размер <b>10</b> см</p>', 'DESCRIPTION_TYPE' => 'html'],
];

foreach ($rows as $row)
{
    echo $converter->encode($row['DESCRIPTION'], $row['DESCRIPTION_TYPE']) . PHP_EOL;
}
```

Код выведет две строки:

```text
Размер &lt; 10 см
<p>Размер <b>10</b> см</p>
```

## Смотрите также

- [Converter](../converter/index.md)
- [HtmlFilter](../html-filter/index.md)
- [Result::fetch](../../db/result/fetch.md)
