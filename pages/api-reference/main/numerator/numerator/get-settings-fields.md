---
title: Получить описание полей настроек Numerator::getSettingsFields
description: Статический метод Numerator::getSettingsFields возвращает описание полей настроек нумератора и генераторов для формы в интерфейсе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getSettingsFields` возвращает описание полей настроек для нумератора заданного типа — типы полей, подписи и значения по умолчанию. По нему строят форму настроек нумератора.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function getSettingsFields($numeratorType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorType\* | `string` | Задает тип нумератора. Метод вернет поля генераторов этого типа и генераторов, доступных всем типам |

## Возвращаемое значение

Метод возвращает массив с двумя ключами.

#|
|| Ключ | Описание ||
|| settingsFields<br>`array` | Поля настроек. Ключ — значение метода `getType()` нумератора или генератора, значение — список полей с ключами `settingName`, `type` и `title`. У части полей есть ключ `default` со значением по умолчанию или `values` с вариантами значения. Поля есть только у генераторов с настройками ||
|| settingsWords<br>`array` | Подписи служебных слов для интерфейса. Ключ — значение метода `getType()` генератора, значение — массив, где ключ — слово, значение — подпись ||
|#

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Зарегистрированный генератор не реализует статические методы `getAvailableForType` или `getTemplateWordsSettings` |

## Особенности

Значение по умолчанию для поля `name` содержит номер следующего нумератора этого типа, например `Нумератор 1` для типа без нумераторов.

## Примеры

**Пример.** Код выводит названия и подписи полей настроек нумератора типа `VENDOR_MODULE_DOC`:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = Numerator::getSettingsFields('VENDOR_MODULE_DOC');
foreach ($settings['settingsFields'] as $owner => $fields)
{
    foreach ($fields as $field)
    {
        echo $owner . ' ' . $field['settingName'] . ' — ' . $field['title'] . PHP_EOL;
    }
}
```

## Смотрите также

- [Numerator::getTemplateWordsForType](get-template-words-for-type.md)
- [SequentNumberGenerator::getSettingsFields](../generator/sequent-number-generator/get-settings-fields.md)
- [Получить описание полей настроек](../../../../advanced/numerator.md#settings-fields)
