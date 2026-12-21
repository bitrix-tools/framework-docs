---
title: Проверить, что соглашение загружено Agreement::isExist
description: Метод Agreement::isExist проверяет, связано ли соглашение с записью в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, есть ли у объекта идентификатор соглашения. Компонент `bitrix:main.userconsent.request` и метод `Consent::addByContext` вызывают его вместе с [isActive](is-active.md), чтобы не выводить запрос согласия по несуществующему или выключенному соглашению.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function isExist()
```

## Возвращаемое значение

Метод возвращает `true`, если идентификатор больше нуля, и `false` в остальных случаях.

## Особенности

Метод проверяет только идентификатор в объекте, а не запись в базе данных. Соглашение, удаленное после загрузки, метод продолжает считать существующим.

У объекта, созданного с пустым идентификатором и еще не сохраненного, метод возвращает `false`.

## Примеры

**Пример.** Код проверяет соглашение до сохранения и после:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
echo 'до сохранения: ', var_export($agreement->isExist(), true), "\n";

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
    echo 'после сохранения: ', var_export($agreement->isExist(), true), "\n";
}
finally
{
    FieldTable::setConsentFields($agreement->getId(), []);
    AgreementTable::delete($agreement->getId());
}
```

Код выведет:

```text
до сохранения: false
после сохранения: true
```

## Смотрите также

- [Agreement::isActive](is-active.md)
- [Agreement::getId](get-id.md)
- [Agreement::save](save.md)
