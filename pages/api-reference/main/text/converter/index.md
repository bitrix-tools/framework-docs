---
title: Converter — кодирование значений для HTML и XML
description: Абстрактный класс Bitrix\Main\Text\Converter задает методы encode и decode для кодирования значений и возвращает готовые объекты для HTML, XML и вывода без изменений.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Text`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Converter` описывает объект, который кодирует значение перед выводом и декодирует его обратно. Код передает объект класса в методы, которые не знают заранее, куда пойдут данные. Например, метод [Result::fetch](../../db/result/fetch.md) кодирует объектом `Converter` каждое значение строки выборки.

Класс абстрактный. Статические методы класса возвращают готовые объекты. Для HTML — [getHtmlConverter](get-html-converter.md), для XML — [getXmlConverter](get-xml-converter.md), для вывода без изменений — [getEmptyConverter](get-empty-converter.md). Каждый метод создает объект при первом вызове, следующие вызовы возвращают тот же объект.

Чтобы экранировать одну строку для HTML, вызовите метод [HtmlFilter::encode](../html-filter/encode.md) напрямую.

## Константы

Константы задают тип текста для параметра `textType` методов [encode](encode.md) и [decode](decode.md).

| Константа | Значение | Описание |
| --- | --- | --- |
| `TEXT` | `'text'` | Обычный текст, который нужно кодировать для HTML |
| `HTML` | `'html'` | Готовый HTML. Объект `HtmlConverter` значение такого типа не кодирует |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getHtmlConverter](get-html-converter.md) | Возвращает объект `HtmlConverter` для вывода в HTML | |
| [getXmlConverter](get-xml-converter.md) | Возвращает объект `XmlConverter` для вывода в XML | |
| [getEmptyConverter](get-empty-converter.md) | Возвращает объект `EmptyConverter`, который не меняет значения | |
| [initTextType](init-text-type.md) | Приводит тип текста к одной из констант `TEXT` или `HTML` | |
| [encode](encode.md) | Кодирует значение. Абстрактный метод | |
| [decode](decode.md) | Декодирует значение. Абстрактный метод | |

## Реализации

| Класс | Что делает |
| --- | --- |
| [HtmlConverter](../html-converter/index.md) | Экранирует специальные символы HTML. Значение типа `html` возвращает без изменений |
| `Bitrix\Main\Text\XmlConverter` | Экранирует специальные символы HTML для вывода в XML. Тип текста не учитывает |
| `Bitrix\Main\Text\EmptyConverter` | Возвращает значение без изменений |

Свой класс наследует `Converter` и реализует методы [encode](encode.md) и [decode](decode.md).

## Смотрите также

- [HtmlConverter](../html-converter/index.md)
- [HtmlFilter](../html-filter/index.md)
- [Result::fetch](../../db/result/fetch.md)
