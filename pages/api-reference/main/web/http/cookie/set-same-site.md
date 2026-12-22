---
title: Задать режим SameSite Cookie::setSameSite
description: Метод Cookie::setSameSite записывает режим SameSite и не проверяет значение. Передавайте константы SAME_SITE_NONE, SAME_SITE_LAX или SAME_SITE_STRICT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setSameSite` записывает режим `SameSite`, который ограничивает отправку cookie на запросы с других сайтов.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setSameSite(?string $sameSite): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sameSite\* | `string` \| `null` | Режим `SameSite`. Передавайте константы `Cookie::SAME_SITE_NONE`, `Cookie::SAME_SITE_LAX` или `Cookie::SAME_SITE_STRICT`. `null` — атрибут не задан, режим выбирает браузер |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Метод не проверяет значение и принимает любую строку. Опечатка попадет в заголовок ответа как есть, и браузер не распознает режим. Передавайте константы класса.
- Режим не задан, пока его не запишет этот метод. Метод [getSameSite](get-same-site.md) тогда возвращает `null`, и атрибут в заголовок не попадает.

## Примеры

**Пример.** Код задает строгий режим и выводит значение:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
$cookie->setSameSite(Cookie::SAME_SITE_STRICT);

echo $cookie->getSameSite();
```

Код выведет `Strict`.

## Смотрите также

- [Cookie::getSameSite](get-same-site.md)
