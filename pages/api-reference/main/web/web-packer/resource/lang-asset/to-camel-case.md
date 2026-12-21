---
title: Перевести коды фраз в camelCase LangAsset::toCamelCase
description: Статический метод LangAsset::toCamelCase переводит коды языковых фраз из верхнего регистра с подчеркиваниями в camelCase.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `LangAsset::toCamelCase` переписывает коды фраз в camelCase: `DEMO_ORDER_TITLE` превращается в `demoOrderTitle`. Значения фраз не меняются.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\LangAsset`:

```php
public static function toCamelCase(array $messages)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| messages\* | `array` | Массив фраз `[код => фраза]` одного языка |

## Возвращаемое значение

Новый массив фраз с переписанными кодами. Порядок ключей остается таким же, как во входном массиве.

## Особенности

- Код приводится к нижнему регистру, подчеркивания заменяются пробелами, каждое слово получает прописную букву, первая буква становится строчной. Другой разделитель, кроме `_`, не поддерживается.
- Код, который уже записан в camelCase, тоже приводится к нижнему регистру: `demoTitle` становится `demotitle`.
- Из-за этого коды могут совпасть: если в массиве есть и `DEMO_TITLE`, и `demoTitle`, в результате останется один ключ `demotitle` со значением последней фразы.
- Метод работает с одним языком: массив вида `[язык => фразы]` он разберет как фразы с кодами-языками. Массив по языкам разбирает сборка.
- Сборка вызывает метод, если профиль модуля включает camelCase: [Profile::useLangCamelCase](../profile/use-lang-camel-case.md).

## Примеры

**Пример.** Код переводит коды двух фраз и показывает, что происходит при совпадении кодов:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$messages = [
    'DEMO_ORDER_TITLE' => 'Заказ №42',
    'DEMO_ORDER_STATUS' => 'Принят',
];

$result = LangAsset::toCamelCase($messages);
echo implode(', ', array_keys($result)) . PHP_EOL;
echo $result['demoOrderTitle'] . PHP_EOL;

$collision = LangAsset::toCamelCase(['DEMO_TITLE' => 'Первый', 'demoTitle' => 'Второй']);
echo json_encode($collision, JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
demoOrderTitle, demoOrderStatus
Заказ №42
{"demotitle":"Второй"}
```

## Смотрите также

- [LangAsset::deletePrefixes](delete-prefixes.md)
- [Profile::useLangCamelCase](../profile/use-lang-camel-case.md)
