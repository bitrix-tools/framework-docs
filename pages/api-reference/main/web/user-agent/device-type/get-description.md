---
title: Получить названия типов устройств DeviceType::getDescription
description: Статический метод DeviceType::getDescription возвращает массив названий типов устройств на текущем или заданном языке, где ключ — константа типа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `DeviceType::getDescription` возвращает названия типов устройств из языкового файла модуля `main`. Метод нужен, чтобы показать пользователю тип устройства, который вернул [Browser::getDeviceType](../browser/get-device-type.md).

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\DeviceType`:

```php
public static function getDescription($lang = null): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| lang | `string` или `null` | Задает код языка, например `'en'`. При `null` метод берет текущий язык из [Loc::getCurrentLang](../../../localization/loc/get-current-lang.md). По умолчанию — `null` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив из пяти элементов. Ключи — константы типа от `DeviceType::UNKNOWN` до `DeviceType::TV`, значения — названия типов. Для русского языка метод вернет `[0 => 'Неизвестно', 1 => 'Десктоп', 2 => 'Телефон', 3 => 'Планшет', 4 => 'ТВ']`. Если фразы нет ни на заданном языке, ни на языке по умолчанию, значение будет `null`.

## Особенности

- Метод берет названия через [Loc::getMessage](../../../localization/loc/get-message.md). Если перевода на язык нет, подставляются названия на языке по умолчанию из [Loc::getDefaultLang](../../../localization/loc/get-default-lang.md). Для `'de'` и неизвестных кодов это обычно английский, для `'kz'`, `'by'` и `'uz'` — русский.
- Метод запоминает результат для каждого кода языка до конца работы PHP-процесса. Если после вызова без аргумента сменить текущий язык методом [Loc::setCurrentLang](../../../localization/loc/set-current-lang.md), повторный вызов без аргумента вернет названия на прежнем языке. В таком случае передайте код языка явно.
- Не передавайте пустую строку. Она означает язык `en` по умолчанию, но делит запись кэша с вызовом без аргумента. Какой язык вернут оба вызова, зависит от того, какой был первым.
- В массиве есть ключи только для пяти констант класса. Если тип устройства задан другим числом, например методом [Browser::setDeviceType](../browser/set-device-type.md), проверяйте ключ оператором `??`.

## Примеры

**Пример.** Код выводит названия типов на английском языке:

```php
<?php
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$names = DeviceType::getDescription('en');

echo $names[DeviceType::TABLET] . ', ' . $names[DeviceType::TV];
```

Код выведет `Tablet, TV`.

**Пример.** Код выводит название типа устройства текущего запроса и учитывает неизвестный код:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$names = DeviceType::getDescription();
$deviceType = Browser::detect()->getDeviceType();

echo $names[$deviceType] ?? $names[DeviceType::UNKNOWN];
```

Для запроса из мобильного приложения Битрикс24 на iPhone на русском языке код выведет `Телефон`. Без заголовка `User-Agent`, например в консольном скрипте, код выведет `Неизвестно`.

## Смотрите также

- [DeviceType](index.md)
- [Browser::getDeviceType](../browser/get-device-type.md)
