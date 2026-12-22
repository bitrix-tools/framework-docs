---
title: Получить данные фразы строкой LocalizableMessage::serialize
description: Метод LocalizableMessage::serialize возвращает строку с кодом фразы, заменами, языком и путем к файлу фразы. Метод нужен для интерфейса Serializable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LocalizableMessage::serialize` возвращает данные фразы строкой. Метод реализует встроенный интерфейс PHP `\Serializable`.

Сигнатура метода в классе `Bitrix\Main\Localization\LocalizableMessage`:

```php
public function serialize(): string
```

## Возвращаемое значение

Метод возвращает результат функции `serialize` для массива из четырех ключей:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `code` | `string` | Код фразы |
| `replace` | `array` или `null` | Замены в тексте фразы |
| `language` | `string` или `null` | Язык для приведения к строке |
| `phraseSrcFile` | `string` | Путь к файлу, которому принадлежит фраза |

## Особенности

- Строка описывает массив, а не объект. Чтобы восстановить фразу из строки, вызовите метод [unserialize](unserialize.md) у существующего объекта.
- Если передать сам объект в функцию `serialize`, она не вызывает этот метод, а сохраняет объект через магический метод `__serialize` с теми же четырьмя ключами. Подробнее — в разделе [Приведение к строке и сериализация](index.md#magic).
- Строка содержит путь к файлу фразы на сервере. Не показывайте ее пользователю.

## Примеры

**Пример.** Код сохраняет данные фразы строкой и выводит ключи сохраненного массива:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new LocalizableMessage('MAIN_VALIDATION_LENGTH_INVALID_MIN_PLURAL_2', ['#MIN#' => 5], 'en');

$data = $message->serialize();

echo implode(', ', array_keys(unserialize($data)));
```

Код выведет `code, replace, language, phraseSrcFile`.

## Смотрите также

- [LocalizableMessage::unserialize](unserialize.md)
- [LocalizableMessage](index.md)
