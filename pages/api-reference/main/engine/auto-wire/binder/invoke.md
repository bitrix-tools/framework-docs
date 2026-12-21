---
title: Вызвать функцию с подобранными аргументами Binder::invoke
description: Метод Binder::invoke подбирает аргументы функции или метода, если еще не подобрал, вызывает функцию и возвращает ее результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::invoke` вызывает функцию или метод с подобранными аргументами и возвращает результат. Если `Binder` еще не подобрал аргументы, метод сначала подбирает их. Подробнее о подборе — в разделе [Как Binder подбирает значение аргумента](index.md#binding).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
final public function invoke()
```

## Возвращаемое значение

Метод возвращает то, что вернула функция или метод.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Engine\AutoWire\BinderArgumentException` | Аргумент не удалось подобрать. Причины — в разделе [Исключения подбора](index.md#binding-exceptions) |
| `\ReflectionException` | Класс из типа аргумента не существует |
| `\Error` | Тип аргумента — перечисление или абстрактный класс, и значение не удалось подобрать. Подробнее — в разделе [Исключения подбора](index.md#binding-exceptions) |
| `\TypeError` | Значение из метода [setMethodParams](set-method-params.md) не подходит под тип аргумента. Так же бывает, если объект создали методом [buildForMethod](build-for-method.md) с именем класса вместо объекта |
| `\ArgumentCountError` | Код передал в метод [setMethodParams](set-method-params.md) меньше значений, чем у функции обязательных аргументов |

Метод не перехватывает исключения, которые выбрасывает сама функция.

## Особенности

- `Binder` подбирает аргументы один раз. Повторный вызов `invoke` вызывает функцию еще раз с теми же значениями.
- Чтобы вызвать функцию со своими значениями, задайте их методом [setMethodParams](set-method-params.md) до вызова.
- Метод финальный — наследник не может его переопределить.

## Примеры

**Пример.** Код вызывает функцию дважды и обрабатывает ошибку подбора для пустых источников:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;
use Bitrix\Main\Engine\AutoWire\BinderArgumentException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$counter = 0;
$demoFunction = static function (string $name) use (&$counter): string
{
    $counter++;

    return $name . $counter;
};

$binder =
    Binder::buildForFunction($demoFunction)
        ->setSourcesParametersToMap([['name' => 'call']])
;

echo $binder->invoke() . ' ' . $binder->invoke() . PHP_EOL;

try
{
    Binder::buildForFunction($demoFunction)
        ->setSourcesParametersToMap([])
        ->invoke()
    ;
}
catch (BinderArgumentException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
call1 call2
Could not find value for parameter {name}
```

## Смотрите также

- [Binder::getArgs](get-args.md)
- [Binder::setMethodParams](set-method-params.md)
- [Action::runWithSourceParametersList](../../action/run-with-source-parameters-list.md)
