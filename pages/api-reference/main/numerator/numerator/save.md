---
title: Сохранить нумератор Numerator::save
description: Метод Numerator::save записывает новый нумератор в базу данных или обновляет загруженный и возвращает результат ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::save` сохраняет нумератор в базу данных. Для объекта из [create](create.md) метод добавляет новый нумератор. Для объекта из [load](load.md) или объекта, который уже сохраняли, метод обновляет существующий нумератор.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function save()
```

## Возвращаемое значение

- `Bitrix\Main\ORM\Data\AddResult` — для нового нумератора. Метод `getId()` результата возвращает идентификатор нумератора.
- `Bitrix\Main\ORM\Data\UpdateResult` — для нумератора, у которого уже есть идентификатор.

После успешного сохранения метод [getId](get-id.md) объекта возвращает идентификатор нумератора.

## Особенности

- Если тип нумератора не задан, метод сохраняет его с типом `DEFAULT`.
- При обновлении существующего нумератора метод удаляет все его счетчики, если в шаблоне нет `{NUMBER}`. Если вернуть `{NUMBER}` в шаблон, счетчик начнется заново со значения [start](../generator/sequent-number-generator/index.md#settings).
- Метод не проверяет конфигурацию заново. Не вызывайте `save`, если [setConfig](set-config.md) вернул ошибку. При ошибке `setConfig` параметры нумератора не меняются. Тогда `save` нового объекта вернет ошибку ORM об обязательном поле, а объект из [load](load.md) сохранится со старыми значениями.

## Примеры

**Пример.** Код создает нумератор, сохраняет его и выводит идентификатор:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$configResult = $numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор актов',
        'template' => 'ACT-{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
]);

if ($configResult->isSuccess())
{
    $saveResult = $numerator->save();
    if ($saveResult->isSuccess())
    {
        echo $saveResult->getId();
    }
    else
    {
        echo implode(', ', $saveResult->getErrorMessages());
    }
}
else
{
    echo implode(', ', $configResult->getErrorMessages());
}
```

Код выведет идентификатор нового нумератора.

## Смотрите также

- [Numerator::setConfig](set-config.md)
- [Numerator::update](update.md)
- [Numerator::load](load.md)
