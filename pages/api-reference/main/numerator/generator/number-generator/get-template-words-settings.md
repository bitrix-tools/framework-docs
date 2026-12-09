---
title: Получить подписи служебных слов NumberGenerator::getTemplateWordsSettings
description: Статический метод NumberGenerator::getTemplateWordsSettings возвращает подписи служебных слов генератора для формы настроек нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumberGenerator::getTemplateWordsSettings` возвращает подписи служебных слов генератора. Подписи попадают в ключ `settingsWords` результата [Numerator::getSettingsFields](../../numerator/get-settings-fields.md), по ним форма настроек показывает кнопки для вставки слов в шаблон.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\NumberGenerator`:

```php
public static function getTemplateWordsSettings()
```

## Возвращаемое значение

Метод возвращает массив. Ключ — служебное слово, значение — подпись, например `['{PREFIX}' => 'Префикс']`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Метод вызван у класса, который его не реализует. В базовом классе метод всегда выбрасывает исключение |

## Примеры

**Пример.** Код выводит служебные слова генератора `SequentNumberGenerator` и их подписи:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (SequentNumberGenerator::getTemplateWordsSettings() as $word => $title)
{
    echo $word . ' — ' . $title . PHP_EOL;
}
```

На сайте с русским языком код выведет `{NUMBER} — Последовательный номер`.

## Смотрите также

- [NumberGenerator::getTemplateWordsForParse](get-template-words-for-parse.md)
- [Numerator::getSettingsFields](../../numerator/get-settings-fields.md)
