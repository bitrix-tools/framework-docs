---
title: Получить список активных соглашений Agreement::getActiveList
description: Метод Agreement::getActiveList возвращает активные соглашения в виде массива «идентификатор — название».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод выбирает из таблицы `b_consent_agreement` соглашения с признаком активности и возвращает их названия по идентификаторам. Список нужен, чтобы построить выбор соглашения в настройках своего компонента.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public static function getActiveList()
```

## Возвращаемое значение

Метод возвращает массив. Ключ — идентификатор соглашения, значение — название соглашения.

## Особенности

Метод выбирает только поля `ID` и `NAME`, поэтому в результате нет остальных данных соглашения.

В список попадают только соглашения с признаком `ACTIVE = Y`. Соглашения неактивные и соглашения, у которых признак не задан, метод пропускает.

Соглашения отсортированы по убыванию идентификатора: последнее созданное соглашение идет первым.

## Примеры

**Пример.** Код создает активное соглашение и выводит список активных соглашений:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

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
    foreach (Agreement::getActiveList() as $id => $name)
    {
        echo $id, ' — ', $name, "\n";
    }
}
finally
{
    FieldTable::setConsentFields($agreement->getId(), []);
    AgreementTable::delete($agreement->getId());
}
```

Код выведет список активных соглашений установки. Например:

```text
50 — demo_agreement
5 — Согласие с Cookies-файлами
4 — Согласие на обработку персональных данных
3 — Согласие на обработку персональных данных
2 — Согласие на обработку при оформлении заказа
1 — Согласие на обработку персональных данных
```

## Смотрите также

- [Agreement::getTypeNames](get-type-names.md)
- [Agreement::isActive](is-active.md)
