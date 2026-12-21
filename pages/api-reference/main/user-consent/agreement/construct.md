---
title: Создать соглашение Agreement::__construct
description: Конструктор Agreement создает объект и загружает соглашение по идентификатору. При пустом или несуществующем идентификаторе он записывает ошибку, но исключение не бросает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Agreement::__construct` создает объект соглашения, загружает данные соглашения по идентификатору и задает значения для подстановки в текст и подпись.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function __construct($id, array $replace = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор соглашения. `0`, `null` и пустая строка означают, что соглашение не загружается |
| replace | `array` | Значения для подстановки в текст и подпись. По умолчанию — пустой массив |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Конструктор не бросает исключение, если соглашения нет. Вместо исключения он записывает ошибку, которую возвращают методы [getErrors](get-errors.md) и [hasErrors](has-errors.md). Если `$id` пустой, ошибка сообщает, что идентификатор обязателен. Если соглашения с таким идентификатором нет, ошибка сообщает, что соглашение не найдено.

При пустом идентификаторе объект остается с данными по умолчанию: признак активности `ACTIVE = Y` и тип `TYPE = C`. Идентификатор у такого объекта пустой, поэтому [isExist](is-exist.md) возвращает `false`.

Ключа `IS_AGREEMENT_TEXT_HTML` в данных по умолчанию нет, поэтому [isAgreementTextHtml](is-agreement-text-html.md) для незагруженного соглашения возвращает `false`. Значения для подстановки конструктор сохраняет в объекте, даже если соглашение не загрузилось.

## Примеры

**Пример.** Код создает объект с пустым идентификатором и выводит состояние объекта:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);

echo 'id: ', var_export($agreement->getId(), true), "\n";
echo 'hasErrors: ', var_export($agreement->hasErrors(), true), "\n";
echo 'error: ', $agreement->getErrors()[0]->getMessage(), "\n";
echo 'data: ', json_encode($agreement->getData(), JSON_UNESCAPED_UNICODE), "\n";
echo 'html: ', var_export($agreement->isAgreementTextHtml(), true), "\n";
```

Код выведет:

```text
id: NULL
hasErrors: true
error: Parameter `Agreement ID` required.
data: {"ACTIVE":"Y","TYPE":"C"}
html: false
```

## Смотрите также

- [Agreement::load](load.md)
- [Agreement::setReplace](set-replace.md)
- [Agreement::getData](get-data.md)
