---
title: Создать фразу LocalizableMessagePlural::__construct
description: Конструктор LocalizableMessagePlural запоминает код фразы, число, замены, язык и путь к файлу фразы. Конструктор не загружает текст фразы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `LocalizableMessagePlural::__construct` создает фразу с формой множественного числа по коду из языкового файла. Конструктор только запоминает аргументы. Метод [localize](localize.md) загружает текст фразы и выбирает форму по числу при выводе.

Сигнатура метода в классе `Bitrix\Main\Localization\LocalizableMessagePlural`:

```php
public function __construct(
    protected string $code,
    protected int $value,
    protected ?array $replace = null,
    protected ?string $language = null,
    protected ?string $phraseSrcFile = null,
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает код фразы в языковом файле без окончания `_PLURAL_<номер формы>`, например `MAIN_VALIDATION_LENGTH_INVALID_MIN` |
| value\* | `int` | Задает число, по которому метод [localize](localize.md) выбирает форму. Число в текст фразы не подставляется, передайте его в `replace` |
| replace | `array` или `null` | Задает замены в тексте фразы. Ключ — метка в тексте, например `#MIN#`, значение — что подставить. По умолчанию — `null`, без замен |
| language | `string` или `null` | Задает код языка, на котором объект выводит текст при приведении к строке, например `en`. По умолчанию — `null`, текущий язык. На метод [localize](localize.md) параметр не влияет |
| phraseSrcFile | `string` или `null` | Задает путь к PHP-файлу, которому принадлежит фраза. Это файл кода, а не языковой файл. Класс [Loc](../loc/index.md) ищет языковой файл по этому пути. По умолчанию — `null`. Тогда фраза принадлежит файлу, в котором создали объект |

## Особенности

- Если путь к файлу фразы не передали, конструктор берет файл из стека вызовов — тот, в котором написан `new LocalizableMessagePlural(...)`. Поэтому объект создают в файле, рядом с которым лежат языковые файлы фразы. Иначе фраза не находится и [localize](localize.md) возвращает `null`.
- Конструктор не проверяет, есть ли такая фраза. Ошибку в коде или пути видно только при выводе — метод [localize](localize.md) вернет `null`.
- Создавать объект стоит только тогда, когда сообщение действительно понадобится. Об этом предупреждает докблок класса — лишние объекты дают нагрузку в конструкторе.

## Примеры

**Пример.** Код создает две фразы из языкового файла валидатора длины для разных чисел. Код передает путь к файлу в параметре `phraseSrcFile`, потому что фраза принадлежит не файлу примера:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessagePlural;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$phraseFile = $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/lib/Validation/Validator/LengthValidator.php';

$two = new LocalizableMessagePlural('MAIN_VALIDATION_LENGTH_INVALID_MIN', 2, ['#MIN#' => 2], 'ru', $phraseFile);
$five = new LocalizableMessagePlural('MAIN_VALIDATION_LENGTH_INVALID_MIN', 5, ['#MIN#' => 5], 'ru', $phraseFile);

echo $two . PHP_EOL;
echo $five;
```

Код выведет:

```text
Длина строки должна быть не меньше, чем 2 знака
Длина строки должна быть не меньше, чем 5 знаков
```

## Смотрите также

- [LocalizableMessagePlural::localize](localize.md)
- [Loc::getMessagePlural](../loc/get-message-plural.md)
- [LocalizableMessage::__construct](../localizable-message/construct.md)
