---
title: LanguageTable — ORM-класс языков интерфейса
description: Класс Bitrix\Main\Localization\LanguageTable читает через ORM языки интерфейса — идентификатор, название, активность, код IETF и региональные настройки языка.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Localization`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `LanguageTable` — ORM-класс языков интерфейса. Методы `getList`, `getById`, `getRow`, `query` и другие методы выборки [DataManager](../../orm/data/data-manager/index.md) читают языки — идентификатор, название, активность, язык по умолчанию и региональные настройки. Через связь `CULTURE` в той же выборке доступны формат даты, кодировка и другие региональные параметры языка.

Языки настраивают в административном разделе на странице *Настройки > Настройки продукта > Языковые параметры > Языки интерфейса*. Подробнее — в статье [Локализация](../../../../advanced/localization.md#interface-languages).

Метод [Context::getLanguageObject](../../context/get-language-object.md) возвращает объект языка текущего запроса. Отдельный запрос к `LanguageTable` для этого не нужен.

Чтобы создать, изменить или удалить язык, используйте методы класса `CLanguage` из классического API:

- `Add` и `Update` проверяют поля `LID`, `CULTURE_ID`, `NAME`, `SORT` и снимают признак языка по умолчанию с других языков,
- `Add` отправляет событие `OnAfterLanguageAdd`,
- `Delete` отправляет события `OnBeforeLanguageDelete` и `OnLanguageDelete` и не дает удалить язык, который назначен сайту.

Класс `LanguageTable` наследует методы `add`, `update` и `delete` от `DataManager`. Эти методы отправляют только события ORM и не выполняют этих проверок.

Собственных методов у класса нет.

## Поля

### Основные поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `LID` | `StringField` | Идентификатор языка из двух символов, например `ru`, первичный ключ |
| `SORT` | `IntegerField` | Сортировка языка в списках |
| `DEF` | `BooleanField` | Признак языка по умолчанию, значения `N` и `Y` |
| `ACTIVE` | `BooleanField` | Активность языка, значения `N` и `Y` |
| `NAME` | `StringField` | Название языка, например `English` |
| `CULTURE_ID` | `IntegerField` | Идентификатор региональных настроек языка |
| `CODE` | `StringField` | Код языка в формате IETF BCP 47. В административном разделе — поле «Код языка (IETF BCP 47)» |

### Вычисляемые поля

| Поле | Описание |
| --- | --- |
| `ID` | Повторяет значение `LID` |
| `LANGUAGE_ID` | Повторяет значение `LID` |

Выборка по маске `*` не возвращает вычисляемые поля. Перечислите их в ключе `select`.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `CULTURE` | [Bitrix\Main\Localization\CultureTable](../culture-table/index.md) | Региональные настройки с идентификатором из `CULTURE_ID`, соединение `LEFT JOIN` |

**Пример.** Код выводит активные языки в порядке сортировки с форматом даты из региональных настроек:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::getList([
    'select' => ['LID', 'NAME', 'DEF', 'FORMAT_DATE' => 'CULTURE.FORMAT_DATE'],
    'filter' => ['=ACTIVE' => 'Y'],
    'order' => ['SORT' => 'ASC'],
]);

while ($language = $languages->fetch())
{
    echo $language['LID'] . ' ' . $language['NAME'] . ' ' . $language['DEF'] . ' ' . $language['FORMAT_DATE'] . "\n";
}
```

На установке с русским и английским языками код выведет:

```text
ru Russian Y DD.MM.YYYY
en English N MM/DD/YYYY
```

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../orm/data/data-manager/index.md).

### Унаследованные методы

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query` и методы работы с объектами `createObject`, `wakeUpObject` работают как в классе [DataManager](../../orm/data/data-manager/index.md). Объект записи — класс `Bitrix\Main\Localization\EO_Language`.

## Смотрите также

- [Локализация](../../../../advanced/localization.md)
- [Context::getLanguageObject](../../context/get-language-object.md)
- [Loc](../loc/index.md)
- [SiteTable](../../site-table/index.md)
