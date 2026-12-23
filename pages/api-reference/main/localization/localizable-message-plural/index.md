---
title: LocalizableMessagePlural — фраза с формой множественного числа
description: Класс Bitrix\Main\Localization\LocalizableMessagePlural хранит код языковой фразы и число и возвращает текст в форме, которая согласуется с числом на нужном языке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Localization`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `LocalizableMessagePlural` откладывает перевод фразы с формой множественного числа до вывода. Объект хранит код фразы, число, замены и путь к файлу, которому принадлежит фраза. Метод [localize](localize.md) возвращает текст на любом языке в любой момент до конца запроса и выбирает форму по числу, например «1 знак», «2 знака», «5 знаков».

Метод [Loc::getMessagePlural](../loc/get-message-plural.md) возвращает такую фразу сразу на текущем языке. Объект `LocalizableMessagePlural` нужен, когда язык вывода еще неизвестен или текст требуется на нескольких языках.

Класс реализует интерфейс [LocalizableMessageInterface](../localizable-message-interface/index.md). Объект с этим интерфейсом принимает параметр `errorMessage` правил валидации из `Bitrix\Main\Validation\Rule` и параметр `message` конструктора [Error](../../error/index.md). Так сообщение об ошибке длины создает валидатор `Bitrix\Main\Validation\Validator\LengthValidator`.

Пара к этому классу — [LocalizableMessage](../localizable-message/index.md). Она хранит фразу без формы множественного числа.

Создавайте объект только тогда, когда сообщение понадобится. Если путь к файлу фразы не передали, конструктор определяет его по стеку вызовов, а это лишняя работа.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает фразу по коду из языкового файла и числу | |
| [localize](localize.md) | Возвращает текст фразы на заданном языке в форме для числа | |

## Приведение к строке {#magic}

PHP вызывает метод `__toString`, когда объект приводят к строке, например в `echo` или в `Error::getMessage`. Метод возвращает результат [localize](localize.md) на языке из конструктора. Если язык не передали, метод берет текущий язык методом [Loc::getCurrentLang](../loc/get-current-lang.md). Своей страницы у метода нет.

Если фразы нет, `localize` возвращает `null`, и приведение объекта к строке завершается ошибкой `TypeError`. Проверяйте, что код фразы, число и путь к файлу верные.

## Пример {#example}

**Пример.** Код создает фразу о минимальной длине строки для числа 5 и выводит ее на языке из конструктора и на английском языке:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessagePlural;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new LocalizableMessagePlural(
    'MAIN_VALIDATION_LENGTH_INVALID_MIN',
    5,
    ['#MIN#' => 5],
    'ru',
    $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/lib/Validation/Validator/LengthValidator.php'
);

echo $message . PHP_EOL;
echo $message->localize('en');
```

Код выведет:

```text
Длина строки должна быть не меньше, чем 5 знаков
String length must be at least 5 characters.
```

Приведение к строке вернуло текст на русском языке, потому что этот язык передан четвертым аргументом конструктора. Метод `localize` вернул текст на английском.

## Смотрите также

- [LocalizableMessage](../localizable-message/index.md)
- [LocalizableMessageInterface](../localizable-message-interface/index.md)
- [Loc::getMessagePlural](../loc/get-message-plural.md)
- [Локализация](../../../../advanced/localization.md)
