---
title: Декодировать значение Converter::decode
description: Абстрактный метод Converter::decode возвращает исходный текст из закодированного значения. HtmlConverter и XmlConverter заменяют HTML-сущности символами, EmptyConverter возвращает значение без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Абстрактный метод `Converter::decode` возвращает исходный текст из значения, которое закодировал метод [encode](encode.md). Как именно, задает класс-наследник.

Сигнатура метода в классе `Bitrix\Main\Text\Converter`:

```php
abstract public function decode($text, $textType = "");
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string`, `null`, `object` | Задает значение для декодирования |
| textType | `string` | Задает тип текста — константу `Converter::TEXT` или `Converter::HTML`. По умолчанию — `""`, такое значение метод [initTextType](init-text-type.md) приводит к `text` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Результат зависит от класса объекта.

| Класс | Результат |
| --- | --- |
| [HtmlConverter](../html-converter/index.md) | Строка, в которой метод заменил HTML-сущности символами функцией `htmlspecialchars_decode`. Значение типа `html` метод возвращает без изменений. Для `null` возвращает пустую строку. Объект возвращает без изменений |
| `XmlConverter` | Строка, в которой метод заменил HTML-сущности символами функцией `htmlspecialchars_decode`. Тип текста не учитывает. Для `null` возвращает пустую строку, в PHP 8.1 и новее с предупреждением `Deprecated`. Объект возвращает без изменений |
| `EmptyConverter` | Значение без изменений |

В PHP 8.1 и новее функция `htmlspecialchars_decode` заменяет сущности специальных символов `&amp;`, `&lt;`, `&gt;`, `&quot;` и `&#039;`. Другие сущности, например `&nbsp;`, остаются без изменений. Метод декодирует строку один раз, поэтому `&amp;amp;` станет `&amp;`, а не `&`.

## Примеры

**Пример.** Код заменяет HTML-сущности в тексте символами:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = Converter::getHtmlConverter();

echo $converter->decode('Акт &lt;черновик&gt; &amp; &quot;копия&quot;');
```

Код выведет `Акт <черновик> & "копия"`.

## Смотрите также

- [Converter::encode](encode.md)
- [Converter::initTextType](init-text-type.md)
