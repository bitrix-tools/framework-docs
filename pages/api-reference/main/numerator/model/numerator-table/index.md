---
title: NumeratorTable — ORM-класс нумераторов
description: Класс Bitrix\Main\Numerator\Model\NumeratorTable хранит нумераторы — название, шаблон, тип, код и настройки генераторов, — читает их списком и по коду.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Model`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `NumeratorTable` — ORM-класс нумераторов. Каждая запись хранит название, шаблон, тип, код нумератора и настройки его генераторов. Значения счетчиков в записи нет.

Создавать, менять и загружать нумераторы удобнее через класс [Numerator](../../numerator/index.md). Он проверяет конфигурацию и генераторы шаблона. Методы `NumeratorTable` пригодятся, когда нужно прочитать записи напрямую, например вывести список нумераторов или найти идентификатор по коду.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getNumeratorList](get-numerator-list.md) | Возвращает нумераторы заданного типа | |
| [getIdByCode](get-id-by-code.md) | Возвращает идентификатор нумератора по коду | |
| [loadSettings](load-settings.md) | Возвращает конфигурацию нумератора из базы данных | |
| [saveNumerator](save-numerator.md) | Создает или изменяет запись нумератора | |

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор нумератора, первичный ключ |
| `NAME` | `StringField` | Название нумератора. Обязательное поле |
| `TEMPLATE` | `StringField` | Шаблон номера, например `DOC-{NUMBER}`. Обязательное поле |
| `SETTINGS` | `StringField` | Настройки генераторов в формате JSON. Обязательное поле |
| `TYPE` | `StringField` | Тип нумератора. По умолчанию — `DEFAULT` |
| `CODE` | `StringField` | Символьный код нумератора, до 255 символов, уникальный среди нумераторов. Значение — `null` или непустая строка |
| `CREATED_AT` | `DatetimeField` | Дата создания |
| `CREATED_BY` | `IntegerField` | Идентификатор пользователя, который создал нумератор |
| `UPDATED_AT` | `DatetimeField` | Дата изменения |
| `UPDATED_BY` | `IntegerField` | Идентификатор пользователя, который изменил нумератор |

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md).

### Унаследованные методы

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query` и методы работы с объектами `createObject`, `wakeUpObject` работают как в классе [DataManager](../../../orm/data/data-manager/index.md).

## Примеры

**Пример.** Код выводит идентификатор, название и шаблон нумераторов типа `VENDOR_MODULE_DOC`:

```php
<?php
use Bitrix\Main\Numerator\Model\NumeratorTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows = NumeratorTable::getList([
    'select' => ['ID', 'NAME', 'TEMPLATE'],
    'filter' => ['=TYPE' => 'VENDOR_MODULE_DOC'],
    'order' => ['ID' => 'ASC'],
]);

while ($row = $rows->fetch())
{
    echo $row['ID'] . ' ' . $row['NAME'] . ' ' . $row['TEMPLATE'] . PHP_EOL;
}
```

## Смотрите также

- [Numerator](../../numerator/index.md)
- [Нумератор](../../../../../advanced/numerator.md)
