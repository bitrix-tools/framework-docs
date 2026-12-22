---
title: Проверить, есть ли стандартный текст соглашения Policy::hasText
description: 'Метод Policy::hasText проверяет, входит ли язык в список языков со стандартным текстом соглашения: ru, ua и by.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, есть ли для языка стандартный текст соглашения. Такой текст хранится в языковых файлах модуля.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Policy`:

```php
public static function hasText($languageId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| languageId\* | `string` | Код языка, например `ru` |

## Возвращаемое значение

Метод возвращает `true` для языков `ru`, `ua` и `by` и `false` для остальных значений.

## Особенности

Метод сравнивает код языка целиком и с учетом регистра. Записи `RU`, `ru_RU` и `ru-RU` в список не входят, и метод возвращает для них `false`.

Список языков со стандартным текстом задан в защищенном статическом свойстве класса. Изменить его снаружи нельзя. Языковые файлы метод не проверяет: для `kz` в модуле есть стандартный текст, но метод вернет `false`.

## Примеры

**Пример.** Код проверяет наличие стандартного текста для пяти значений кода языка:

```php
<?php
use Bitrix\Main\UserConsent\Policy;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['ru', 'en', 'by', 'de', 'RU'] as $languageId)
{
    echo $languageId, ': ', var_export(Policy::hasText($languageId), true), "\n";
}
```

Код выведет:

```text
ru: true
en: false
by: true
de: false
RU: false
```

## Смотрите также

- [Policy::isRequired](is-required.md)
- [Agreement::getText](../agreement/get-text.md)
