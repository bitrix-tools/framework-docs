---
title: Получить значения аргументов списком Binder::getArgs
description: Метод Binder::getArgs подбирает аргументы функции, если еще не подобрал, и возвращает их значения списком в порядке объявления.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getArgs` возвращает значения аргументов функции или метода списком — в порядке, в котором аргументы объявлены. Такой список можно передать в `call_user_func_array`. Если `Binder` еще не подобрал аргументы, метод сначала подбирает их. Подробнее о подборе — в разделе [Как Binder подбирает значение аргумента](index.md#binding).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
final public function getArgs()
```

## Возвращаемое значение

Метод возвращает массив значений с ключами — номерами от нуля. Аргумент, для которого нет значения в источниках, получает значение по умолчанию.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Engine\AutoWire\BinderArgumentException` | Аргумент не удалось подобрать. Причины — в разделе [Исключения подбора](index.md#binding-exceptions) |
| `\ReflectionException` | Класс из типа аргумента не существует |
| `\Error` | Тип аргумента — перечисление или абстрактный класс, и значение не удалось подобрать. Подробнее — в разделе [Исключения подбора](index.md#binding-exceptions) |

## Особенности

- `Binder` подбирает аргументы один раз и запоминает результат. Методы [invoke](invoke.md), `getArgs` и [getMethodParams](get-method-params.md) используют одни и те же значения.
- Источники и правила, которые изменили после подбора, на значения не влияют. Чтобы подобрать значения заново, создайте новый объект `Binder`.
- После вызова метода [setMethodParams](set-method-params.md) `getArgs` возвращает значения из этого вызова без ключей.

## Примеры

**Пример.** Код подбирает аргументы, меняет источники и выводит значения еще раз:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder =
    Binder::buildForFunction(
        static function (int $id, string $mode = 'short'): string
        {
            return $id . ' ' . $mode;
        }
    )
        ->setSourcesParametersToMap([['id' => 5]])
;

echo implode(', ', $binder->getArgs()) . PHP_EOL;

$binder->setSourcesParametersToMap([['id' => 7, 'mode' => 'full']]);

echo implode(', ', $binder->getArgs());
```

Код выведет:

```text
5, short
5, short
```

Второй вызов вернул прежние значения, потому что `Binder` подобрал аргументы при первом вызове.

## Смотрите также

- [Binder::getMethodParams](get-method-params.md)
- [Binder::invoke](invoke.md)
