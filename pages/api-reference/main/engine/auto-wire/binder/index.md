---
title: Binder — подбор аргументов функции и метода
description: 'Класс Bitrix\Main\Engine\AutoWire\Binder подбирает значения аргументов функции или метода из источников параметров и правил автоподстановки и вызывает функцию с этими значениями. Ядро так вызывает действия контроллеров и функции-обработчики маршрутов.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\AutoWire`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Binder` подбирает значения аргументов функции или метода по их именам и типам и вызывает функцию с этими значениями. На нем работает автоподстановка в контроллерах. Действие контроллера получает параметры запроса и объекты через наследника `Binder` — класс `ControllerBinder`. Ядро вызывает через `Binder` и функцию-обработчик маршрута.

Напрямую класс нужен в двух случаях:

- зарегистрировать правило автоподстановки для всех контроллеров методом [registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md),
- вызвать свою функцию или метод с аргументами из массива параметров, например в обработчике, который получает данные запроса.

Правила автоподстановки для одного контроллера задавайте в методе [getAutoWiredParameters](../../controller/get-auto-wired-parameters.md) контроллера, а не глобально. Подробнее — в разделе [Автоваринг](../../../../../framework/controllers.md#autowiring) статьи о контроллерах.

Статические методы [buildForFunction](build-for-function.md) и [buildForMethod](build-for-method.md) создают объект. Они вызывают конструктор и возвращают объект того класса, у которого их вызвали. Поэтому метод `ControllerBinder::buildForMethod` создает объект `ControllerBinder`.

## Методы класса {#methods}

### Создание объекта

| Метод | Описание | С версии |
| --- | --- | --- |
| [buildForFunction](build-for-function.md) | Создает объект для функции | |
| [buildForMethod](build-for-method.md) | Создает объект для метода объекта | |

### Вызов и аргументы

| Метод | Описание | С версии |
| --- | --- | --- |
| [invoke](invoke.md) | Вызывает функцию или метод с подобранными аргументами | |
| [getArgs](get-args.md) | Возвращает значения аргументов списком | |
| [getMethodParams](get-method-params.md) | Возвращает значения аргументов с ключами — именами аргументов | |
| [setMethodParams](set-method-params.md) | Задает значения аргументов вместо подобранных | |

### Источники параметров

| Метод | Описание | С версии |
| --- | --- | --- |
| [setSourcesParametersToMap](set-sources-parameters-to-map.md) | Задает список источников параметров | |
| [getSourcesParametersToMap](get-sources-parameters-to-map.md) | Возвращает список источников параметров | |
| [appendSourcesParametersToMap](append-sources-parameters-to-map.md) | Добавляет источник в конец списка | |

### Правила автоподстановки

| Метод | Описание | С версии |
| --- | --- | --- |
| [setAutoWiredParameters](set-auto-wired-parameters.md) | Задает правила объекта | |
| [appendAutoWiredParameter](append-auto-wired-parameter.md) | Добавляет правило объекта | |
| [getAutoWiredParameters](get-auto-wired-parameters.md) | Возвращает правила объекта | |
| [registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md) | Регистрирует правило для всех объектов `Binder` | |
| [unRegisterGlobalAutoWiredParameter](un-register-global-auto-wired-parameter.md) | Удаляет глобальное правило | |

### Свойства объекта

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInstance](get-instance.md) | Возвращает объект, метод которого вызывает `Binder` | |
| [getMethod](get-method.md) | Возвращает имя метода или функцию | |
| [getConfiguration](get-configuration.md) | Возвращает массив настроек | |
| [setConfiguration](set-configuration.md) | Задает массив настроек | |

## Константы класса {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `STATUS_FOUND` | `true` | Значение есть в источниках параметров |
| `STATUS_NOT_FOUND` | `false` | Значения нет ни в одном источнике |

Метод [Parameter::captureData](../parameter/capture-data.md) тоже отмечает этими константами результат поиска.

## Как Binder подбирает значение аргумента {#binding}

Объект `Binder` подбирает значения при первом вызове [invoke](invoke.md), [getArgs](get-args.md) или [getMethodParams](get-method-params.md) и запоминает их. Объект обрабатывает аргументы в порядке объявления.

**Источники параметров** — список массивов или объектов `ArrayAccess`, который задает метод [setSourcesParametersToMap](set-sources-parameters-to-map.md). Объект `Binder` просматривает источники по порядку и ищет ключ с именем аргумента. Он берет значение из первого источника, где есть ключ, даже если значение — `null`.

Когда ядро выполняет контроллер методом [HttpApplication::runController](../../../http-application/run-controller.md), оно передает два источника — параметры POST и параметры GET. Поэтому, если параметр есть и в POST, и в GET, аргумент получает значение из POST. Если в запросе есть заголовок `BX-Ajax-QB`, источник один — JSON из параметра POST `bx_data`.

### Аргумент со встроенным типом или без типа

1. `Binder` ищет значение в источниках по имени аргумента.
2. Если значения нет, `Binder` берет значение по умолчанию. Если его тоже нет, `Binder` выбрасывает `BinderArgumentException` с сообщением `Could not find value for parameter {<имя>}`. Тип с `null`, например `?int`, не делает `null` значением по умолчанию.
3. Если у аргумента есть тип, `Binder` проверяет значение:
   - `int` и `float` принимают числа и числовые строки. PHP приводит строку к числу. Для `int` PHP отбрасывает дробную часть и выдает предупреждение `Deprecated` о потере точности.
   - `bool` принимает любое скалярное значение. PHP приводит его к `bool`, поэтому строки `'N'` и `'Y'` дают `true`, а `'0'` и `''` — `false`.
   - `string` принимает только строки. Число `5` проверку не проходит.
   - `array` принимает только массивы.
   - `null` подходит, только если тип допускает `null`.

   Если значение не подходит, `Binder` выбрасывает `BinderArgumentException` с сообщением `Invalid value {<значение>} to match with parameter {<имя>}. Should be value of type <тип>.`.
4. Если у аргумента есть атрибуты валидации, например `#[PositiveNumber]`, сервис [ValidationService](../../../validation/validation-service/index.md) проверяет по ним значение. Если значение не прошло проверку, `Binder` выбрасывает `BinderArgumentException` с сообщением `Invalid value to match parameter: [<код>] <текст ошибки>.`.

Аргумент без типа получает значение как есть, без проверки типа и атрибутов.

Аргументы с типами `mixed`, `iterable` и `callable` проверку типа не проходят. Для них `Binder` выбрасывает исключение при любом значении, кроме `null` у типа, который допускает `null`. Объявляйте такой аргумент без типа.

### Аргумент с типом-классом

1. `Binder` отбирает правила [Parameter](../parameter/index.md), для которых метод `match` возвращает `true`. В список входят правила объекта и глобальные правила.
2. `Binder` перебирает правила от большего приоритета `getPriority` к меньшему. Порядок правил с одинаковым приоритетом не определен. Место правила в списке и то, глобальное ли оно, этот порядок не задают. Если для одного класса есть несколько правил, задавайте им разный приоритет.
3. Для каждого правила `Binder` вызывает `captureData`. Если правило не нашло данные в источниках, `Binder` переходит к следующему правилу.
4. Если правило нашло данные, `Binder` создает объект защищенным методом `constructValue`. Если метод вернул объект, `Binder` проверяет его атрибутами валидации аргумента и передает в функцию.
5. Если функция-конструктор правила вернула `null`, `Binder` передает `null` для типа, который допускает `null`, или значение по умолчанию. Иначе `Binder` выбрасывает `BinderArgumentException` с сообщением `Could not construct parameter {<имя>}`. Следующие правила он уже не проверяет.

Если ни одно правило не сработало:

1. Для перечисления со значениями (backed enum) `Binder` ищет значение в источниках по имени аргумента и создает вариант перечисления методом `tryFrom`. Если создать вариант не удалось, результат зависит от причины:
   - значения нет в источниках, и у аргумента нет значения по умолчанию — `Binder` выбрасывает `BinderArgumentException` с сообщением `Could not find value for parameter {<имя>}`,
   - тип значения не подходит под тип перечисления, например строка `'abc'` для перечисления с `int`, — `Binder` выбрасывает `BinderArgumentException` с сообщением `Invalid value {<значение>} to match with parameter {<имя>}. Should be value of type <тип>.`,
   - значения нет среди вариантов перечисления — `Binder` переходит к следующему пункту.
2. Если у аргумента есть значение по умолчанию, `Binder` берет его.
3. Если тип — класс, а не интерфейс, `Binder` запрашивает объект у [ServiceLocator](../../../di/service-locator/index.md). Сервис-локатор возвращает зарегистрированный сервис или создает объект класса и запоминает его. Поэтому все аргументы такого класса получают один и тот же объект. Сервис-локатор не может создать объект перечисления или абстрактного класса, и PHP выбрасывает `\Error`.
4. Иначе `Binder` выбрасывает `BinderArgumentException`. Сообщение — `Could not find value for parameter to build auto wired argument {<класс> $<имя>}` или текст ошибки последнего правила, которое не нашло данные. Метод `getPrevious` исключения возвращает исключение сервис-локатора.

Если тип допускает `null`, но у аргумента нет значения по умолчанию, `Binder` все равно выбрасывает исключение из пункта 4. Чтобы аргумент получал `null`, задайте ему значение по умолчанию `null`.

### Исключения подбора {#binding-exceptions}

Методы `invoke`, `getArgs` и `getMethodParams` выбрасывают исключения подбора:

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Engine\AutoWire\BinderArgumentException` | Для аргумента нет значения, значение не подходит под тип или не прошло проверку атрибутов, объект не удалось получить или у аргумента union- или intersection-тип. Сообщение для union-типа — `Currently there is no support for union or intersection types {<имя>}` |
| `\ReflectionException` | Класс из типа аргумента не существует |
| `\Error` | Тип аргумента — перечисление или абстрактный класс, у аргумента нет значения по умолчанию, и ни одно правило не сработало. Для перечисления со значениями так бывает, когда значения нет среди вариантов, даже если тип допускает `null`. Сообщение — `Cannot instantiate enum <класс>` или `Cannot instantiate abstract class <класс>` |

Объект `Binder` не перехватывает исключения, которые выбрасывают функции-конструкторы правил.

Класс `BinderArgumentException` наследует `Bitrix\Main\ArgumentException`. Метод `getErrors` исключения возвращает ошибки из результата метода `constructValue`. В действии контроллера это ошибки, которые функция-конструктор правила добавила в контроллер. Контроллер перехватывает исключение и возвращает ошибки в ответе.

## Как расширить класс {#extend}

Наследник может переопределить защищенный метод `constructValue`. Метод создает значение аргумента по правилу автоподстановки:

```php
protected function constructValue(\ReflectionParameter $parameter, Parameter $autoWireParameter, Result $captureResult): Result
```

Метод возвращает объект [Result](../../../result/index.md). Значение аргумента лежит в ключе `value` данных результата. Базовый метод вызывает `$autoWireParameter->constructValue($parameter, $captureResult)`. Если в результате есть ошибки, `Binder` не берет значение и поступает так же, как при `null`. Метод `getErrors` исключения `BinderArgumentException` возвращает ошибки этого результата.

Методы [buildForFunction](build-for-function.md), [buildForMethod](build-for-method.md), [invoke](invoke.md), [getArgs](get-args.md), [getMethodParams](get-method-params.md) и [setMethodParams](set-method-params.md) финальные — переопределить их нельзя.

## Наследники {#inheritance}

| Класс | Чем отличается |
| --- | --- |
| `Bitrix\Main\Engine\AutoWire\ControllerBinder` | Хранит контроллер. Метод `constructValue` передает контроллер в функцию-конструктор правила. Метод добавляет в результат ошибки, которые функция добавила в контроллер. Действие контроллера само создает объект класса. Метод [Action::getBinder](../../action/get-binder.md) возвращает этот объект |

## Примеры

**Пример.** Функция получает число из первого источника, объект по правилу автоподстановки, сервис от сервис-локатора и значение по умолчанию:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public int $id)
    {
    }
}

final class DemoFormatter
{
    public function format(int $id, DemoUnit $unit, string $mode): string
    {
        return $id . ' ' . $unit->id . ' ' . $mode;
    }
}

$binder =
    Binder::buildForFunction(
        static function (int $id, DemoUnit $unit, DemoFormatter $formatter, string $mode = 'short'): string
        {
            return $formatter->format($id, $unit, $mode);
        }
    )
        ->setSourcesParametersToMap([
            ['id' => '5'],
            ['id' => 7, 'unitId' => 3],
        ])
        ->setAutoWiredParameters([
            new Parameter(
                DemoUnit::class,
                static function (string $className, int $id): DemoUnit
                {
                    return new $className($id);
                }
            ),
        ])
;

echo $binder->invoke();
```

Код выведет `5 3 short`.

Аргумент `$id` получил строку `'5'` из первого источника. PHP привел ее к числу. Правило нашло параметр `unitId` во втором источнике. Сервис-локатор создал объект `DemoFormatter`, а аргумент `$mode` получил значение по умолчанию.

## Смотрите также

- [Parameter](../parameter/index.md)
- [ExactParameter](../exact-parameter/index.md)
- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
- [Action::getArguments](../../action/get-arguments.md)
- [Автоваринг](../../../../../framework/controllers.md#autowiring)
