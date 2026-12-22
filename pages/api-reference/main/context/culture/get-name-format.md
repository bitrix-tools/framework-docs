---
title: Получить формат имени Culture::getNameFormat
description: 'Метод Culture::getNameFormat возвращает формат имени пользователя региональных настроек, например #NAME# #LAST_NAME#.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Culture::getNameFormat` возвращает формат имени пользователя региональных настроек. Метод возвращает значение поля `FORMAT_NAME` так же, как именованный метод ORM `getFormatName`.

Сигнатура метода в классе `Bitrix\Main\Context\Culture`:

```php
public function getNameFormat()
```

## Возвращаемое значение

Метод возвращает шаблон имени с полями пользователя в решетках, например `#NAME# #LAST_NAME#`. Такой шаблон принимает метод классического API `CUser::FormatName`.

Если поле не загружено в объект, метод возвращает `null`. Объект из [Context::getCulture](../get-culture.md) содержит все поля.

## Примеры

**Пример.** Код собирает имя по формату текущих региональных настроек:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$culture = Context::getCurrent()->getCulture();

if ($culture !== null)
{
    $format = $culture->getNameFormat();
    echo $format . "\n";
    echo CUser::FormatName($format, ['NAME' => 'First', 'LAST_NAME' => 'Last'], false, false) . "\n";
}
```

Для формата по умолчанию код выведет:

```text
#NAME# #LAST_NAME#
First Last
```

## Смотрите также

- [Culture::getDateFormat](get-date-format.md)
- [Поля региональных настроек](index.md#fields)
