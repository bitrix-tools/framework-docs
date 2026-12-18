---
title: Получить формат даты Culture::getDateFormat
description: Метод Culture::getDateFormat возвращает формат даты региональных настроек, например DD.MM.YYYY.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Culture::getDateFormat` возвращает формат даты региональных настроек. Метод возвращает значение поля `FORMAT_DATE` так же, как именованный метод ORM `getFormatDate`. Аналог в классическом API — константа `FORMAT_DATE`.

Сигнатура метода в классе `Bitrix\Main\Context\Culture`:

```php
public function getDateFormat()
```

## Возвращаемое значение

Метод возвращает строку формата в нотации региональных настроек, например `DD.MM.YYYY`. Перевести формат в маску функции PHP `date` можно методом [Date::convertFormatToPhp](../../type/date/convert-format-to-php.md).

Если поле не загружено в объект, метод возвращает `null`. Объект из [Context::getCulture](../get-culture.md) содержит все поля.

## Примеры

**Пример.** Код выводит формат даты текущих региональных настроек и ту же маску в нотации функции PHP `date`:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Type\Date;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$culture = Context::getCurrent()->getCulture();

if ($culture !== null)
{
    $format = $culture->getDateFormat();
    echo $format . ' → ' . Date::convertFormatToPhp($format) . "\n";
}
```

Для русских региональных настроек код выведет:

```text
DD.MM.YYYY → d.m.Y
```

## Смотрите также

- [Culture::getDateTimeFormat](get-date-time-format.md)
- [Date::getFormat](../../type/date/get-format.md)
