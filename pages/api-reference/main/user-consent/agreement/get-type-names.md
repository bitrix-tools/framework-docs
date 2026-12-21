---
title: Получить названия типов соглашения Agreement::getTypeNames
description: Метод Agreement::getTypeNames возвращает названия типов соглашения на языке установки — «Собственное» и «Стандартное».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает названия типов соглашения, переведенные на язык установки. Список нужен для выбора типа в форме соглашения.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public static function getTypeNames()
```

## Возвращаемое значение

Метод возвращает массив названий по кодам типов:

#|
|| Ключ | Описание ||
|| `C` | Название собственного соглашения: фраза `MAIN_USER_CONSENT_AGREEMENT_TYPE_N` из языковых файлов модуля ||
|| `S` | Название стандартного соглашения: фраза `MAIN_USER_CONSENT_AGREEMENT_TYPE_S` из языковых файлов модуля ||
|#

## Особенности

Названия берутся из языковых файлов модуля `main`, поэтому зависят от языка установки и от перевода. Порядок ключей в массиве фиксирован: сначала собственный тип, затем стандартный.

## Примеры

**Пример.** Код выводит названия типов соглашения:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Agreement::getTypeNames() as $code => $name)
{
    echo $code, ' — ', $name, "\n";
}
```

Код выведет названия типов на языке установки. Например:

```text
C — Собственное
S — Стандартное
```

## Смотрите также

- [Agreement::getActiveList](get-active-list.md)
- [Типы соглашения](index.md#agreement-type)
