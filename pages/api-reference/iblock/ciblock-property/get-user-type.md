---
title: Получить пользовательские типы CIBlockProperty::GetUserType
description: 'Метод CIBlockProperty::GetUserType возвращает описание пользовательских типов свойств, которые собраны событием OnIBlockPropertyBuildList. Ключи описания, функция ConvertToDB и другие.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockProperty::GetUserType` возвращает описание пользовательских типов свойств. Типы собирает событие `OnIBlockPropertyBuildList`, поэтому набор типов зависит от установленных модулей.

Сигнатура метода в классе `CIBlockProperty`:

```php
public static function GetUserType($USER_TYPE = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| USER_TYPE | `string`, `false` | Задает код типа. По умолчанию — `false`, тогда метод возвращает все типы |

## Возвращаемое значение {#value}

Без аргумента метод возвращает массив всех типов. Ключ массива — код типа `USER_TYPE`, значение — описание типа.

С кодом метод возвращает описание одного типа. Для неизвестного кода и для пустой строки метод возвращает пустой массив.

### Ключи описания {#keys}

Описание типа — массив с данными о типе и функциями, которые вызывает модуль. Набор функций зависит от типа.

| Ключ | Описание |
| --- | --- |
| PROPERTY_TYPE | Содержит базовый тип свойства, например `S` или `N` |
| USER_TYPE | Содержит код типа, по нему тип находят в описании свойства |
| DESCRIPTION | Содержит название типа для интерфейса |
| ConvertToDB | Преобразует значение перед записью в базу данных. Функцию вызывают при записи значения свойства у элемента, а методы `Add` и `Update` — еще и для значения по умолчанию |
| ConvertFromDB | Преобразует значение после чтения из базы данных. Функцию вызывают при чтении значения свойства у элемента, а метод `Fetch` результата `GetList` — еще и для значения по умолчанию |
| CheckFields | Проверяет значение. Функцию вызывают при проверке значения свойства у элемента, а методы `Add` и `Update` — еще и для значения по умолчанию |
| PrepareSettings | Готовит настройки типа. Метод `Add` и метод `Update` вызывают функцию и сохраняют результат в поле `USER_TYPE_SETTINGS` |
| GetLength | Возвращает длину значения. Функцию вызывает `CIBlockElement` при проверке значения свойства |
| GetSettingsHTML | Возвращает HTML формы настроек типа для административного раздела |
| GetPropertyFieldHtml | Возвращает HTML поля ввода для одного значения в административном разделе |
| GetPropertyFieldHtmlMulty | Возвращает HTML полей ввода для множественного значения |
| GetAdminListViewHTML | Возвращает HTML значения в списке элементов административного раздела |
| GetPublicViewHTML | Возвращает HTML значения в публичной части сайта |
| GetPublicEditHTML | Возвращает HTML поля редактирования в публичной части сайта |
| GetPublicEditHTMLMulty | Возвращает HTML полей редактирования множественного значения в публичной части сайта |
| GetUIFilterProperty | Возвращает описание поля для фильтра интерфейса |
| GetAdminFilterHTML | Возвращает HTML поля фильтра в административном разделе |
| GetPublicFilterHTML | Возвращает HTML поля фильтра в публичной части сайта |
| AddFilterFields | Добавляет условие фильтра по значению свойства при поиске элементов |
| GetSearchContent | Возвращает текст значения для поискового индекса |
| GetORMFields | Задает поля и значения свойства для ORM-запросов к элементам |

## Особенности

-  Метод собирает типы один раз за запрос. Повторный вызов возвращает тот же массив, а типы, зарегистрированные после первого вызова, в него не попадают.

-  В набор попадают только события, которые вернули массив с ключом `USER_TYPE`. Остальные результаты метод пропускает.

-  Пустая строка и неизвестный код дают одинаковый результат — пустой массив.

-  Код типа чувствителен к регистру: `'HTML'` возвращает описание типа, а `'html'` — пустой массив.

## Примеры

Пример выводит описание типа `HTML` и размер массива для неизвестного кода.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = CIBlockProperty::GetUserType('HTML');

echo 'USER_TYPE: ', $type['USER_TYPE'], PHP_EOL;
echo 'PROPERTY_TYPE: ', $type['PROPERTY_TYPE'], PHP_EOL;
echo 'DESCRIPTION: ', $type['DESCRIPTION'], PHP_EOL;

$functions = [];

foreach (array_keys($type) as $key)
{
    if (!in_array($key, ['PROPERTY_TYPE', 'USER_TYPE', 'DESCRIPTION'], true))
    {
        $functions[] = $key;
    }
}

sort($functions);

echo 'Ключи описания: ', implode(', ', $functions), PHP_EOL;

$unknown = CIBlockProperty::GetUserType('NO_SUCH_TYPE');
echo 'Неизвестный тип: ', count($unknown), PHP_EOL;
```

Например:

```text
USER_TYPE: HTML
PROPERTY_TYPE: S
DESCRIPTION: HTML/текст
Ключи описания: ConvertFromDB, ConvertToDB, GetAdminListViewHTML, GetLength, GetPropertyFieldHtml, GetPublicEditHTML, GetPublicViewHTML, GetSettingsHTML, GetUIFilterProperty, PrepareSettings
Неизвестный тип: 0
```

## Смотрите также

- [Создать свойство пользовательского типа](../../../modules/iblocks/setup.md#user-type-property)
- [Добавить свойство](add.md)
