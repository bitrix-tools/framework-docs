---
title: CultureTable — ORM-класс региональных настроек
description: Класс Bitrix\Main\Localization\CultureTable хранит через ORM региональные настройки — форматы даты, времени, имени и чисел, первый день недели, кодировку и направление текста.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Localization`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `CultureTable` — ORM-класс региональных настроек. Региональные настройки задают форматы даты, времени, имени пользователя и чисел, первый день недели, кодировку и направление текста. Языки и сайты ссылаются на региональные настройки полем `CULTURE_ID`.

Методы `getList`, `getById`, `getRow`, `query` и другие методы выборки [DataManager](../../orm/data/data-manager/index.md) читают региональные настройки. Метод `fetchObject` возвращает объект класса [Bitrix\Main\Context\Culture](../../context/culture/index.md), а `fetchCollection` — коллекцию таких объектов. Метод [Context::getCulture](../../context/get-culture.md) возвращает региональные настройки текущего запроса. Отдельный запрос к `CultureTable` для этого не нужен.

Региональные настройки редактируют в административном разделе на странице *Настройки > Настройки продукта > Языковые параметры > Региональные настройки*. Подробнее — в статье [Локализация](../../../../advanced/localization.md).

Класс переопределяет два метода записи:

- [update](update.md) после успешного изменения очищает кеш списка сайтов,
- [delete](delete.md) не удаляет региональные настройки, если на них ссылается язык или сайт.

Класс наследует метод `add` от `DataManager` без изменений.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [update](update.md) | Изменяет региональные настройки и очищает кеш списка сайтов | |
| [delete](delete.md) | Удаляет региональные настройки, если их не используют языки и сайты | |

## Константы {#constants}

Константы задают значения поля `DIRECTION`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `LEFT_TO_RIGHT` | `Y` | Текст идет слева направо |
| `RIGHT_TO_LEFT` | `N` | Текст идет справа налево |

## Поля {#fields}

Поля `FORMAT_DATE` и `FORMAT_DATETIME` хранят формат в нотации региональных настроек, например `DD.MM.YYYY`. Поля с суффиксом `_FORMAT` хранят маску функции PHP `date`, например `d.m.Y`.

| Поле | Тип | Описание | По умолчанию |
| --- | --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор региональных настроек, первичный ключ с автоинкрементом | |
| `CODE` | `StringField` | Код региональных настроек, например `ru` или `en` | |
| `NAME` | `StringField` | Название региональных настроек. Обязательное поле | |
| `FORMAT_DATE` | `StringField` | Формат даты в нотации региональных настроек. Обязательное поле | `MM/DD/YYYY` |
| `FORMAT_DATETIME` | `StringField` | Формат даты и времени в нотации региональных настроек. Обязательное поле | `MM/DD/YYYY HH:MI:SS` |
| `FORMAT_NAME` | `StringField` | Формат имени пользователя с полями `#NAME#`, `#LAST_NAME#` и другими. Обязательное поле | `#NAME# #LAST_NAME#` |
| `WEEK_START` | `IntegerField` | Первый день недели — `0` для воскресенья, `1` для понедельника | `0` |
| `CHARSET` | `StringField` | Кодировка. Обязательное поле | `UTF-8` |
| `DIRECTION` | `BooleanField` | Направление текста, значения `N` и `Y` — константы [RIGHT_TO_LEFT и LEFT_TO_RIGHT](#constants) | `Y` |
| `SHORT_DATE_FORMAT` | `StringField` | Маска короткой даты | `n/j/Y` |
| `MEDIUM_DATE_FORMAT` | `StringField` | Маска средней даты | `M j, Y` |
| `LONG_DATE_FORMAT` | `StringField` | Маска длинной даты | `F j, Y` |
| `FULL_DATE_FORMAT` | `StringField` | Маска полной даты с днем недели | `l, F j, Y` |
| `DAY_MONTH_FORMAT` | `StringField` | Маска дня и месяца | `F j` |
| `DAY_SHORT_MONTH_FORMAT` | `StringField` | Маска дня и короткого названия месяца | `M j` |
| `DAY_OF_WEEK_MONTH_FORMAT` | `StringField` | Маска дня недели, дня и месяца | `l, F j` |
| `SHORT_DAY_OF_WEEK_MONTH_FORMAT` | `StringField` | Маска короткого дня недели, дня и месяца | `D, F j` |
| `SHORT_DAY_OF_WEEK_SHORT_MONTH_FORMAT` | `StringField` | Маска короткого дня недели, дня и короткого названия месяца | `D, M j` |
| `SHORT_TIME_FORMAT` | `StringField` | Маска времени без секунд | `g:i a` |
| `LONG_TIME_FORMAT` | `StringField` | Маска времени с секундами | `g:i:s a` |
| `AM_VALUE` | `StringField` | Обозначение времени до полудня | `am` |
| `PM_VALUE` | `StringField` | Обозначение времени после полудня | `pm` |
| `NUMBER_THOUSANDS_SEPARATOR` | `StringField` | Разделитель разрядов | `,` |
| `NUMBER_DECIMAL_SEPARATOR` | `StringField` | Разделитель дробной части | `.` |
| `NUMBER_DECIMALS` | `IntegerField` | Число знаков после запятой | `2` |

Колонка «По умолчанию» показывает значение, которое метод `add` записывает, если поле не передали.

**Пример.** Код выводит значения полей `CODE`, `FORMAT_DATE` и `WEEK_START` региональных настроек `ru` и `en`:

```php
<?php
use Bitrix\Main\Localization\CultureTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cultures = CultureTable::getList([
    'select' => ['CODE', 'FORMAT_DATE', 'WEEK_START'],
    'filter' => ['@CODE' => ['ru', 'en']],
    'order' => ['ID' => 'ASC'],
]);

while ($culture = $cultures->fetch())
{
    echo $culture['CODE'] . ' ' . $culture['FORMAT_DATE'] . ' ' . $culture['WEEK_START'] . "\n";
}
```

На установке с русскими и английскими региональными настройками код выведет:

```text
ru DD.MM.YYYY 1
en MM/DD/YYYY 0
```

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query`, метод записи [add](../../orm/data/data-manager/add.md) и методы работы с объектами `createObject`, `wakeUpObject` работают так же, как в классе [DataManager](../../orm/data/data-manager/index.md). Класс объекта записи — [Bitrix\Main\Context\Culture](../../context/culture/index.md).

## Смотрите также

- [Culture](../../context/culture/index.md)
- [Context::getCulture](../../context/get-culture.md)
- [LanguageTable](../language-table/index.md)
- [SiteTable](../../site-table/index.md)
- [Локализация](../../../../advanced/localization.md)
