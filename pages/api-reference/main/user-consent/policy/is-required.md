---
title: Проверить, обязательно ли согласие для языка Policy::isRequired
description: Метод Policy::isRequired возвращает true, если для языка обязательно согласие на обработку персональных данных, и false для остальных языков.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, обязательно ли для языка согласие на обработку персональных данных.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Policy`:

```php
public static function isRequired($languageId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| languageId\* | `string` | Код языка, например `ru` |

## Возвращаемое значение

Метод возвращает `true`, если язык входит в список обязательных, и `false` для остальных значений. Обязательны языки `ru`, `by` и `ua`.

## Особенности

Метод сравнивает код языка целиком и с учетом регистра. Записи `RU`, `ru_RU` и `ru-RU` в список не входят, и метод возвращает для них `false`. Передавайте код языка в том виде, в каком он хранится в поле `LANGUAGE_ID` соглашения.

Список обязательных языков задан в защищенном статическом свойстве класса. Изменить его снаружи нельзя.

## Примеры

**Пример.** Код проверяет обязательность согласия для пяти значений кода языка:

```php
<?php
use Bitrix\Main\UserConsent\Policy;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['ru', 'en', 'by', 'de', 'RU'] as $languageId)
{
    echo $languageId, ': ', var_export(Policy::isRequired($languageId), true), "\n";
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

- [Policy::hasText](has-text.md)
- [Policy::installDefault](install-default.md)
- [Agreement::isActive](../agreement/is-active.md)
