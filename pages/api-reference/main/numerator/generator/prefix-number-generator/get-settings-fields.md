---
title: Получить поле формы настроек PrefixNumberGenerator::getSettingsFields
description: Статический метод PrefixNumberGenerator::getSettingsFields возвращает описание поля префикса для формы настроек нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PrefixNumberGenerator::getSettingsFields` возвращает описание поля префикса для формы в интерфейсе. Нумератор добавляет результат в ключ `settingsFields` метода [Numerator::getSettingsFields](../../numerator/get-settings-fields.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\PrefixNumberGenerator`:

```php
public static function getSettingsFields()
```

## Возвращаемое значение

Метод возвращает список из одного поля `prefix`. Поле — массив с ключами:

#|
|| Ключ | Описание ||
|| settingName<br>`string` | Имя настройки — `prefix` ||
|| type<br>`string` | Тип поля формы — `string` ||
|| title<br>`string` | Подпись поля из языкового файла ||
|#

В описании поля нет значения по умолчанию.

## Примеры

**Пример.** Код выводит описание поля настроек генератора:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

print_r(PrefixNumberGenerator::getSettingsFields());
```

Код выведет:

```text
Array
(
    [0] => Array
        (
            [settingName] => prefix
            [type] => string
            [title] => Префикс
        )

)
```

## Смотрите также

- [Numerator::getSettingsFields](../../numerator/get-settings-fields.md)
- [PrefixNumberGenerator::setConfig](set-config.md)
