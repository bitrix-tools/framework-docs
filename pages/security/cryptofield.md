---
title: Криптографические поля в ORM
description: 'Криптографические поля ORM CryptoField и SecretField: ключ шифрования, размер колонки, объявление поля, флаг enableCrypto() и безопасная миграция существующих данных.'
---

Криптографические поля шифруют данные при записи в базу через ORM и расшифровывают их при чтении. Они избавляют от необходимости вручную реализовывать шифрование при работе с конфиденциальной информацией: токенами, ключами доступа, персональными данными.

В ORM есть два типа криптографических полей:

-  `CryptoField` — базовый тип, который шифрует и расшифровывает значение,

-  `SecretField` — наследник `CryptoField`, который заполняет поле случайным секретом, если не передать значение при создании записи.

Если значение задает пользователь или внешний сервис, используйте `CryptoField`. Если секрет для каждой записи должна создавать система, используйте `SecretField`.

Для паролей криптографические поля не подходят, потому что пароли не нужно расшифровывать. Храните хеш пароля.

{% note tip "" %}

Подробнее о типах полей в статье [Концепция ORM](./../orm/orm-concepts.md)

{% endnote %}

## Настроить ключ шифрования

Ключ шифрования указывают в файле конфигурации ядра `/bitrix/.settings.php`. Мастер установки продукта записывает ключ автоматически. Если ключа нет, добавьте секцию `crypto` вручную.

```php
'crypto' => [
    'value' => [
        'crypto_key' => '<случайная строка из 32 символов>',
    ],
    'readonly' => true,
],
```

Используйте уникальный случайный ключ. Рекомендуем создавать ключ длиной 32 символа из букв латинского алфавита и цифр. Метод [`\Bitrix\Main\Security\Random::getString(32)`](../api-reference/main/security/random/get-string.md) генерирует такую строку. Длина и состав ключа — рекомендация, ядро их не проверяет. Другие способы задать ключ описаны в статье [Защищенные cookie](./secure-cookies.md).

{% note warning "" %}

Не меняйте ключ после того, как зашифровали данные. Расшифровать их будет невозможно. При чтении поле вернет `null` и вызовет предупреждение PHP уровня `E_USER_WARNING`.

{% endnote %}

### Проверить доступность шифрования

Перед тем как использовать криптографические поля, убедитесь, что шифрование доступно. Метод [`CryptoField::cryptoAvailable()`](../api-reference/main/orm/fields/crypto-field/crypto-available.md) проверяет:

-  наличие ключа в `.settings.php`,

-  поддержку OpenSSL на сервере.

Если поле использует свой ключ из параметра `crypto_key`, передайте этот ключ в метод.

**Пример.** Код выполняет действия с криптографическими полями, только если шифрование доступно.

```php
use Bitrix\Main\ORM\Fields\CryptoField;

if (CryptoField::cryptoAvailable())
{
    // можно работать с CryptoField и SecretField
}
```

Если ключа или OpenSSL нет, конструктор поля с включенным шифрованием выбросит исключение `\Bitrix\Main\NotSupportedException` с текстом `Crypto is not available.` Исключение возникнет при первом обращении к таблице, а не только при работе с самим полем. Поэтому проверяйте доступность шифрования в установщиках модулей и при миграциях.

## Подготовить таблицы

Зашифрованные данные занимают больше места, чем исходные. Поля `CryptoField` и `SecretField` всегда шифруют алгоритмом `aes-256-ctr`, выбрать другой режим в параметрах поля нельзя. Результат поле кодирует в base64.

Точную длину значения `CryptoField` в базе вычисляйте по формуле, где `ceil` — округление вверх до целого:

```
newlen = ceil((len + 16 + 32) / 3) * 4
```

-  `len` — максимальная длина исходных данных в байтах. В UTF-8 кириллический символ занимает 2 байта.

-  `16` и `32` — размеры служебных блоков: вектора инициализации и хеша.

-  `/ 3` и `* 4` — кодирование base64, которое превращает каждые 3 байта в 4 символа.

Поле `SecretField` кодирует секрет в base64 еще и до шифрования. Сначала вычислите `ceil(len / 3) * 4`, а результат подставьте в формулу вместо `len`.

| Исходная длина, байт | Длина `CryptoField`, символов | Длина `SecretField`, символов |
|---|---|---|
| 10 | 80 | 88 |
| 20 | 92 | 104 |
| 32 | 108 | 124 |
| 255 | 404 | 520 |

Если не хотите рассчитывать длину, создайте колонку типа `text`. Такую колонку для криптографических полей создает метод `createDbTable()`.

{% note warning "" %}

Не записывайте зашифрованные данные в короткую колонку. Если MySQL работает без строгого режима, он обрежет значение без ошибки, и расшифровать его будет невозможно.

{% endnote %}

## Поле CryptoField

Поле [`CryptoField`](../api-reference/main/orm/fields/crypto-field/index.md) шифрует значение при записи и расшифровывает его при чтении через ORM. Прямые SQL-запросы работают с зашифрованной строкой. Пустые значения не шифруются. Чтобы хранить в поле `NULL`, вызовите метод `configureNullable()`, иначе ORM запишет пустую строку.

{% note warning "" %}

По криптографическому полю нельзя искать и сортировать. Уникальный индекс не найдет повторы. Вектор инициализации каждый раз новый, поэтому одинаковые значения в базе выглядят по-разному, и фильтр `=ACCESS_KEY` не вернет записи.

{% endnote %}

### Объявить поле в классе таблицы

Класс-наследник `DataManager` описывает структуру таблицы в ORM. Чтобы зашифровать колонку, укажите для нее тип `crypto` в методе `getMap()`.

```php
'ACCESS_KEY' => [
    'data_type' => 'crypto',
],
```

В объектном стиле создайте поле `CryptoField`.

```php
use Bitrix\Main\ORM\Fields\CryptoField;

new CryptoField('ACCESS_KEY');
```

Объявленное так поле шифрует значения всегда. Вызывать метод `enableCrypto()` для него не нужно.

Параметры шифрования передайте в массиве описания поля или во втором аргументе конструктора:

-  `crypto_enabled` — логическое значение, которое включает шифрование. По умолчанию — `true`. Со значением `false` поле хранит данные открытым текстом и не требует ключа.

-  `crypto_key` — строка с ключом шифрования. По умолчанию поле берет ключ из `.settings.php`. Не храните ключ в коде.

Напрямую указывать тип `crypto` можно только:

-  для новых таблиц и колонок,

-  колонок, в которых данные точно зашифрованы.

{% note warning "" %}

Поле не может одновременно работать с зашифрованными и незашифрованными данными. При чтении открытого текста поле вернет `null` и вызовет предупреждение. При записи оно шифрует любое непустое значение, в том числе уже зашифрованное.

{% endnote %}

Если шифрование может быть недоступно или в таблице уже есть открытые данные, управляйте шифрованием через флаг. Статический метод таблицы [`cryptoEnabled('ACCESS_KEY')`](../api-reference/main/orm/data/data-manager/crypto-enabled.md) возвращает состояние флага для поля. Передайте результат в параметр `crypto_enabled`:

-  `true` — поле шифрует и расшифровывает значения,

-  `false` — поле работает как обычная строка.

Флаг действует, только если `getMap()` его проверяет. Пока флаг не установлен, метод возвращает `false`.

**Пример.** Класс `ServiceTable` модуля `somepartner.integration` хранит ключи доступа к внешним сервисам. Шифрование поля `ACCESS_KEY` зависит от флага.

```php
namespace SomePartner\Integration;

use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\CryptoField;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

class ServiceTable extends DataManager
{
    public static function getTableName(): string
    {
        return 'my_service';
    }

    public static function getMap(): array
    {
        return [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete(),
            new StringField('NAME'),
            (new CryptoField('ACCESS_KEY', [
                // Шифруем, только если для поля установлен флаг
                'crypto_enabled' => static::cryptoEnabled('ACCESS_KEY'),
            ]))
                ->configureNullable(),
        ];
    }
}
```

При описании поля массивом используйте условие `'data_type' => (static::cryptoEnabled('ACCESS_KEY') ? 'crypto' : 'string')`.

### Включить шифрование

Чтобы установить флаг, вызовите метод [`enableCrypto()`](../api-reference/main/orm/data/data-manager/enable-crypto.md). Метод сохраняет флаг в параметре главного модуля `~crypto_<имя таблицы>`. После этого метод `cryptoEnabled('ACCESS_KEY')` возвращает `true`. Данные в таблице метод не меняет.

Если таблица новая и в ней нет данных, включите шифрование в установщике модуля до создания таблицы. ORM читает `getMap()` один раз за время работы скрипта. Если таблица уже использовалась в этом скрипте, новый флаг подействует только при следующем запуске.

**Пример.** Метод установщика `InstallDB()` включает шифрование и создает таблицу. Модуль к этому моменту зарегистрирован. Полный установщик описан в разделе [Создать таблицу](../orm/orm-concepts.md#create-table).

```php
use Bitrix\Main\Loader;
use Bitrix\Main\ORM\Fields\CryptoField;
use SomePartner\Integration\ServiceTable;

public function InstallDB()
{
    Loader::includeModule('somepartner.integration');

    if (CryptoField::cryptoAvailable())
    {
        ServiceTable::enableCrypto('ACCESS_KEY');
    }

    ServiceTable::getEntity()->createDbTable();
}
```

Если шифрование недоступно, таблица из примера будет хранить ключи открытым текстом. Если для ваших данных это недопустимо, прервите установку.

### Мигрировать существующие данные {#migrate-data}

Не шифруйте открытые данные в той же колонке. Если такой скрипт прервется, при повторном запуске он зашифрует часть записей второй раз, и поле начнет возвращать зашифрованную строку вместо исходной.

Записывайте зашифрованные значения в отдельную колонку. Исходные данные не меняются до конца миграции, а значение `NULL` в новой колонке показывает, что запись еще не обработана. Поэтому скрипт можно прервать в любой момент и запустить снова.

1. Сделайте резервную копию таблицы.

2. Измените поле `ACCESS_KEY` в методе `getMap()` класса `ServiceTable`. До установки флага поле работает со старой колонкой, после — с новой. Метод [`configureColumnName()`](../orm/orm-concepts.md#column-name-mapping) задает имя колонки.

   ```php
   (new CryptoField('ACCESS_KEY', [
       'crypto_enabled' => static::cryptoEnabled('ACCESS_KEY'),
   ]))
       ->configureColumnName(
           static::cryptoEnabled('ACCESS_KEY') ? 'ACCESS_KEY_CRYPTO' : 'ACCESS_KEY'
       )
       ->configureNullable(),
   ```

3. Добавьте колонку для зашифрованных данных. Она должна принимать `NULL`.

   ```sql
   ALTER TABLE my_service ADD COLUMN ACCESS_KEY_CRYPTO text NULL
   ```

4. Добавьте в модуль временный класс, который видит обе колонки.

   ```php
   namespace SomePartner\Integration;

   use Bitrix\Main\ORM\Data\DataManager;
   use Bitrix\Main\ORM\Fields\CryptoField;
   use Bitrix\Main\ORM\Fields\IntegerField;
   use Bitrix\Main\ORM\Fields\StringField;

   class ServiceMigrationTable extends DataManager
   {
       public static function getTableName(): string
       {
           return 'my_service';
       }

       public static function getMap(): array
       {
           return [
               (new IntegerField('ID'))
                   ->configurePrimary()
                   ->configureAutocomplete(),
               // Исходное значение открытым текстом
               (new StringField('ACCESS_KEY'))
                   ->configureNullable(),
               // Новая колонка, поле шифрует всегда
               (new CryptoField('ACCESS_KEY_CRYPTO'))
                   ->configureNullable(),
           ];
       }
   }
   ```

5. Запретите запись в таблицу на сайте, в агентах и фоновых скриптах. Чтение можно не ограничивать, до переключения сайт читает старую колонку.

6. Запускайте скрипт миграции из командной строки, пока он не выведет `Шифрование включено`. При следующем запуске скрипт выведет `Шифрование уже включено` и ничего не изменит.

7. Проверьте чтение ключей через `ServiceTable` в новом запросе. Перезапустите фоновые процессы, которые начали работу до переключения: они еще обращаются к старой колонке. Затем удалите ее и разрешите запись.

   ```sql
   ALTER TABLE my_service DROP COLUMN ACCESS_KEY
   ```

8. Удалите временный класс и скрипт. В `ServiceTable` замените условие в `configureColumnName()` на имя `'ACCESS_KEY_CRYPTO'`.

**Пример.** Скрипт миграции обрабатывает записи порциями по 500 штук. Шифрование останавливается через 60 секунд, чтобы его можно было разделить на несколько запусков. В `DOCUMENT_ROOT` укажите корневую папку своего сайта. Константа `NOT_CHECK_PERMISSIONS` отключает [проверку прав на страницу](./access-control.md#page-check).

```php
<?php
if (PHP_SAPI !== 'cli')
{
    die();
}

$_SERVER['DOCUMENT_ROOT'] = '/home/bitrix/www';

// Без константы закрытый сайт может показать форму входа и завершить скрипт
define('NOT_CHECK_PERMISSIONS', true);
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

use Bitrix\Main\Loader;
use Bitrix\Main\ORM\Fields\CryptoField;
use SomePartner\Integration\ServiceMigrationTable;
use SomePartner\Integration\ServiceTable;

if (!Loader::includeModule('somepartner.integration') || !CryptoField::cryptoAvailable())
{
    echo "Модуль или шифрование недоступны\n";
    return;
}

// Защита от запуска после завершенной миграции
if (ServiceTable::cryptoEnabled('ACCESS_KEY'))
{
    echo "Шифрование уже включено\n";
    return;
}

$limit = 500;
$deadline = time() + 60;

// Шаг 1. Шифруем записи, у которых в новой колонке NULL
$lastId = 0;
do
{
    $rows = ServiceMigrationTable::query()
        ->setSelect(['ID', 'ACCESS_KEY'])
        ->where('ID', '>', $lastId)
        ->whereNotNull('ACCESS_KEY')
        ->whereNull('ACCESS_KEY_CRYPTO')
        ->setOrder(['ID' => 'ASC'])
        ->setLimit($limit)
        ->fetchAll()
    ;

    foreach ($rows as $row)
    {
        $lastId = (int)$row['ID'];

        $result = ServiceMigrationTable::update($lastId, [
            'ACCESS_KEY_CRYPTO' => $row['ACCESS_KEY'],
        ]);
        if (!$result->isSuccess())
        {
            echo "Запись {$lastId}: " . implode(', ', $result->getErrorMessages()) . "\n";
            return;
        }
    }

    if ($rows && time() >= $deadline)
    {
        echo "Обработаны записи до ID {$lastId}, запустите скрипт еще раз\n";
        return;
    }
}
while ($rows);

// Шаг 2. Расшифровываем все записи и сравниваем с исходными
$lastId = 0;
$errors = 0;
do
{
    $rows = ServiceMigrationTable::query()
        ->setSelect(['ID', 'ACCESS_KEY', 'ACCESS_KEY_CRYPTO'])
        ->where('ID', '>', $lastId)
        ->setOrder(['ID' => 'ASC'])
        ->setLimit($limit)
        ->fetchAll()
    ;

    foreach ($rows as $row)
    {
        $lastId = (int)$row['ID'];

        if ($row['ACCESS_KEY_CRYPTO'] !== $row['ACCESS_KEY'])
        {
            $errors++;
            echo "Запись {$lastId}: значения не совпали\n";

            // Сбрасываем результат, следующий запуск зашифрует запись заново
            $result = ServiceMigrationTable::update($lastId, ['ACCESS_KEY_CRYPTO' => null]);
            if (!$result->isSuccess())
            {
                echo "Запись {$lastId}: " . implode(', ', $result->getErrorMessages()) . "\n";
                return;
            }
        }
    }
}
while ($rows);

if ($errors > 0)
{
    echo "Не совпало записей: {$errors}, запустите скрипт еще раз\n";
    return;
}

// Шаг 3. Переключаем ServiceTable на зашифрованную колонку
ServiceTable::enableCrypto('ACCESS_KEY');
echo "Шифрование включено\n";
```

Скрипт устойчив к сбоям:

-  при прерывании на первом шаге следующий запуск продолжит с записей, где `ACCESS_KEY_CRYPTO` содержит `NULL`,

-  при прерывании на втором шаге следующий запуск повторит проверку с начала. Проверка не ограничена по времени и должна пройти целиком,

-  при ошибке шифрования, обрезанном значении или изменении исходных данных второй шаг сбросит результат и не даст включить шифрование,

-  после завершения миграции скрипт ничего не меняет.

Если записи не совпадают при каждом запуске, проверьте тип новой колонки и предупреждения PHP.

{% note warning "" %}

Не удаляйте старую колонку, пока скрипт не выведет `Шифрование включено`. Открытые значения остаются в резервных копиях, сделанных до удаления колонки. Храните такие копии в защищенном месте и удалите их, когда они станут не нужны.

{% endnote %}

## Поле SecretField

Поле [`SecretField`](../api-reference/main/orm/fields/secret-field/index.md) наследует поведение `CryptoField` и создает случайный секрет, если не передать значение при добавлении записи.

1. Перед шифрованием `SecretField` кодирует данные в base64.

2. Затем шифрует данные как `CryptoField`.

3. При чтении расшифровывает и декодирует из base64.

### Объявить поле в классе таблицы

В методе `getMap()` создайте объект `SecretField`. Поле принимает параметры `crypto_enabled` и `crypto_key`, как `CryptoField`, и параметр `secret_length` — целое число, длину секрета в байтах. По умолчанию длина — 20 байт. Значение `0` и отрицательные числа поле игнорирует.

**Пример.** Класс `WebhookTable` создает для каждой записи секрет длиной 32 байта.

```php
namespace SomePartner\Integration;

use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\SecretField;
use Bitrix\Main\ORM\Fields\StringField;

class WebhookTable extends DataManager
{
    public static function getTableName(): string
    {
        return 'my_webhook';
    }

    public static function getMap(): array
    {
        return [
            (new IntegerField('ID'))
                ->configurePrimary()
                ->configureAutocomplete(),
            new StringField('NAME'),
            new SecretField('API_TOKEN', [
                'secret_length' => 32,
            ]),
        ];
    }
}
```

Поле `API_TOKEN` без параметра `crypto_enabled` шифрует значения всегда.

Если при добавлении записи не указать `API_TOKEN`, поле заполнится случайными байтами. Если передать свое значение, оно сохранится в зашифрованном виде. Пустую строку поле сохранит как есть и секрет не создаст. При обновлении записи поле новый секрет не создает.

При чтении поле возвращает исходные байты. Случайный секрет — двоичные данные, а не текст. Чтобы показать его или передать в JSON, преобразуйте значение в текст.

**Пример.** Код добавляет запись и получает секрет в шестнадцатеричном виде.

```php
use Bitrix\Main\Loader;
use SomePartner\Integration\WebhookTable;

if (Loader::includeModule('somepartner.integration'))
{
    $result = WebhookTable::add(['NAME' => 'Обмен заказами']);

    if ($result->isSuccess())
    {
        $webhook = WebhookTable::getById($result->getId())->fetch();
        $token = bin2hex($webhook['API_TOKEN']); // 64 символа
    }
    else
    {
        $errors = $result->getErrorMessages();
    }
}
```

### Включить шифрование

Метод `enableCrypto()` нужен, только если `getMap()` передает в `SecretField` результат `cryptoEnabled()`.

```php
new SecretField('API_TOKEN', [
    'crypto_enabled' => static::cryptoEnabled('API_TOKEN'),
    'secret_length' => 32,
]),
```

{% note warning "" %}

Пока флаг не установлен, `SecretField` хранит секрет в base64 без шифрования. Кодирование base64 не защищает данные.

{% endnote %}

Если таблица новая и пустая, вызовите `enableCrypto()` в установщике модуля до ее создания.

**Пример.** Код включает флаг для поля `API_TOKEN`, если шифрование доступно. Модуль `somepartner.integration` подключен.

```php
use Bitrix\Main\ORM\Fields\CryptoField;
use SomePartner\Integration\WebhookTable;

if (CryptoField::cryptoAvailable())
{
    WebhookTable::enableCrypto('API_TOKEN');
}
```

Если таблица уже работала без флага, в колонке лежат секреты в base64. Перенесите их в новую колонку по [сценарию миграции](#migrate-data) и измените имена полей на свои.

-  Во временном классе опишите старую колонку как `StringField`, а новую — как `CryptoField`. Скрипт зашифрует готовую строку base64, и `SecretField` сможет ее прочитать. Не указывайте для новой колонки `SecretField`: он закодирует данные второй раз и вместо `NULL` запишет пустую строку, поэтому проверка не пройдет.

-  В основном классе оставьте `SecretField` и выбирайте колонку по флагу.

```php
(new SecretField('API_TOKEN', [
    'crypto_enabled' => static::cryptoEnabled('API_TOKEN'),
    'secret_length' => 32,
]))
    ->configureColumnName(
        static::cryptoEnabled('API_TOKEN') ? 'API_TOKEN_CRYPTO' : 'API_TOKEN'
    ),
```

Если в колонке хранится обычный текст, а не секреты из `SecretField`, используйте для нее `CryptoField`. Поле `SecretField` декодирует такой текст из base64 и исказит его.

## Связанные материалы

-  [Шифрование данных](./cipher.md)

-  [Концепция ORM](../orm/orm-concepts.md)

-  [Операции с сущностями и события](../orm/entity-operations.md)

-  [Конфигурация ядра](../framework/settings.md#crypto)
