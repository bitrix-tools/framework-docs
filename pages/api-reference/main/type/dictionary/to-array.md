---
title: Преобразовать в массив Dictionary::toArray
description: Метод Dictionary::toArray возвращает значения словаря в виде массива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::toArray` возвращает значения словаря в виде массива. Массив нужен там, где функции PHP не принимают объект, например в `array_keys` или `array_filter`.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив значений с исходными ключами. Для пустого словаря — пустой массив.

Наследники переопределяют метод. Например, [HttpCookies](../../web/http-cookies/index.md) возвращает массив «имя cookie — значение» вместо объектов cookie.

## Примеры

**Пример.** Код получает параметры POST массивом и выбирает из них непустые. Код создает объект запроса сам, чтобы результат не зависел от адреса страницы:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server($_SERVER), [], ['unit' => 'kg', 'note' => ''], [], []);

$post = $request->getPostList()->toArray();

print_r(array_filter($post));
```

Код выведет массив `Array ( [unit] => kg )`.

## Смотрите также

- [Dictionary::getValues](get-values.md)
- [HttpRequest::getPostList](../../http-request/get-post-list.md)
