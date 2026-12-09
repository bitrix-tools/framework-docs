---
title: Service Locator
description: 'Service Locator в Bitrix Framework: получение сервисов методом get(), режим Autowire, секция services в .settings.php, регистрация через addInstance() и addInstanceLazy().'
---

Service Locator — это шаблон проектирования для управления сервисами приложения. Код получает сервисы не через `new`, а у специального объекта — Service Locator. Он создает и находит сервисы, поэтому сервис проще использовать и заменить.

Класс [\\Bitrix\\Main\\DI\\ServiceLocator](../api-reference/main/di/service-locator/index.md) реализует интерфейс PSR-11 `\Psr\Container\ContainerInterface`. Доступен с версии main 20.5.400.

**Пример.** Код проверяет, зарегистрирован ли сервис `someService`, и получает его:

```php
$serviceLocator = \Bitrix\Main\DI\ServiceLocator::getInstance();
if ($serviceLocator->has('someService'))
{
    $someService = $serviceLocator->get('someService');
}
```

## Режим Autowire {#autowire}

В режиме Autowire Service Locator создает объект по имени класса и подставляет в конструктор объекты зависимостей. Режим работает, если в метод `get()` передали полное имя существующего класса без регистрации. Так же Service Locator создает объект `className` для ключа-интерфейса, подробнее в разделе [Конфигурация сервиса](#service-config).

Класс подходит для режима Autowire при четырех условиях:

-  Конструктор публичный или не объявлен.

-  У каждого параметра конструктора объявлен один тип. Параметр без типа или с составным типом вида `A|B` не подходит.

-  Тип параметра со значением по умолчанию может быть не классом, например `string`. Service Locator передает в параметр значение по умолчанию и не подставляет объект, даже если тип — класс.

-  У параметра без значения по умолчанию тип — существующий класс или интерфейс. Объект для него Service Locator получает методом `get()` по имени типа. Интерфейс и абстрактный класс должны быть зарегистрированы в секции `services` файла настроек или методами `addInstance()` и `addInstanceLazy()`, подробнее — в разделе [Регистрация сервиса](#register).

Если условие не выполнено, метод `get()` выбросит `\Bitrix\Main\DI\Exception\ServiceNotFoundException`. Исключение — незарегистрированный абстрактный класс: для него PHP выбросит `\Error` с текстом `Cannot instantiate abstract class`. Если классы зависят друг от друга по кругу, метод выбросит `\Bitrix\Main\DI\Exception\CircularDependencyException`.

**Пример.** Класс `UnitFormatter` зависит от `UnitRepository` и принимает строковый параметр со значением по умолчанию. Метод `get()` создает объект без регистрации:

```php
namespace VendorName\SomeModule\Services;

class UnitRepository
{
}

class UnitFormatter
{
    public function __construct(public UnitRepository $repository, public string $defaultUnit = 'kg')
    {
    }
}

$formatter = \Bitrix\Main\DI\ServiceLocator::getInstance()->get(UnitFormatter::class);
// $formatter->repository — объект UnitRepository, $formatter->defaultUnit — 'kg'
```

## Конфигурация сервиса {#service-config}

Конфигурация определяет, как Service Locator создает объект сервиса. Формат один для секции `services` файла настроек и для метода [`addInstanceLazy()`](../api-reference/main/di/service-locator/add-instance-lazy.md). В файле настроек конфигурации лежат в массиве `value` секции `services`, ключ элемента — код сервиса.

Ключи конфигурации:

-  `className` — строка с именем класса сервиса.

-  `constructor` — функция `Closure`, которая создает и возвращает объект сервиса.

-  `constructorParams` — массив аргументов конструктора `className` или функция `Closure`, которая возвращает такой массив. Необязательный ключ.

-  `singleton` — при значении `false` метод `get()` создает новый объект при каждом вызове. Без ключа метод создает объект один раз и дальше возвращает его.

Один из ключей `className` или `constructor` обязателен, без них регистрация выбросит `\Bitrix\Main\DI\Exception\RegistrationException`. Если указаны оба ключа, Service Locator использует `className`.

Ключом сервиса может быть строковый код, имя класса, интерфейса или абстрактного класса. От вида ключа зависит, как Service Locator применяет конфигурацию:

-  Строковый код или имя класса. Service Locator вызывает функцию `constructor` без аргументов или создает объект `className` и передает в конструктор элементы `constructorParams` по порядку. Если `constructorParams` — функция, Service Locator вызывает ее и берет аргументы из результата.

-  Интерфейс или абстрактный класс. Service Locator создает объект `className` в [режиме Autowire](#autowire) и `constructorParams` не использует. Функцию `constructor` он вызывает с аргументами из массива `constructorParams`. Функцию в `constructorParams` для такого ключа Service Locator не вызывает, и `constructor` получает пустой список аргументов, поэтому задавайте `constructorParams` массивом. Чтобы передать в реализацию интерфейса значения, а не объекты, задайте `constructor`.

**Пример.** Секция `services` файла `/local/.settings.php` задает сервисы тремя способами и регистрирует реализацию интерфейса:

```php
return [
    'services' => [
        'value' => [
            // Service Locator вызовет new SomeService()
            'someModule.someServiceName' => [
                'className' => \VendorName\SomeModule\Services\SomeService::class,
            ],
            // Service Locator вызовет new SomeService('foo', 'bar')
            'someModule.configuredServiceName' => [
                'className' => \VendorName\SomeModule\Services\SomeService::class,
                'constructorParams' => ['foo', 'bar'],
            ],
            // функция создает и возвращает объект сервиса
            'someModule.someAnotherServiceName' => [
                'constructor' => static function () {
                    return new \VendorName\SomeModule\Services\SecondService('foo', 'bar');
                },
            ],
            // интерфейс, значения конструктору реализации передает функция
            \VendorName\SomeModule\Contracts\SomeInterface::class => [
                'constructor' => static function (string $first, string $second) {
                    return new \VendorName\SomeModule\Services\SecondService($first, $second);
                },
                'constructorParams' => ['foo', 'bar'],
            ],
        ],
        'readonly' => true,
    ],
];
```

Где разместить секцию и что делает ключ `readonly`, описано в разделе [Регистрация сервиса](#register).

## Регистрация сервиса {#register}

Чтобы получить сервис по строковому коду, зарегистрируйте его одним из способов ниже. Для получения объекта по имени класса доступен [режим Autowire](#autowire).

### Через файл настроек /bitrix/.settings.php или /local/.settings.php {#register-settings}

Глобальная конфигурация хранится в файле `/bitrix/.settings.php` или `/local/.settings.php`. Если существует `/local/.settings.php`, система использует его вместо `/bitrix/.settings.php`. Настройки этих файлов не объединяются. Подробнее читайте в статье [Настройки](./settings.md#local-folder).

Добавьте сервисы в секцию `services` существующего файла настроек. Сохраните остальные секции:

```php
// /bitrix/.settings.php
return [
    'services' => [
        'value' => [
            'someServiceName' => [
                'className' => \VendorName\Services\SomeService::class,
            ],
            \VendorName\SomeModule\Contracts\SecondInterface::class => [
                'constructor' => static function () {
                    return new \VendorName\Services\SecondService('foo', 'bar');
                },
            ],
        ],
        'readonly' => true,
    ],
];
```

Ключ `readonly` со значением `true` необязателен. Он запрещает перезаписать или удалить секцию `services` методами `add()` и `delete()` класса [`\Bitrix\Main\Config\Configuration`](./settings.md#configuration-class) и не влияет на чтение сервисов.

**Пример.** После запуска приложения сервис из файла настроек доступен по коду:

```php
$serviceLocator = \Bitrix\Main\DI\ServiceLocator::getInstance();
$someServiceName = $serviceLocator->get('someServiceName');
```

### Через файл настроек модуля \{moduleName}/.settings.php {#register-module}

Файл `.settings.php` в корне модуля описывает сервисы модуля в том же формате, что и глобальный файл настроек.

```php
// someModule/.settings.php
return [
    'services' => [
        'value' => [
            'someModule.someServiceName' => [
                'className' => \VendorName\SomeModule\Services\SomeService::class,
            ],
            'someModule.someAnotherServiceName' => [
                'constructor' => static function () {
                    return new \VendorName\SomeModule\Services\SecondService('foo', 'bar');
                },
            ],
            'someModule.thirdServiceName' => [
                'className' => \VendorName\SomeModule\Services\ThirdService::class,
                'constructorParams' => static function () {
                    return ['foo', 'bar'];
                },
            ],
        ],
        'readonly' => true,
    ],
];
```

Сервисы модуля система регистрирует при подключении модуля методом [`\Bitrix\Main\Loader::includeModule()`](../api-reference/main/loader/include-module.md), сервисы модуля `main` — при запуске приложения. Перед вызовом `get()` подключите модуль, иначе код сервиса не зарегистрирован и метод выбросит `ServiceNotFoundException`.

Чтобы коды сервисов разных модулей не совпадали, начинайте код с имени модуля, например `disk.urlManager` или `crm.service.router`.

Сервис модуля можно подменить: описание с тем же ключом в секции `services` глобального файла настроек заменяет реализацию, которую задает модуль. Так же действует регистрация с тем же ключом методом `addInstance()` или `addInstanceLazy()` до подключения модуля.

### Через API {#register-api}

Зарегистрировать сервис из кода можно методами класса [\\Bitrix\\Main\\DI\\ServiceLocator](../api-reference/main/di/service-locator/index.md).

-  `getInstance()` — получить экземпляр локатора.

-  `addInstance(string $code, $service)` — зарегистрировать экземпляр сервиса.

-  `addInstanceLazy(string $id, $configuration)` — зарегистрировать сервис по конфигурации. Объект система создаст при первом вызове `get()`. Параметр `$configuration` — массив с ключами из раздела [Конфигурация сервиса](#service-config).

-  [`has(string $id)`](../api-reference/main/di/service-locator/has.md) — проверить наличие сервиса. Метод возвращает `true`, если сервис зарегистрирован или его объект уже создан. Для класса без регистрации метод возвращает `false`, хотя `get()` создаст объект такого класса в режиме Autowire. После первого вызова `get()` для этого класса метод возвращает `true`.

-  `get(string $id)` — получить сервис. Метод создает сервис при первом обращении. Если передать имя существующего класса без регистрации, метод создаст объект в [режиме Autowire](#autowire). Если передать незарегистрированный строковый код, который не является именем существующего класса, метод выбросит исключение `ServiceNotFoundException`.

## Исключения {#exceptions}

Service Locator выбрасывает исключения из пространства имен `\Bitrix\Main\DI\Exception`:

-  `ServiceNotFoundException` — метод `get()` не нашел сервис по коду или не смог создать объект в режиме Autowire. Реализует интерфейс `\Psr\Container\NotFoundExceptionInterface`.

-  `CircularDependencyException` — классы, которые метод `get()` создает в режиме Autowire, зависят друг от друга по кругу.

-  `RegistrationException` — в конфигурации нет ни `className`, ни `constructor`. Метод `addInstanceLazy()` выбрасывает его при вызове. Для секции `services` файла настроек сайта исключение возникает при запуске приложения, для файла модуля — при подключении модуля.

Если класса из `className` нет, `get()` для строкового кода или имени класса выбросит `\Error`, а для ключа-интерфейса — `ServiceNotFoundException`. Обработчик `catch (ContainerExceptionInterface)` ошибку `\Error` не поймает.

Все три исключения реализуют интерфейс `\Psr\Container\ContainerExceptionInterface`. Подробное описание методов и исключений — в [справочнике ServiceLocator](../api-reference/main/di/service-locator/index.md).
