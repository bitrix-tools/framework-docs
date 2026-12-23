---
title: LocalizableMessage — фраза, которую переводят при выводе
description: Класс Bitrix\Main\Localization\LocalizableMessage хранит код языковой фразы и замены и возвращает текст на нужном языке в момент вывода.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Localization`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `LocalizableMessage` откладывает перевод фразы до вывода. Объект хранит код фразы из языкового файла, замены и путь к файлу, которому принадлежит фраза. Метод [localize](localize.md) возвращает текст на любом языке в любой момент до конца запроса. Так ошибку можно создать один раз, а показать на языке пользователя и записать в журнал на английском.

Метод [Loc::getMessage](../loc/get-message.md) возвращает текст сразу на текущем языке. Объект `LocalizableMessage` нужен, когда язык вывода еще неизвестен или текст требуется на нескольких языках.

Объект принимают:

- конструктор [Error](../../error/index.md) — в параметре `message`,
- правила валидации из `Bitrix\Main\Validation\Rule` — в параметре `errorMessage`.

Класс реализует интерфейс [LocalizableMessageInterface](../localizable-message-interface/index.md) и встроенный интерфейс PHP `\Serializable`. Соседний класс [LocalizableMessagePlural](../localizable-message-plural/index.md) хранит фразу с формой множественного числа.

Создавайте объект, только когда сообщение понадобится. Если путь к файлу фразы не передали, конструктор определяет его по стеку вызовов, а это лишняя работа.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает фразу по коду из языкового файла | |
| [localize](localize.md) | Возвращает текст фразы на заданном языке | |
| [serialize](serialize.md) | Возвращает данные фразы строкой для интерфейса `\Serializable` | |
| [unserialize](unserialize.md) | Восстанавливает данные фразы из строки метода `serialize` | |

## Приведение к строке и сериализация {#magic}

Класс объявляет три магических метода PHP. Своих страниц у них нет.

| Метод | Когда вызывает PHP | Что делает |
| --- | --- | --- |
| `__toString` | Объект приводят к строке, например в `echo` или в `Error::getMessage` | Возвращает результат [localize](localize.md) на языке из конструктора. Если язык не передали — на текущем языке [Loc::getCurrentLang](../loc/get-current-lang.md) |
| `__serialize` | Объект передают в функцию `serialize` | Возвращает массив с ключами `code`, `replace`, `language` и `phraseSrcFile` |
| `__unserialize` | Строку передают в функцию `unserialize` | Записывает в объект значения тех же четырех ключей |

Если фразы нет ни на нужном языке, ни на языке по умолчанию, `localize` возвращает `null`. Тогда приведение объекта к строке завершается ошибкой `TypeError`. Проверяйте, что код фразы и путь к файлу верные.

Функции `serialize` и `unserialize` сохраняют объект вместе с путем к файлу фразы. После восстановления объект находит фразу так же, как исходный.

## Пример {#example}

**Пример.** Код создает фразу о минимальной длине строки, передает ее в ошибку и получает текст на двух языках:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Localization\LocalizableMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new LocalizableMessage(
    'MAIN_VALIDATION_LENGTH_INVALID_MIN_PLURAL_2',
    ['#MIN#' => 5],
    'en',
    $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/lib/Validation/Validator/LengthValidator.php'
);

$error = new Error($message);

echo $error->getMessage() . PHP_EOL;
echo $error->getLocalizableMessage()->localize('ru');
```

Код выведет:

```text
String length must be at least 5 characters.
Длина строки должна быть не меньше, чем 5 знаков
```

Метод `getMessage` привел объект к строке на языке из конструктора. Метод `localize` вернул текст на русском.

## Смотрите также

- [LocalizableMessageInterface](../localizable-message-interface/index.md)
- [Loc](../loc/index.md)
- [Error::getLocalizableMessage](../../error/get-localizable-message.md)
- [Локализация](../../../../advanced/localization.md)
