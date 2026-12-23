---
title: Сохранить значение по ключу ConnectionBasedPersistentStorage::set
description: 'Метод ConnectionBasedPersistentStorage::set сохраняет значение в постоянное хранилище на заданное время. Если ключ уже есть, метод перезаписывает значение и срок хранения.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::set` сохраняет значение по ключу на заданное время. Если ключ уже есть, метод перезаписывает значение и срок хранения.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function set(string $key, mixed $value, null|int|\DateInterval $ttl = null): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ длиной до 255 символов. Метод обрезает более длинный ключ |
| value\* | `mixed` | Задает значение, которое можно преобразовать в JSON |
| ttl\* | `int`, `\DateInterval` | Задает время жизни — число секунд больше нуля или интервал |

{% note warning "" %}

Всегда передавайте `ttl`. В сигнатуре у параметра есть значение по умолчанию `null`, но с ним метод выбрасывает исключение `InvalidTtlException`.

{% endnote %}

### Время жизни {#ttl}

Метод прибавляет `ttl` к текущему времени и сохраняет дату окончания срока вместе со значением.

Метод проверяет число и интервал по-разному:

- Если `ttl` равен `null`, нулю или отрицательному числу, метод выбрасывает исключение.
- Если `ttl` — интервал `DateInterval`, метод выбрасывает исключение, только когда свойство `invert` равно `1`.

Нулевой интервал `PT0S` и интервал `\DateInterval::createFromDateString('-1 day')`, у которого `invert` равно `0`, проходят проверку, но метод [get](get.md) уже не возвращает такое значение.

## Возвращаемое значение

Метод возвращает `true`. При ошибке метод выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Data\Storage\Exception\InvalidTtlException` | Код не передал `ttl` или передал `null`, число не больше нуля либо интервал со свойством `invert`, равным `1` |
| `Bitrix\Main\Data\Storage\Exception\StorageException` | ORM вернул ошибки при записи. Сообщение содержит их тексты |
| `Bitrix\Main\ArgumentException` | Значение нельзя преобразовать в JSON, например строка содержит некорректные символы UTF-8 |

## Особенности

Тип и размер значения влияют на то, что вернет метод `get`.

### Как метод сохраняет значение {#json}

Хранилище сохраняет значение в формате JSON. Поэтому после чтения тип значения может измениться. Хранилище возвращает:

- ассоциативный массив вместо объекта,
- пустую строку вместо `null`,
- целое число вместо дробного без дробной части, например `1` вместо `1.0`.

Метод [has](has.md) для ключа со значением `null` возвращает `true`.

### Размер значения {#size}

Метод не проверяет размер значения. В MySQL колонка значения имеет тип `text` и вмещает 65 535 байт. Если строгий режим MySQL выключен, база данных обрезает более длинный JSON без ошибки. Метод `set` возвращает `true`, а при чтении ключа метод [get](get.md) выбрасывает `ArgumentException`. Храните большие данные в файле, а в хранилище — путь или идентификатор файла.

## Примеры

**Пример.** Код сохраняет значение на час, затем перезаписывает его с интервалом в один день. Последний вызов не передает `ttl`, и метод выбрасывает исключение. Блок `finally` удаляет ключ:

```php
<?php
use Bitrix\Main\Data\Storage\Exception\InvalidTtlException;
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_step', 1, 3600);
    $storage->set('demo_api_step', 2, new \DateInterval('P1D'));

    echo $storage->get('demo_api_step') . "\n";

    try
    {
        $storage->set('demo_api_step', 3);
    }
    catch (InvalidTtlException $exception)
    {
        echo $exception->getMessage() . "\n";
    }

    echo $storage->get('demo_api_step');
}
finally
{
    $storage->delete('demo_api_step');
}
```

Код выведет:

```text
2
Ttl must be a positive integer
2
```

Вызов без `ttl` не изменил сохраненное значение.

## Смотрите также

- [ConnectionBasedPersistentStorage::get](get.md)
- [ConnectionBasedPersistentStorage::setMultiple](set-multiple.md)
- [ConnectionBasedPersistentStorage::delete](delete.md)
