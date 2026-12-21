---
title: Проверить, есть ли ошибки Agreement::hasErrors
description: Метод Agreement::hasErrors проверяет, записал ли класс ошибки загрузки или проверки полей соглашения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, есть ли в объекте ошибки. Его вызывают после [load](load.md) и [save](save.md), чтобы понять, удалась ли операция.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function hasErrors()
```

## Возвращаемое значение

Метод возвращает `true`, если коллекция ошибок не пуста, и `false`, если ошибок нет.

## Особенности

Метод проверяет всю коллекцию целиком, а не только ошибку последнего вызова. Ошибки загрузки и ошибки проверки полей лежат в одной коллекции.

[save](save.md) очищает коллекцию в начале вызова, поэтому после удачного сохранения метод возвращает `false`, даже если раньше были ошибки.

## Примеры

**Пример.** Код проверяет ошибки у незагруженного соглашения и у сохраненного:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Agreement(0);
echo 'незагруженное: ', var_export($empty->hasErrors(), true), "\n";

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => 'Согласие на обработку персональных данных.',
    'FIELDS' => [],
]);
$agreement->save();

try
{
    echo 'сохраненное: ', var_export($agreement->hasErrors(), true), "\n";
}
finally
{
    FieldTable::setConsentFields($agreement->getId(), []);
    AgreementTable::delete($agreement->getId());
}
```

Код выведет:

```text
незагруженное: true
сохраненное: false
```

## Смотрите также

- [Agreement::getErrors](get-errors.md)
- [Agreement::load](load.md)
- [Agreement::save](save.md)
