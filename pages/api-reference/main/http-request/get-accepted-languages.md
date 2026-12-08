---
title: Получить языки из заголовка Accept-Language HttpRequest::getAcceptedLanguages
description: Метод HttpRequest::getAcceptedLanguages возвращает массив кодов языков из заголовка Accept-Language без весов q.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getAcceptedLanguages` возвращает коды языков из заголовка `Accept-Language`, который передает браузер. По заголовку можно выбрать язык страницы для нового посетителя.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getAcceptedLanguages()
```

## Возвращаемое значение

Метод возвращает массив строк в порядке из заголовка. Метод делит заголовок по запятым и отбрасывает у каждой части все после `;`, то есть вес `q`. Для заголовка `ru-RU,ru;q=0.9,en;q=0.8` метод вернет `['ru-RU', 'ru', 'en']`.

## Особенности

Метод не учитывает вес `q`. Пробелы после запятых остаются. Для заголовка `ru, en;q=0.8` второй элемент — `' en'` с пробелом в начале. Перед сравнением обрезайте пробелы функцией `trim`.

Если заголовка нет, метод возвращает массив с одной пустой строкой `['']`, а не пустой массив.

Первый вызов разбирает заголовок, следующие возвращают сохраненный результат.

## Примеры

**Пример.** Код создает запрос с заголовком `Accept-Language` и выбирает первый поддерживаемый язык:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['HTTP_ACCEPT_LANGUAGE' => 'de-DE, en;q=0.8, ru;q=0.5']),
    [],
    [],
    [],
    []
);

$supported = ['en', 'ru'];
$languageId = 'en';

foreach ($request->getAcceptedLanguages() as $language)
{
    $code = strtolower(substr(trim($language), 0, 2));
    if (in_array($code, $supported, true))
    {
        $languageId = $code;
        break;
    }
}

echo json_encode($request->getAcceptedLanguages()) . ' ' . $languageId;
```

Код выведет `["de-DE"," en"," ru"] en`.

## Смотрите также

- [HttpRequest::getHeader](get-header.md)
- [Context::getLanguage](../context/get-language.md)
