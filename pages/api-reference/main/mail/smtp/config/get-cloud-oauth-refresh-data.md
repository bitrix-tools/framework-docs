---
title: Получить данные обновления облачного OAuth-токена Config::getCloudOAuthRefreshData
description: Метод Config::getCloudOAuthRefreshData возвращает объект с данными для обновления OAuth-токена в облаке или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getCloudOAuthRefreshData` возвращает данные, по которым в облаке обновляют истекший OAuth-токен.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getCloudOAuthRefreshData(): ?CloudOAuthRefreshData
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Mail\Smtp\CloudOAuthRefreshData` или `null`, если данные не записывали.

Объект `CloudOAuthRefreshData` раскрывает два свойства.

#|
|| Свойство | Описание ||
|| uid<br>`string` | Идентификатор ящика, для которого обновляют токен ||
|| expires<br>`int` | Срок действия токена в секундах ||
|#

## Особенности

Данные заполняет класс `Bitrix\Main\Mail\Smtp\OAuthConfigPreparer`, когда готовит OAuth-конфигурацию в облаке. В обычной установке метод возвращает `null`.

## Примеры

**Пример.** Код проверяет пустое значение, затем записывает данные и выводит их свойства:

```php
<?php
use Bitrix\Main\Mail\Smtp\CloudOAuthRefreshData;
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();

var_dump($config->getCloudOAuthRefreshData());

$config->setCloudOAuthRefreshData(new CloudOAuthRefreshData('demo@example.ru', 3600));

echo $config->getCloudOAuthRefreshData()->uid, PHP_EOL;
echo $config->getCloudOAuthRefreshData()->expires, PHP_EOL;
```

Код выведет:

```text
NULL
demo@example.ru
3600
```

## Смотрите также

- [setCloudOAuthRefreshData](set-cloud-oauth-refresh-data.md)
- [getPassword](get-password.md)
