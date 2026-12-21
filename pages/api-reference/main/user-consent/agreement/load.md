---
title: Загрузить соглашение Agreement::load
description: Метод Agreement::load загружает данные соглашения из базы данных и переключает объект на язык соглашения. Если соглашения нет, метод записывает ошибку и возвращает false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод загружает данные соглашения из таблицы `b_consent_agreement` по идентификатору. После загрузки объект работает с языком соглашения из поля `LANGUAGE_ID`: для стандартного соглашения из языковых файлов приходят текст и подпись.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function load($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор соглашения |

## Возвращаемое значение

Метод возвращает `true`, если данные загружены, и `false`, если идентификатор пустой или соглашения с таким идентификатором нет.

## Особенности

Метод не бросает исключение. При пустом идентификаторе он записывает ошибку о том, что идентификатор обязателен, при отсутствии соглашения — ошибку о том, что соглашение не найдено.

Коллекцию ошибок метод не очищает: ошибки предыдущих вызовов остаются в объекте, пока их не сбросит [save](save.md). Поэтому [hasErrors](has-errors.md) после неудачной загрузки возвращает `true` и после удачной.

Идентификатор объекта метод сбрасывает в начале вызова. Если загрузка не удалась, [getId](get-id.md) возвращает `null`, а данные остаются теми, что были до вызова.

Признак HTML-текста метод не пересчитывает: его обновляют конструктор и [setData](set-data.md). Если вызвать `load` на объекте, который создан с пустым идентификатором, [isAgreementTextHtml](is-agreement-text-html.md) останется `false` даже для соглашения с HTML-текстом.

## Примеры

**Пример.** Код создает соглашение, загружает его в новый объект и показывает результат загрузки с пустым идентификатором:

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
$id = $agreement->getId();

try
{
    $loaded = new Agreement(0);
    echo 'load: ', var_export($loaded->load($id), true), "\n";
    echo 'загружено то же соглашение: ', var_export($loaded->getId() === $id, true), "\n";

    echo 'load пустого: ', var_export($loaded->load(0), true), "\n";
    foreach ($loaded->getErrors() as $error)
    {
        echo 'error: ', $error->getMessage(), "\n";
    }
    echo 'id после ошибки: ', var_export($loaded->getId(), true), "\n";
}
finally
{
    FieldTable::setConsentFields($id, []);
    AgreementTable::delete($id);
}
```

Код выведет:

```text
load: true
загружено то же соглашение: true
load пустого: false
error: Parameter `Agreement ID` required.
error: Parameter `Agreement ID` required.
id после ошибки: NULL
```

Ошибка выводится дважды: первую записал конструктор, когда получил пустой идентификатор, вторую — метод `load`.

## Смотрите также

- [Agreement::__construct](construct.md)
- [Agreement::getId](get-id.md)
- [Agreement::getErrors](get-errors.md)
