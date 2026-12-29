---
title: Логгеры
description: 'Логгеры в Bitrix Framework по стандарту PSR-3: запись в файл, syslog и журнал событий, форматирование сообщений, настройка в .settings.php, внедрение через DI и логирование HTTP-клиента.'
---

Bitrix Framework записывает события, ошибки и отладочную информацию с помощью логгеров. Система логирования следует общепринятому стандарту PSR-3.

Bitrix Framework предоставляет четыре логгера:

-  [Bitrix\Main\Diag\Logger](../api-reference/main/diag/logger/index.md) — базовый класс для других логгеров,

-  `\Bitrix\Main\Diag\FileLogger` — записывает сообщения в файл,

-  `\Bitrix\Main\Diag\SysLogger` — отправляет сообщения в системный журнал,

-  `\Bitrix\Main\Diag\EventLogger` — записывает сообщения в журнал событий.

Все логгеры используют форматтер `\Bitrix\Main\Diag\LogFormatter`, который выполняет замены плейсхолдеров по стандарту PSR-3.

## Как работает стандарт PSR-3

Интерфейс `\Psr\Log\LoggerInterface` определяет методы для записи сообщений на восьми уровнях важности. Уровни задаются константами `\Psr\Log\LogLevel::*` — от `emergency` до `debug`.

```php
interface LoggerInterface
{
    public function emergency($message, array $context = array());
    public function alert($message, array $context = array());
    public function critical($message, array $context = array());
    public function error($message, array $context = array());
    public function warning($message, array $context = array());
    public function notice($message, array $context = array());
    public function info($message, array $context = array());
    public function debug($message, array $context = array());
    public function log($level, $message, array $context = array());
}
```

Сообщение может содержать плейсхолдеры вида `{ключ}`. Их значения берутся из массива `$context`.

Если объект  принимает логгер, он реализует интерфейс `\Psr\Log\LoggerAwareInterface`.

```php
interface LoggerAwareInterface
{
    public function setLogger(LoggerInterface $logger);
}
```

## Логгеры Bitrix Framework

В Bitrix Framework логгеры расширяют PSR-3 и позволяют:

-  задавать минимальный уровень логирования,

-  назначать собственный форматтер.

### Файловый логгер

Файловый логгер `\Bitrix\Main\Diag\FileLogger` записывает сообщения в файл `$logFile`, например, `/var/log/php/bitrix.log`. Если размер лога превышает `$maxLogSize`, логгер выполняет однократную ротацию файла. По умолчанию максимальный размер лога составляет 1 Мб. Старый лог сохраняется рядом в файле с суффиксом `.old`. Чтобы отключить ротацию, укажите `$maxLogSize=0`.

Логгер не добавляет перевод строки в конец сообщения. Поставьте `\n` в тексте сами, иначе записи сольются в одну строку.

{% note warning "" %}

Храните логи за пределами корневого каталога сайта (`DOCUMENT_ROOT`). Файлы внутри этого каталога могут быть доступны по HTTP и раскрывать отладочные данные. В примерах используется каталог `/var/log/php`. Создайте его и предоставьте пользователю, от имени которого работает PHP, права на запись.

{% endnote %}

```php
use Bitrix\Main\Diag\FileLogger;
use Psr\Log\LogLevel;

$logPath = '/var/log/php/bitrix.log';
$maxLogSize = 0;

$logger = new FileLogger($logPath, $maxLogSize);
$logger->setLevel(LogLevel::ERROR);

// запишет в лог
$logger->error("Документ {id} не сохранен\n", ['id' => 15]);
// не запишет в лог
$logger->debug("Документ {id} проверен\n", ['id' => 15]);
```

Пример кода создает файловый логгер, устанавливает уровень `ERROR` и записывает только сообщения этого уровня и выше.

### Syslog-логгер

`\Bitrix\Main\Diag\SysLogger` отправляет сообщения в системный журнал через PHP-функцию [syslog](https://www.php.net/manual/ru/function.syslog.php). Конструктор принимает параметры для функции [openlog](https://www.php.net/manual/ru/function.openlog.php).

```php
use Bitrix\Main\Diag\SysLogger;

$facility = LOG_USER;

$logger = new SysLogger('Bitrix WAF', LOG_ODELAY, $facility);
$logger->warning('Подозрительный запрос');
```

Пример кода отправляет предупреждение в системный журнал под именем `Bitrix WAF`.

### EventLogger

Логгер `\Bitrix\Main\Diag\EventLogger` записывает сообщения в журнал событий.

В конструкторе логгера можно передать:

-  модуль,

-  тип события,

-  `callback`, который изменяет поля записи. Функция принимает массив `$context` и исходный текст сообщения `$message`, а возвращает массив с нужными ключами:

   -  `SEVERITY` — важность, по умолчанию уровень сообщения в верхнем регистре,

   -  `AUDIT_TYPE_ID` — тип события, по умолчанию второй аргумент конструктора,

   -  `MODULE_ID` — модуль, по умолчанию первый аргумент конструктора,

   -  `ITEM_ID` — идентификатор объекта. Если его не передать, в журнал запишется `UNKNOWN`,

   -  `DESCRIPTION` — текст записи, по умолчанию сообщение с подставленными значениями.

```php
use Bitrix\Main\Diag;

$callback = function (array $context)
{
    return [
        'ITEM_ID' => $context['USER_ID'] ?? '',
    ];
};

$logger = new Diag\EventLogger('main', 'TEST', $callback);

$logger->error('Error creating user ID={USER_ID}.', ['USER_ID' => 100]);
```

### Где применяют логгеры

Функция `AddMessage2Log`, класс `\Bitrix\Main\Diag\FileExceptionHandlerLog`, модуль Проактивная защита используют файловый логгер.

В файле `/bitrix/.settings.php` можно:

-  задать логгер для `AddMessage2Log`,

-  переопределить логгер для модуля Конвертер файлов по идентификатору `transformer.Default`.

## Форматирование сообщений

Логгер может использовать собственный форматтер. По умолчанию — `\Bitrix\Main\Diag\LogFormatter`, который реализует интерфейс `\Bitrix\Main\Diag\LogFormatterInterface`.

```php
interface LogFormatterInterface
{
    public function format($message, array $context = []): string;
}
```

Форматтер преобразует сообщение и контекст в строку для записи.

Конструктор форматтера принимает параметры:

-  `$showArguments = false` — показывать ли аргументы в стеке вызовов,

-  `$argMaxChars = 30` — максимальная длина аргумента.

```php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\LogFormatter;

$logger = new FileLogger('/var/log/php/bitrix.log', 0);

$showArguments = true;
$formatter = new LogFormatter($showArguments);

$logger->setFormatter($formatter);
```

Пример кода создает логгер без ротации и подключает форматтер, который показывает аргументы функций в стеке вызовов.

Основная задача форматтера — подставлять значения из `$context` в плейсхолдеры сообщения. Форматтер обрабатывает плейсхолдеры:

-  `{date}` — текущее время,

-  `{host}` — HTTP-хост,

-  `{exception}` — объект исключения `\Throwable`,

-  `{trace}` — стек вызовов,

-  `{delimiter}` — разделитель сообщений.

Плейсхолдеры `{date}`, `{host}`, `{delimiter}` подставляются автоматически, в `$context` их не обязательно передавать.

```php
use Bitrix\Main\Diag;

$logger->debug(
    "{date} - {host}\n{trace}{delimiter}\n",
    [
        'trace' => Diag\Helper::getBackTrace(6, DEBUG_BACKTRACE_IGNORE_ARGS, 3)
    ]
);
```

Пример кода записывает отладочное сообщение с датой, хостом и стеком вызовов. Вспомогательный метод `getBackTrace` возвращает значение `trace`.

Форматтер корректно обрабатывает строки, массивы и объекты.

### JSON Lines форматтер

Форматтер `\Bitrix\Main\Diag\JsonLinesFormatter` доступен с версии 25.300.0. Он игнорирует текст сообщения и выводит `$context` в формате JSON Lines — по одной записи на строку.

## Как подключить логгер

Логгер можно подключить к классу двумя способами:

-  передать его извне — подходит для новых классов,

-  получить через встроенную фабрику — когда логгер нужно менять в настройках, не изменяя код класса.

### Передать логгер объекту

1. Создайте класс, который реализует интерфейс `\Psr\Log\LoggerAwareInterface`. Можно использовать трейт `\Psr\Log\LoggerAwareTrait`, он автоматически предоставляет метод `setLogger()`.

2. Создайте экземпляр класса.

3. Создайте файловый логгер с помощью `\Bitrix\Main\Diag\FileLogger`.

4. Передайте логгер в объект через метод `setLogger`.

5. Вызовите метод, который использует логирование. Например, в примере `doSomething` записывает ошибку.

```php
use Bitrix\Main\Diag;
use Psr\Log;

class MyClass implements Log\LoggerAwareInterface
{
    use Log\LoggerAwareTrait;

    public function doSomething()
    {
        if ($this->logger)
        {
            $this->logger->error("Error!\n");
        }
    }
}

$object = new MyClass();
$logger = new Diag\FileLogger("/var/log/php/error.log");
$object->setLogger($logger);
$object->doSomething();
```

### Получить логгер через фабрику

Фабрика [LoggerFactory](../api-reference/main/diag/logger-factory/index.md) — это встроенный механизм Bitrix Framework, который создает логгер по текстовому идентификатору. Фабрика позволяет получать логгер внутри класса, а не передавать его вручную.

1. Создайте класс с интерфейсом `\Psr\Log\LoggerAwareInterface`. Можно использовать трейт `\Psr\Log\LoggerAwareTrait`.

2. Добавьте защищенный метод `getLogger()`, который инициализирует логгер по идентификатору, например, `myClassLogger`.

3. Опишите логгер `myClassLogger` в секции `loggers`, как показано в разделе [Настройка в .settings.php](#loggers-settings). Без описания фабрика логгер не создаст, и сообщения не запишутся.

Метод `createById()` принимает идентификатор, параметры для замыкания `constructor` и два флага. Третий аргумент по умолчанию равен `true`, и фабрика создает только логгеры, включенные методом `enable()` класса `\Bitrix\Main\Diag\LoggerRegistry`. Передайте `false`, чтобы создать логгер без этой проверки. Четвертый аргумент по умолчанию равен `true`, и вместо неописанного логгера фабрика создает логгер по умолчанию. С `false` она этого не делает. Метод `Logger::create()` устарел с версии 26.300.0.

```php
use Bitrix\Main\Diag;
use Psr\Log;

class MyClass implements Log\LoggerAwareInterface
{
    use Log\LoggerAwareTrait;

    public function doSomething()
    {
        if ($logger = $this->getLogger())
        {
            $logger->error("Error!\n");
        }
    }

    protected function getLogger()
    {
        if ($this->logger === null)
        {
            // false в конструкторе — вернуть null, если логгер не описан
            $logger = (new Diag\LoggerFactory(false))->createById('myClassLogger', [$this], false, false);
            if ($logger !== null)
            {
                $this->setLogger($logger);
            }
        }

        return $this->logger;
    }
}
```

## Как внедрить логгер через DI

В класс логгер можно передать с помощью механизма внедрения зависимостей.

Например, есть класс-сервис `MyService`.

```php
namespace My\Testing;

use Psr\Log\LoggerInterface;
use Psr\Log\NullLogger;

final class MyService
{
    public function __construct(
        private readonly LoggerInterface $logger = new NullLogger,
    )
    {}

    public function test()
    {
        $this->logger->info("My message\n");
    }
}
```

Если создать объект через `new MyService()`, он получит `NullLogger`, и записи не попадут никуда.

Чтобы использовать конкретный логгер, в файле конфигурации модуля `/local/modules/[имя-модуля]/.settings.php` добавьте обработку создания класса:

```php
return [
    'services' => [
        'value' => [
            \My\Testing\MyService::class => [
                'constructor' => static function()
                {
                    $logger = new \Bitrix\Main\Diag\FileLogger(
                        '/var/log/php/my-testing.log',
                    );

                    return new \My\Testing\MyService(
                        $logger,
                    );
                },
            ],
        ],
        'readonly' => true,
    ],
];
```

Подключите модуль и получите объект из [сервис-локатора](../framework/service-locator.md). Тогда он придет с логгером из конфигурации:

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Loader;
use My\Testing\MyService;

Loader::requireModule('my.testing'); // Идентификатор вашего модуля

$service = ServiceLocator::getInstance()->get(MyService::class);
$service->test();
```

Этот пример использует стандартный файловый логгер `\Bitrix\Main\Diag\FileLogger`. Чтобы подключить сторонний пакет, например `monolog`, в конфигурации модуля выполните аналогичные настройки.

```php
return [
    'services' => [
        'value' => [
            \My\Testing\MyService::class => [
                'constructor' => static function()
                {
                    $logger = new \Monolog\Logger('my-testing');
                    $logger->pushHandler(
                        new \Monolog\Handler\StreamHandler('/var/log/php/my-testing.log')
                    );

                    return new \My\Testing\MyService(
                        $logger,
                    );
                },
            ],
        ],
        'readonly' => true,
    ],
];
```

{% note info "" %}

Предварительно настройте [Composer](./../get-started/composer.md) и установите пакет через `composer require monolog/monolog`.

{% endnote %}

## Настройка в .settings.php {#loggers-settings}

В файле `/bitrix/.settings.php` логгеры настраивают в секции `loggers`. Синтаксис похож на настройку `ServiceLocator`, но вместо реестра объектов в секции конфигурируют фабрику логгеров.

```php
return [
    'services' => [
        'value' => [
            'formatter.Arguments' => [
                'className' => '\Bitrix\Main\Diag\LogFormatter',
                'constructorParams' => [true],
            ],
        ],
        'readonly' => true,
    ],
    'loggers' => [
        'value' => [
            'myClassLogger' => [
                'className' => '\Bitrix\Main\Diag\FileLogger',
                'constructorParams' => ['/var/log/php/my-class.log'],
                'level' => \Psr\Log\LogLevel::DEBUG,
                'formatter' => 'formatter.Arguments',
            ],
        ],
        'readonly' => true,
    ],
];
```

Каждый логгер может содержать:

-  `className` — класс логгера,

-  `constructorParams` — массив аргументов конструктора класса,

-  `constructor` — замыкание, которое создает логгер вместо пары `className` и `constructorParams`,

-  `level` — минимальный уровень логирования,

-  `formatter` — идентификатор форматтера из секции `services`.

В замыкание `constructor` передают дополнительные параметры через второй аргумент вызова фабрики. Они позволяют адаптировать логирование под конкретный объект. Например, включить отладку или передать URL запроса.

```php
(new \Bitrix\Main\Diag\LoggerFactory())->createById('logger.id', [$this], false);
```

Логгер с замыканием `constructor` размещайте только в файле `/bitrix/.settings_extra.php`. Основной файл `.settings.php` при сохранении настроек через API перезаписывается, замыкание в него записать нельзя, и конфигурация перестанет загружаться. Секция `loggers` из дополнительного файла полностью заменяет секцию из основного, поэтому перенесите в нее все логгеры проекта. Подробнее — в разделе [Дополнительный файл конфигурации](../framework/settings.md#extra-configuration-file).

**Пример.** Файл `/bitrix/.settings_extra.php` с логгером HTTP-клиента. Форматтер `formatter.Arguments` описан в секции `services` основного файла:

```php
return [
    'loggers' => [
        'value' => [
            'main.HttpClient' => [
                'constructor' => function (\Bitrix\Main\Web\Http\DebugInterface $debug, \Psr\Http\Message\RequestInterface $request)
                {
                    $debug->setDebugLevel(\Bitrix\Main\Web\HttpDebug::ALL);
                    return new \Bitrix\Main\Diag\FileLogger('/var/log/php/http.log');
                },
                'level' => \Psr\Log\LogLevel::DEBUG,
                'formatter' => 'formatter.Arguments',
            ],
        ],
        'readonly' => true,
    ],
];
```

С уровнем `HttpDebug::ALL` в лог попадают заголовки авторизации, cookie и тела запросов. Используйте его только на время отладки. Все уровни перечислены в статье [HTTP-клиент](./http-client.md).

{% note warning "" %}

Секция `loggers` управляет только PSR-3-совместимыми логгерами. Логирование необработанных исключений и фатальных ошибок настраивается в секции `exception_handling`. Подробно про параметр логирования `log` читайте в статье [Конфигурация ядра](./../framework/settings.md#exception-handling).

{% endnote %}

## Логирование HTTP-клиента

Класс [`\Bitrix\Main\Web\HttpClient`](../api-reference/main/web/http-client/index.md) поддерживает PSR-3 логгеры и позволяет настраивать их через секцию `loggers`. Примеры ниже используют замыкания, поэтому размещайте их в файле `/bitrix/.settings_extra.php`. При обработке асинхронных запросов можно создавать отдельный логгер для каждого запроса. Например, записывать отладку в разные файлы и избегать смешивания логов.

Обработчик HTTP-запроса вызывает фабрику, которая передает в замыкание-конструктор два объекта.

-  `\Bitrix\Main\Web\Http\DebugInterface $debug` — обработчик запроса, управляет уровнем отладки через константы `\Bitrix\Main\Web\HttpDebug`,

-  `\Psr\Http\Message\RequestInterface $request` — текущий HTTP-запрос.

```php
return [
    // ...
    'loggers' => [
        'value' => [
            'main.HttpClient' => [
                'constructor' => function (\Bitrix\Main\Web\Http\DebugInterface $debug, \Psr\Http\Message\RequestInterface $request)
                {
                    // Включаем полную отладку HTTP-клиента
                    $debug->setDebugLevel(\Bitrix\Main\Web\HttpDebug::ALL);
                    // Создаем отдельный файл с уникальным именем для текущего запроса
                    return new \Bitrix\Main\Diag\FileLogger('/var/log/php/httplog_' . uniqid('', true) . '.log');
                },
                // Записываем все сообщения уровня DEBUG и выше
                'level' => \Psr\Log\LogLevel::DEBUG,
            ],
        ],
    ],
    // ...
];
```

В конфигурации можно назначить кастомный форматтер, чтобы логировать все обращения к внешним ресурсам через HTTP-клиент.

```php
return [
    // ...
    'loggers' => [
        'value' => [
            'main.HttpClient' => [
                'constructor' => function (\Bitrix\Main\Web\Http\DebugInterface $debug, \Psr\Http\Message\RequestInterface $request)
                {
                    // Включаем только логирование заголовков запроса
                    $debug->setDebugLevel(\Bitrix\Main\Web\HttpDebug::REQUEST_HEADERS);

                    // Единый файл для всех внешних вызовов
                    $logger = new \Bitrix\Main\Diag\FileLogger('/var/log/php/http.log');

                    // Назначаем анонимный форматтер
                    $logger->setFormatter(
                        new class($request) implements \Bitrix\Main\Diag\LogFormatterInterface
                        {
                            public function __construct(public \Psr\Http\Message\RequestInterface $request) {}

                            public function format($message, array $context = []): string
                            {
                                // Игнорируем запросы к push-серверу
                                if ($this->request->getUri()->getPort() === 1337)
                                {
                                    return '';
                                }

                                return $this->request->getUri() . " \t" . ($_SERVER['REQUEST_URI'] ?? '') . "\n";
                            }
                        }
                    );

                    return $logger;
                },
                'level' => \Psr\Log\LogLevel::DEBUG,
            ],
        ],
        'readonly' => true,
    ],
    // ...
];
```

## Когда использовать NullLogger

Вместо проверки `if ($logger)` можно использовать `\Psr\Log\NullLogger`. Он принимает сообщения, но ничего не записывает.

{% note info "" %}

Сообщение и контекст формируются, даже если лог не пишется.

{% endnote %}

## Классы с поддержкой фабрики логгеров {#logger-factory-classes}

-  Класс [`\Bitrix\Main\Web\HttpClient`](../api-reference/main/web/http-client/index.md):

   -  идентификатор логгера — `main.HttpClient`,

   -  параметры замыкания — `\Bitrix\Main\Web\Http\DebugInterface $debug`, `\Psr\Http\Message\RequestInterface $request`.
-  Класс [`\Bitrix\Main\Service\GeoIp\Manager`](./geolocation.md#api):

   -  идентификатор логгера — `main.GeoIpManager`,

   -  параметров нет.

-  Функция `AddMessage2Log`:

   -  идентификатор логгера — `main.Default`,

   -  параметры — путь к файлу из константы `LOG_FILENAME` и признак `$showArgs`, показывать ли аргументы в стеке вызовов.

   Функция работает, только если задана константа `LOG_FILENAME`. Без нее функция ничего не запишет и не сообщит об ошибке. Задайте константу в [файле `init.php`](../framework/request-lifecycle.md#init-php), например `define('LOG_FILENAME', '/var/log/php/bitrix.log');`.
