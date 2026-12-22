---
title: Culture — региональные настройки
description: Класс Bitrix\Main\Context\Culture — объект региональных настроек ORM-класса CultureTable. Объект хранит форматы даты, времени и имени, первый день недели, кодировку и разделители чисел.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Context`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Culture` хранит региональные настройки — форматы даты, времени и имени, первый день недели, кодировку и разделители чисел. Объект региональных настроек текущего запроса возвращает метод [Context::getCulture](../get-culture.md). Классы [Date](../../type/date/index.md) и [DateTime](../../type/date-time/index.md) берут из этого объекта формат по умолчанию.

Класс — объект ORM-класса [Bitrix\Main\Localization\CultureTable](../../localization/culture-table/index.md). Объекты этого класса возвращают методы `fetchObject` и `fetchCollection` у результата `CultureTable::getList`. Значения полей объект отдает именованными методами ORM, например `getWeekStart` для поля `WEEK_START`. Как работают такие методы, описано в статье [Объекты ORM](../../../../orm/objects.md).

Управлять региональными настройками в административном разделе можно на странице *Настройки > Настройки продукта > Языковые параметры > Региональные настройки*. Подробнее — в статье [Локализация](../../../../advanced/localization.md).

**Пример.** Код получает региональные настройки текущего запроса и выводит формат даты и первый день недели:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$culture = Context::getCurrent()->getCulture();

if ($culture !== null)
{
    echo $culture->getDateFormat() . "\n";
    echo $culture->getWeekStart() . "\n";
}
```

Для русских региональных настроек код выведет:

```text
DD.MM.YYYY
1
```

## Методы класса {#methods}

Три метода класса возвращают поля форматов под короткими именами.

| Метод | Описание | С версии |
| --- | --- | --- |
| [getDateTimeFormat](get-date-time-format.md) | Возвращает формат даты и времени, значение поля `FORMAT_DATETIME` | |
| [getDateFormat](get-date-format.md) | Возвращает формат даты, значение поля `FORMAT_DATE` | |
| [getNameFormat](get-name-format.md) | Возвращает формат имени пользователя, значение поля `FORMAT_NAME` | |

## Поля региональных настроек {#fields}

Каждое поле объект отдает именованным методом ORM. Поля `FORMAT_DATE` и `FORMAT_DATETIME` хранят формат в нотации региональных настроек, например `DD.MM.YYYY`. Поля с суффиксом `_FORMAT` хранят маску функции PHP `date`, например `d.m.Y`. Значение по умолчанию в таблице — значение поля нового объекта из `CultureTable::createObject`.

| Поле | Метод чтения | Что хранит | По умолчанию |
| --- | --- | --- | --- |
| `ID` | `getId` | Идентификатор региональных настроек | |
| `CODE` | `getCode` | Код региональных настроек, например `ru` или `en` | |
| `NAME` | `getName` | Название региональных настроек | |
| `FORMAT_DATE` | `getFormatDate` | Формат даты в нотации региональных настроек | `MM/DD/YYYY` |
| `FORMAT_DATETIME` | `getFormatDatetime` | Формат даты и времени в нотации региональных настроек | `MM/DD/YYYY HH:MI:SS` |
| `FORMAT_NAME` | `getFormatName` | Формат имени пользователя с полями `#NAME#`, `#LAST_NAME#` и другими | `#NAME# #LAST_NAME#` |
| `WEEK_START` | `getWeekStart` | Первый день недели — `0` для воскресенья, `1` для понедельника | `0` |
| `CHARSET` | `getCharset` | Кодировка | `UTF-8` |
| `DIRECTION` | `getDirection` | Направление текста — `true` слева направо, `false` справа налево | `true` |
| `SHORT_DATE_FORMAT` | `getShortDateFormat` | Маска короткой даты | `n/j/Y` |
| `MEDIUM_DATE_FORMAT` | `getMediumDateFormat` | Маска средней даты | `M j, Y` |
| `LONG_DATE_FORMAT` | `getLongDateFormat` | Маска длинной даты | `F j, Y` |
| `FULL_DATE_FORMAT` | `getFullDateFormat` | Маска полной даты с днем недели | `l, F j, Y` |
| `DAY_MONTH_FORMAT` | `getDayMonthFormat` | Маска дня и месяца | `F j` |
| `DAY_SHORT_MONTH_FORMAT` | `getDayShortMonthFormat` | Маска дня и короткого названия месяца | `M j` |
| `DAY_OF_WEEK_MONTH_FORMAT` | `getDayOfWeekMonthFormat` | Маска дня недели, дня и месяца | `l, F j` |
| `SHORT_DAY_OF_WEEK_MONTH_FORMAT` | `getShortDayOfWeekMonthFormat` | Маска короткого дня недели, дня и месяца | `D, F j` |
| `SHORT_DAY_OF_WEEK_SHORT_MONTH_FORMAT` | `getShortDayOfWeekShortMonthFormat` | Маска короткого дня недели, дня и короткого названия месяца | `D, M j` |
| `SHORT_TIME_FORMAT` | `getShortTimeFormat` | Маска времени без секунд | `g:i a` |
| `LONG_TIME_FORMAT` | `getLongTimeFormat` | Маска времени с секундами | `g:i:s a` |
| `AM_VALUE` | `getAmValue` | Обозначение времени до полудня | `am` |
| `PM_VALUE` | `getPmValue` | Обозначение времени после полудня | `pm` |
| `NUMBER_THOUSANDS_SEPARATOR` | `getNumberThousandsSeparator` | Разделитель разрядов | `,` |
| `NUMBER_DECIMAL_SEPARATOR` | `getNumberDecimalSeparator` | Разделитель дробной части | `.` |
| `NUMBER_DECIMALS` | `getNumberDecimals` | Число знаков после запятой | `2` |

## Наследование {#inheritance}

Класс наследует объект ORM-класса `CultureTable`. Именованные и универсальные методы ORM-объекта, например `get`, `set` и `save`, описаны в статье [Объекты ORM](../../../../orm/objects.md).

## Смотрите также

- [Context::getCulture](../get-culture.md)
- [Context::setCulture](../set-culture.md)
- [Date::convertFormatToPhp](../../type/date/convert-format-to-php.md)
- [Локализация](../../../../advanced/localization.md)
