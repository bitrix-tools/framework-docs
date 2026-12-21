---
title: Проверить, что соглашение активно Agreement::isActive
description: Метод Agreement::isActive проверяет признак активности ACTIVE в данных соглашения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, что соглашение активно. Неактивное соглашение не выводят посетителю и не записывают по нему согласие.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function isActive()
```

## Возвращаемое значение

Метод возвращает `true`, если в данных стоит `ACTIVE = Y`, и `false` для остальных значений.

## Особенности

Метод сравнивает значение с константой `ACTIVE`, а не с константой `NOT_ACTIVE`: любое значение, кроме `Y`, метод считает неактивным соглашением.

У незагруженного объекта в данных по умолчанию стоит `ACTIVE = Y`, поэтому метод возвращает `true`, хотя [isExist](is-exist.md) для такого объекта возвращает `false`.

Компонент `bitrix:main.userconsent.request` проверяет существование и активность вместе: если хотя бы одна проверка не прошла, запрос согласия не выводится.

## Примеры

**Пример.** Код проверяет активность соглашения с разными значениями признака:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
echo 'по умолчанию: ', var_export($agreement->isActive(), true), "\n";

$agreement->setData(['ACTIVE' => 'N']);
echo 'после NOT_ACTIVE: ', var_export($agreement->isActive(), true), "\n";
```

Код выведет:

```text
по умолчанию: true
после NOT_ACTIVE: false
```

## Смотрите также

- [Agreement::isExist](is-exist.md)
- [Agreement::getActiveList](get-active-list.md)
