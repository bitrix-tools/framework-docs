---
title: Получить настройки полей инфоблока CIBlock::GetFields
description: 'Метод CIBlock::GetFields возвращает настройки полей элемента и раздела инфоблока. Состав полей, ключи настроек и значения по умолчанию.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::GetFields` возвращает настройки полей элемента и раздела инфоблока. Настройки хранятся отдельно от полей инфоблока и задают обязательность, значение по умолчанию и видимость поля в форме редактирования.

Сигнатура метода в классе `CIBlock`:

```php
public static function GetFields($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор инфоблока. Метод приводит значение к числу |

## Возвращаемое значение

Метод возвращает массив настроек. Ключ массива — идентификатор поля, значение — массив [настроек поля](#settings). Настройки из базы данных метод накладывает на значения по умолчанию.

Если инфоблока нет, метод возвращает набор настроек по умолчанию, а не ошибку.

### Поля элемента {#element-fields}

Эти поля описывают свойства элемента инфоблока.

| Поле | Описание |
| --- | --- |
| `IBLOCK_SECTION` | Задает поведение привязки элемента к разделам |
| `ACTIVE` | Задает активность элемента |
| `ACTIVE_FROM`, `ACTIVE_TO` | Задают начало и конец периода активности |
| `SORT` | Задает индекс сортировки элемента |
| `NAME` | Задает название элемента |
| `PREVIEW_PICTURE` | Задает картинку анонса и правила ее обработки |
| `PREVIEW_TEXT_TYPE`, `PREVIEW_TEXT` | Задают тип и текст анонса |
| `DETAIL_PICTURE` | Задает детальную картинку и правила ее обработки |
| `DETAIL_TEXT_TYPE`, `DETAIL_TEXT` | Задают тип и детальный текст |
| `XML_ID` | Задает внешний код элемента |
| `CODE` | Задает символьный код и правила транслитерации |
| `TAGS` | Задает теги элемента |

### Поля раздела {#section-fields}

Эти поля описывают свойства раздела инфоблока. Имена начинаются с префикса `SECTION_`.

| Поле | Описание |
| --- | --- |
| `SECTION_NAME` | Задает название раздела |
| `SECTION_PICTURE` | Задает картинку анонса раздела и правила ее обработки |
| `SECTION_DESCRIPTION_TYPE`, `SECTION_DESCRIPTION` | Задают тип и описание раздела |
| `SECTION_DETAIL_PICTURE` | Задает детальную картинку раздела и правила ее обработки |
| `SECTION_XML_ID` | Задает внешний код раздела |
| `SECTION_CODE` | Задает символьный код раздела и правила транслитерации |

### Журнал событий и служебные настройки {#log-fields}

Эти поля управляют записью в журнал событий и служебными флагами формы.

| Поле | Описание |
| --- | --- |
| `LOG_SECTION_ADD`, `LOG_SECTION_EDIT`, `LOG_SECTION_DELETE` | Задают запись в журнал при добавлении, изменении и удалении раздела |
| `LOG_ELEMENT_ADD`, `LOG_ELEMENT_EDIT`, `LOG_ELEMENT_DELETE` | Задают запись в журнал при добавлении, изменении и удалении элемента |
| `XML_IMPORT_START_TIME` | Задает время начала импорта. Поле скрыто в форме |
| `DETAIL_TEXT_TYPE_ALLOW_CHANGE`, `PREVIEW_TEXT_TYPE_ALLOW_CHANGE`, `SECTION_DESCRIPTION_TYPE_ALLOW_CHANGE` | Задают возможность менять тип текста в форме. Поля скрыты в форме |

## Настройки поля {#settings}

Каждое поле описано массивом из четырех ключей. Ключи `IS_REQUIRED` и `DEFAULT_VALUE` метод собирает из двух источников.

#|
|| **Ключ** | **Описание** ||
|| NAME | Содержит название поля для формы. Метод берет его из языковых фраз модуля ||
|| IS_REQUIRED | Содержит признак обязательного поля — `Y` или `N`. Для части полей метод всегда возвращает `Y` и настройку из базы данных не учитывает. Для остальных полей значение берется из базы данных, а если настройки нет — `N` ||
|| DEFAULT_VALUE | Содержит значение по умолчанию. Для полей с массивом настроек метод объединяет массив из базы данных со значениями по умолчанию, для остальных полей возвращает значение из базы данных как есть ||
|| VISIBLE | Содержит признак показа поля в форме — `Y` или `N` ||
|#

Метод всегда возвращает `Y` в ключе `IS_REQUIRED` для полей `ACTIVE`, `NAME`, `PREVIEW_TEXT_TYPE`, `DETAIL_TEXT_TYPE`, `XML_ID`, `SECTION_NAME` и `SECTION_DESCRIPTION_TYPE`. Остальные поля получают признак из базы данных, а без настройки — `N`. Наличие значения по умолчанию на признак обязательности не влияет.

### Ключи `DEFAULT_VALUE` {#default-value}

Для поля `CODE` и `SECTION_CODE` массив настроек содержит ключи `UNIQUE`, `TRANSLITERATION`, `TRANS_LEN`, `TRANS_CASE`, `TRANS_SPACE`, `TRANS_OTHER`, `TRANS_EAT` и `USE_GOOGLE`.

#|
|| **Ключ** | **Описание** ||
|| UNIQUE | Требует уникальности символьного кода в пределах инфоблока ||
|| TRANSLITERATION | Включает транслитерацию названия в символьный код ||
|| TRANS_LEN | Задает максимальную длину кода. Метод ограничивает значение от 1 до 255, а некорректное заменяет на 100 ||
|| TRANS_CASE | Задает регистр кода: `L` — нижний, `U` — верхний, пустая строка сохраняет регистр ||
|| TRANS_SPACE | Задает символ, которым заменяется пробел ||
|| TRANS_OTHER | Задает символ, которым заменяются остальные недопустимые символы ||
|| TRANS_EAT | Убирает повторы символа замены: несколько недопустимых символов подряд дают один символ замены ||
|| USE_GOOGLE | Включает транслитерацию через внешний сервис ||
|#

Для поля `IBLOCK_SECTION` в `DEFAULT_VALUE` есть ключ `KEEP_IBLOCK_SECTION_ID`: значение `Y` разрешает выбрать основной раздел элемента.

Картинки `PREVIEW_PICTURE`, `DETAIL_PICTURE`, `SECTION_PICTURE` и `SECTION_DETAIL_PICTURE` получают в `DEFAULT_VALUE` одинаковый набор ключей:

-  обработка размера — `SCALE`, `WIDTH`, `HEIGHT`, `IGNORE_ERRORS`, `METHOD`, `COMPRESSION`.

-  анонс из детальной картинки — `FROM_DETAIL`, `UPDATE_WITH_DETAIL`, `DELETE_WITH_DETAIL` (только у `PREVIEW_PICTURE` и `SECTION_PICTURE`).

-  водяной знак текстом — `USE_WATERMARK_TEXT`, `WATERMARK_TEXT`, `WATERMARK_TEXT_FONT`, `WATERMARK_TEXT_COLOR`, `WATERMARK_TEXT_SIZE`, `WATERMARK_TEXT_POSITION`.

-  водяной знак картинкой — `USE_WATERMARK_FILE`, `WATERMARK_FILE`, `WATERMARK_FILE_ALPHA`, `WATERMARK_FILE_POSITION`, `WATERMARK_FILE_ORDER`.

## Примеры

Пример читает настройки полей инфоблока с идентификатором `1`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$fields = CIBlock::GetFields(1);

foreach (['NAME', 'ACTIVE', 'SORT'] as $fieldId)
{
    echo $fieldId, ' IS_REQUIRED: ', $fields[$fieldId]['IS_REQUIRED'], PHP_EOL;
}

echo 'CODE UNIQUE: ', $fields['CODE']['DEFAULT_VALUE']['UNIQUE'], PHP_EOL;
echo 'CODE TRANS_LEN: ', $fields['CODE']['DEFAULT_VALUE']['TRANS_LEN'], PHP_EOL;
```

Например:

```text
NAME IS_REQUIRED: Y
ACTIVE IS_REQUIRED: Y
SORT IS_REQUIRED: N
CODE UNIQUE: Y
CODE TRANS_LEN: 100
```

## Смотрите также

- [Получить поля и настройки инфоблока](get-array-by-id.md)
- [Изменить инфоблок](update.md)
- [Создать инфоблок](../../../modules/iblocks/setup.md#create-iblock)
