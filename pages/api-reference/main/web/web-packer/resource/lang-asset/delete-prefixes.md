---
title: Убрать префиксы из кодов фраз LangAsset::deletePrefixes
description: Статический метод LangAsset::deletePrefixes убирает заданные префиксы из кодов языковых фраз с учетом регистра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `LangAsset::deletePrefixes` убирает префиксы из кодов фраз: `DEMO_ORDER_TITLE` с префиксом `DEMO_` превращается в `ORDER_TITLE`. Значения фраз не меняются.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\LangAsset`:

```php
public static function deletePrefixes(array $messages, array $prefixes)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| messages\* | `array` | Массив фраз `[код => фраза]` одного языка |
| prefixes\* | `array` | Префиксы кодов, которые нужно убрать |

## Возвращаемое значение

Новый массив фраз. Коды без подходящего префикса остаются как были.

## Особенности

- Регистр учитывается: префикс `demo_` коды `DEMO_ORDER_TITLE` не меняет.
- Из кода убирается одно совпадение: если подходят два префикса, второй применяется к уже укороченному коду и обычно не совпадает. Для `['DEMO_', 'DEMO_ORDER_']` результат тот же, что для `['DEMO_']`.
- Префикс убирается только в начале кода: вхождения внутри кода остаются.
- Если после удаления коды двух фраз совпадут, в массиве останется одно значение — последнее.
- Сборка вызывает метод с префиксами из профиля модуля: [Profile::deleteLangPrefixes](../profile/delete-lang-prefixes.md).

## Примеры

**Пример.** Код убирает префикс с учетом регистра и проверяет два подходящих префикса:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$messages = [
    'DEMO_ORDER_TITLE' => 'Заказ №42',
    'DEMO_ORDER_STATUS' => 'Принят',
];

echo implode(', ', array_keys(LangAsset::deletePrefixes($messages, ['DEMO_']))) . PHP_EOL;
echo implode(', ', array_keys(LangAsset::deletePrefixes($messages, ['demo_']))) . PHP_EOL;
echo implode(', ', array_keys(LangAsset::deletePrefixes($messages, ['DEMO_', 'DEMO_ORDER_']))) . PHP_EOL;
```

Код выведет:

```text
ORDER_TITLE, ORDER_STATUS
DEMO_ORDER_TITLE, DEMO_ORDER_STATUS
ORDER_TITLE, ORDER_STATUS
```

## Смотрите также

- [LangAsset::toCamelCase](to-camel-case.md)
- [Profile::deleteLangPrefixes](../profile/delete-lang-prefixes.md)
