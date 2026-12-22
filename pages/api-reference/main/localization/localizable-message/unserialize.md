---
title: Восстановить данные фразы LocalizableMessage::unserialize
description: Метод LocalizableMessage::unserialize записывает в объект код фразы, замены, язык и путь к файлу фразы из строки метода serialize.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LocalizableMessage::unserialize` восстанавливает данные фразы из строки метода [serialize](serialize.md). Новые значения заменяют код, замены, язык и путь к файлу фразы в текущем объекте. Метод реализует встроенный интерфейс PHP `\Serializable`.

Сигнатура метода в классе `Bitrix\Main\Localization\LocalizableMessage`:

```php
public function unserialize($data): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Задает строку, которую вернул метод [serialize](serialize.md) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Функция `unserialize` не может разобрать строку, или в массиве нет ключа `code` |

## Особенности

- Метод разбирает строку функцией `unserialize` с параметром `allowed_classes`, равным `false`. Объекты в заменах становятся объектами `__PHP_Incomplete_Class`. Передавайте в замены строки и числа.
- Если в массиве нет ключей `replace`, `language` или `phraseSrcFile`, метод записывает в эти свойства `null`.
- Если передать строку с объектом в функцию `unserialize`, она не вызывает этот метод, а восстанавливает объект через магический метод `__unserialize`. Подробнее — в разделе [Приведение к строке и сериализация](index.md#magic).

## Примеры

**Пример.** Код сохраняет данные фразы строкой и восстанавливает их в другом объекте:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new LocalizableMessage(
    'MAIN_VALIDATION_LENGTH_INVALID_MIN_PLURAL_2',
    ['#MIN#' => 5],
    'en',
    $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/lib/Validation/Validator/LengthValidator.php'
);
$data = $message->serialize();

$copy = new LocalizableMessage('DEMO_API_EMPTY');
$copy->unserialize($data);

echo $copy;
```

Код выведет `String length must be at least 5 characters.`.

## Смотрите также

- [LocalizableMessage::serialize](serialize.md)
- [LocalizableMessage](index.md)
