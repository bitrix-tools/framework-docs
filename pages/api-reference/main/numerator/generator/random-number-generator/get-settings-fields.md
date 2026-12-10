---
title: Получить поле формы настроек RandomNumberGenerator::getSettingsFields
description: Статический метод RandomNumberGenerator::getSettingsFields возвращает описание поля length для формы в интерфейсе. Поле задает длину случайной строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RandomNumberGenerator::getSettingsFields` возвращает описание поля `length` для формы в интерфейсе. Поле задает длину случайной строки. Нумератор добавляет результат в ключ `settingsFields` метода [Numerator::getSettingsFields](../../numerator/get-settings-fields.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\RandomNumberGenerator`:

```php
public static function getSettingsFields()
```

## Возвращаемое значение

Метод возвращает список из одного поля `length`. Поле — массив с ключами:

#|
|| Ключ | Описание ||
|| settingName<br>`string` | Имя настройки — `length` ||
|| type<br>`string` | Тип поля формы — `int` ||
|| default<br>`int` | Значение по умолчанию — `5` ||
|| title<br>`string` | Подпись поля из языкового файла ||
|#

## Примеры

**Пример.** Код выводит подпись поля `length` и его значение по умолчанию:

```php
<?php
use Bitrix\Main\Numerator\Generator\RandomNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (RandomNumberGenerator::getSettingsFields() as $field)
{
    echo $field['title'] . ' — ' . $field['default'] . PHP_EOL;
}
```

Код выведет `Длина случайной последовательности символов — 5`.

## Смотрите также

- [Numerator::getSettingsFields](../../numerator/get-settings-fields.md)
- [RandomNumberGenerator::setConfig](set-config.md)
