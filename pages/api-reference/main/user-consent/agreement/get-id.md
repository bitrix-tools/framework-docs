---
title: Получить идентификатор Agreement::getId
description: Метод Agreement::getId возвращает идентификатор соглашения, а для незагруженного или несохраненного соглашения — null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает идентификатор соглашения, к которому привязан объект. Идентификатор задает [load](load.md) при загрузке и [save](save.md) после добавления записи.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает целое число — идентификатор соглашения или `null`, если соглашение не загружено и не сохранено.

## Особенности

У объекта, созданного с пустым идентификатором, значение пустое до первого [save](save.md). После добавления записи `save` записывает в объект идентификатор нового соглашения.

Неудачная загрузка сбрасывает идентификатор в `null`, даже если объект раньше был связан с соглашением.

## Примеры

**Пример.** Код сравнивает идентификатор до сохранения и после. Сам идентификатор зависит от установки, поэтому код выводит только результат сравнения:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
echo 'до сохранения: ', var_export($agreement->getId(), true), "\n";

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
    echo 'после сохранения: ', $agreement->getId() > 0 ? 'идентификатор задан' : 'идентификатора нет', "\n";
}
finally
{
    FieldTable::setConsentFields($agreement->getId(), []);
    AgreementTable::delete($agreement->getId());
}
```

Код выведет:

```text
до сохранения: NULL
после сохранения: идентификатор задан
```

## Смотрите также

- [Agreement::isExist](is-exist.md)
- [Agreement::load](load.md)
- [Agreement::save](save.md)
