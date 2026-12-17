---
title: Задать разрешенные заголовки запроса Cors::setAllowedHeaders
description: Метод Cors::setAllowedHeaders задает список заголовков запроса, который фильтр CORS отправляет в заголовке ответа Access-Control-Allow-Headers.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cors::setAllowedHeaders` задает заголовки запроса, которые фильтр отправляет в заголовке ответа `Access-Control-Allow-Headers`. По этому заголовку браузер решает, можно ли отправить со страницы другого сайта запрос со своими заголовками, например `Content-Type` или `X-Requested-With`.

Сигнатура метода в классе `Bitrix\Main\Engine\ActionFilter\Cors`:

```php
public function setAllowedHeaders(array $headers): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| headers\* | `array` | Задает список имен заголовков, например `['Content-Type', 'X-Requested-With']` |

## Возвращаемое значение

Метод возвращает объект фильтра, поэтому вызов можно продолжить цепочкой.

## Особенности

- Повторный вызов заменяет список, а не дополняет его.
- Фильтр соединяет имена запятой без пробелов — `Content-Type,X-Requested-With`. Фильтр не проверяет значения.
- Если массив пустой, фильтр не добавляет заголовок `Access-Control-Allow-Headers`.
- Фильтр добавляет заголовок, только если знает сайт-источник и в ответе еще нет заголовка с этим именем. Подробнее — в разделе [Как фильтр добавляет заголовки](index.md#headers).

## Примеры

**Пример.** Действие `upload` принимает запрос с заголовками `Content-Type` и `X-Requested-With` со страницы сайта `https://example.com`. Код задает фильтры, выполняет действие и читает заголовки ответа текущего контекста:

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
            (new Cors('https://example.com', true))
                ->setAllowedMethods([HttpMethod::METHOD_POST])
                ->setAllowedHeaders(['Content-Type', 'X-Requested-With'])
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

$headers = Context::getCurrent()->getResponse()->getHeaders();
foreach (['Origin', 'Credentials', 'Methods', 'Headers'] as $name)
{
    echo 'Access-Control-Allow-' . $name . ': ' . $headers->get('Access-Control-Allow-' . $name) . PHP_EOL;
}
```

Код выведет:

```text
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Content-Type,X-Requested-With
```

Ключ `+prefilters` сохраняет фильтры по умолчанию, поэтому без аутентификации контроллер не выполняет действие. Фильтр `Cors` все равно добавляет заголовки.

## Смотрите также

- [Cors::setAllowedMethods](set-allowed-methods.md)
- [Cors](index.md)
