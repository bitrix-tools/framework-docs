---
title: Получить поля формы настроек SequentNumberGenerator::getSettingsFields
description: Статический метод SequentNumberGenerator::getSettingsFields возвращает описание полей настроек генератора для формы в интерфейсе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::getSettingsFields` возвращает описание полей настроек генератора для формы в интерфейсе. Нумератор добавляет результат в ключ `settingsFields` метода [Numerator::getSettingsFields](../../numerator/get-settings-fields.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public static function getSettingsFields()
```

## Возвращаемое значение

Метод возвращает список полей `length`, `padString`, `start`, `step`, `periodicBy`, `timezone` и `isDirectNumeration`. Каждое поле — массив с ключами:

#|
|| Ключ | Описание ||
|| settingName<br>`string` | Имя параметра конфигурации ||
|| type<br>`string` | Тип поля формы — `int`, `string`, `array` или `boolean` ||
|| title<br>`string` | Подпись поля из языкового файла ||
|| default<br>`mixed` | Значение по умолчанию. Есть у полей `length`, `padString`, `start` и `step` ||
|| values<br>`array` | Варианты значения. Есть у полей `periodicBy` и `timezone`. Вариант `periodicBy` содержит ключи `settingName`, `value` и `title`. Вариант `timezone` содержит ключи `settingName` с подписью часового пояса и `value` с его идентификатором ||
|#

## Примеры

**Пример.** Код выводит имена и подписи полей настроек генератора:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (SequentNumberGenerator::getSettingsFields() as $field)
{
    echo $field['settingName'] . ' — ' . $field['title'] . PHP_EOL;
}
```

Код выведет семь строк, первая из них — `length — Длина последовательного номера`.

## Смотрите также

- [Numerator::getSettingsFields](../../numerator/get-settings-fields.md)
- [SequentNumberGenerator::setConfig](set-config.md)
