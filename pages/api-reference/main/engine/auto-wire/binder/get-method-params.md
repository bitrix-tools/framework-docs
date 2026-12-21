---
title: Получить значения аргументов с именами Binder::getMethodParams
description: Метод Binder::getMethodParams подбирает аргументы функции, если еще не подобрал, и возвращает массив, где ключи — имена аргументов, а значения — подобранные значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getMethodParams` возвращает значения аргументов функции или метода с ключами — именами аргументов. Если `Binder` еще не подобрал аргументы, метод сначала подбирает их. Подробнее о подборе — в разделе [Как Binder подбирает значение аргумента](index.md#binding).

Метод [Action::getArguments](../../action/get-arguments.md) получает аргументы действия через `getMethodParams`.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
final public function getMethodParams()
```

## Возвращаемое значение

Метод возвращает массив вида `имя аргумента => значение` в порядке объявления аргументов. Аргумент, для которого нет значения в источниках, получает значение по умолчанию.

Если значения задали методом [setMethodParams](set-method-params.md), метод возвращает массив из этого вызова как есть, с теми ключами, которые в нем были.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Engine\AutoWire\BinderArgumentException` | Аргумент не удалось подобрать. Причины — в разделе [Исключения подбора](index.md#binding-exceptions) |
| `\ReflectionException` | Класс из типа аргумента не существует |
| `\Error` | Тип аргумента — перечисление или абстрактный класс, и значение не удалось подобрать. Подробнее — в разделе [Исключения подбора](index.md#binding-exceptions) |

## Особенности

Объект `Binder` подбирает аргументы один раз и запоминает результат. Источники и правила, которые изменили после подбора, на значения не влияют.

## Примеры

**Пример.** Код выводит значения аргументов с именами:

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
        ->setSourcesParametersToMap([['id' => '5']])
;

var_dump($binder->getMethodParams());
```

Код выведет:

```text
array(2) {
  ["id"]=>
  string(1) "5"
  ["mode"]=>
  string(5) "short"
}
```

Значение `id` осталось строкой. Объект `Binder` проверяет тип, но не приводит значение. PHP приводит строку к числу только при вызове функции.

## Смотрите также

- [Binder::getArgs](get-args.md)
- [Binder::setMethodParams](set-method-params.md)
- [Action::getArguments](../../action/get-arguments.md)
