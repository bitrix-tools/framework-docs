---
title: Создать фразу LocalizableMessage::__construct
description: Конструктор LocalizableMessage запоминает код фразы, замены, язык и путь к файлу фразы. Конструктор не загружает текст фразы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `LocalizableMessage::__construct` создает фразу по коду из языкового файла. Конструктор только запоминает аргументы. Метод [localize](localize.md) загружает текст фразы при выводе.

Сигнатура метода в классе `Bitrix\Main\Localization\LocalizableMessage`:

```php
public function __construct(
    protected string $code,
    protected ?array $replace = null,
    protected ?string $language = null,
    protected ?string $phraseSrcFile = null,
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает код фразы в языковом файле, например `MAIN_VALIDATION_LENGTH_INVALID_MIN_PLURAL_2` |
| replace | `array` или `null` | Задает замены в тексте фразы. Ключ — метка в тексте, например `#MIN#`, значение — что подставить. По умолчанию — `null`, без замен |
| language | `string` или `null` | Задает код языка, на котором объект выводит текст при приведении к строке, например `en`. По умолчанию — `null`, текущий язык. На метод [localize](localize.md) параметр не влияет |
| phraseSrcFile | `string` или `null` | Задает путь к PHP-файлу, которому принадлежит фраза. Это файл кода, а не языковой файл. Класс [Loc](../loc/index.md) ищет языковой файл по этому пути. По умолчанию — `null`. Тогда фраза принадлежит файлу, в котором создали объект |

## Особенности

- Если путь к файлу фразы не передали, конструктор берет файл из стека вызовов — тот, в котором написан `new LocalizableMessage(...)`. Если наследник создает объект в своем конструкторе, файлом фразы окажется файл наследника.
- Конструктор не проверяет, есть ли такая фраза. Ошибку в коде или пути видно только при выводе — метод [localize](localize.md) вернет `null`.

## Примеры

**Пример.** Код создает фразу из языкового файла валидатора длины. Код передает путь к файлу в параметре `phraseSrcFile`, потому что фраза принадлежит не файлу примера:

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

echo $message;
```

Код выведет `String length must be at least 5 characters.`.

## Смотрите также

- [LocalizableMessage::localize](localize.md)
- [Loc::getMessage](../loc/get-message.md)
- [Error](../../error/index.md)
