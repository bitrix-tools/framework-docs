---
title: Получить данные соглашения Agreement::getData
description: Метод Agreement::getData возвращает данные соглашения массивом — поля записи таблицы b_consent_agreement или данные по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает данные, с которыми работает объект: поля соглашения из таблицы `b_consent_agreement` или значения, заданные через [setData](set-data.md) и [mergeData](merge-data.md). Компонент `bitrix:main.userconsent.request` берет из них служебный код соглашения, чтобы проверить запрос сохранения.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getData()
```

## Возвращаемое значение

Метод возвращает массив полей соглашения. У загруженного соглашения это поля записи таблицы `b_consent_agreement`:

#|
|| Ключ | Описание ||
|| `ID` | Идентификатор соглашения ||
|| `CODE` | Символьный код соглашения ||
|| `DATE_INSERT` | Дата создания ||
|| `ACTIVE` | Признак активности: `Y` или `N` ||
|| `NAME` | Название соглашения ||
|| `TYPE` | Тип соглашения: `C` или `S` ||
|| `LANGUAGE_ID` | Язык стандартного соглашения ||
|| `DATA_PROVIDER` | Код провайдера данных ||
|| `AGREEMENT_TEXT` | Текст собственного соглашения ||
|| `LABEL_TEXT` | Подпись к флажку собственного соглашения ||
|| `SECURITY_CODE` | Служебный код соглашения ||
|| `USE_URL` | Признак внешней ссылки: `Y` или `N` ||
|| `URL` | Адрес внешнего текста соглашения ||
|| `IS_AGREEMENT_TEXT_HTML` | Признак HTML-разметки текста: `Y` или `N` ||
|#

## Особенности

У незагруженного объекта метод возвращает данные по умолчанию: `ACTIVE = Y` и `TYPE = C`. Остальных ключей в массиве нет.

Метод возвращает копию массива, менять данные через него нельзя: изменения делают методами [setData](set-data.md) и [mergeData](merge-data.md).

Ключа `FIELDS` в данных соглашения нет: поля хранятся в отдельной таблице, их возвращает [getFieldValues](get-field-values.md).

## Примеры

**Пример.** Код создает объект с пустым идентификатором и выводит данные по умолчанию:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);

echo json_encode($agreement->getData(), JSON_UNESCAPED_UNICODE);
```

Код выведет `{"ACTIVE":"Y","TYPE":"C"}`.

## Смотрите также

- [Agreement::setData](set-data.md)
- [Agreement::mergeData](merge-data.md)
- [Agreement::getFieldValues](get-field-values.md)
