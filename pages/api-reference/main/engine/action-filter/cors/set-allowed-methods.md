---
title: Задать разрешенные методы Cors::setAllowedMethods
description: Метод Cors::setAllowedMethods задает список HTTP-методов, который фильтр CORS отправляет в заголовке ответа Access-Control-Allow-Methods.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cors::setAllowedMethods` задает HTTP-методы, которые фильтр отправляет в заголовке ответа `Access-Control-Allow-Methods`. По этому заголовку браузер решает, можно ли отправить со страницы другого сайта запрос с таким методом.

Сигнатура метода в классе `Bitrix\Main\Engine\ActionFilter\Cors`:

```php
public function setAllowedMethods(array $methods): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| methods\* | `array` | Задает список методов, например `['GET', 'POST']` |

## Возвращаемое значение

Метод возвращает объект фильтра, поэтому вызов можно продолжить цепочкой.

## Особенности

- Повторный вызов заменяет список, а не дополняет его.
- Фильтр соединяет методы запятой без пробелов — `GET,POST`. Фильтр не проверяет значения и не меняет их регистр.
- Если массив пустой, фильтр не добавляет заголовок `Access-Control-Allow-Methods`.
- Фильтр добавляет заголовок, только если знает сайт-источник и в ответе еще нет заголовка с этим именем. Подробнее — в разделе [Как фильтр добавляет заголовки](index.md#headers).
- Метод не ограничивает методы запроса и не останавливает действие. Чтобы контроллер не выполнял действие с другим методом, подключите фильтр [HttpMethod](../http-method/index.md).

## Примеры

**Пример.** Действие `upload` принимает запрос `POST` со страницы сайта `https://example.com`. Фильтр `Cors` отправляет браузеру список методов `POST` и `OPTIONS`. Код задает фильтры, выполняет действие методом `GET` и читает заголовок ответа текущего контекста:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Engine\ActionFilter\Cors;
use Bitrix\Main\Engine\ActionFilter\HttpMethod;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        $cors =
            (new Cors('https://example.com'))
                ->setAllowedMethods([HttpMethod::METHOD_POST, HttpMethod::METHOD_OPTIONS])
        ;

        return [
            'upload' => [
                '+prefilters' => [$cors],
            ],
        ];
    }

    public function uploadAction()
    {
        return ['uploaded' => true];
    }
}

$controller = new DemoUnitController();
$controller->run('upload', []);

echo Context::getCurrent()->getResponse()->getHeaders()->get('Access-Control-Allow-Methods');
```

Код выведет `POST,OPTIONS`.

Ключ `+prefilters` сохраняет фильтры по умолчанию, поэтому без аутентификации контроллер не выполняет действие. Фильтр `Cors` все равно добавляет заголовок.

## Смотрите также

- [Cors::setAllowedHeaders](set-allowed-headers.md)
- [HttpMethod](../http-method/index.md)
