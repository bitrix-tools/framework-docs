---
title: Получить формат даты и времени Culture::getDateTimeFormat
description: Метод Culture::getDateTimeFormat возвращает формат даты и времени региональных настроек, например DD.MM.YYYY HH:MI:SS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Culture::getDateTimeFormat` возвращает формат даты и времени региональных настроек. Метод возвращает значение поля `FORMAT_DATETIME` так же, как именованный метод ORM `getFormatDatetime`. Аналог в классическом API — константа `FORMAT_DATETIME`.

Сигнатура метода в классе `Bitrix\Main\Context\Culture`:

```php
public function getDateTimeFormat()
```

## Возвращаемое значение

Метод возвращает строку формата в нотации региональных настроек, например `DD.MM.YYYY HH:MI:SS`. Перевести формат в маску функции PHP `date` можно методом [Date::convertFormatToPhp](../../type/date/convert-format-to-php.md).

Если поле не загружено в объект, метод возвращает `null`. Объект из [Context::getCulture](../get-culture.md) содержит все поля.

## Примеры

**Пример.** Код выводит формат даты и времени для всех региональных настроек:

```php
<?php
use Bitrix\Main\Localization\CultureTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cultures = CultureTable::getList([
    'select' => ['ID', 'CODE', 'FORMAT_DATETIME'],
    'order' => ['ID' => 'ASC'],
])->fetchCollection();

foreach ($cultures as $culture)
{
    echo $culture->getCode() . ' — ' . $culture->getDateTimeFormat() . "\n";
}
```

На сайте с русскими и английскими региональными настройками код выведет:

```text
ru — DD.MM.YYYY HH:MI:SS
en — MM/DD/YYYY H:MI:SS T
```

## Смотрите также

- [Culture::getDateFormat](get-date-format.md)
- [Поля региональных настроек](index.md#fields)
