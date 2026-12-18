---
title: Задать данные обновления облачного OAuth-токена Config::setCloudOAuthRefreshData
description: Метод Config::setCloudOAuthRefreshData записывает объект с данными для обновления OAuth-токена в облаке и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setCloudOAuthRefreshData` записывает данные, по которым в облаке обновляют истекший OAuth-токен. Данные хранятся объектом `Bitrix\Main\Mail\Smtp\CloudOAuthRefreshData`.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setCloudOAuthRefreshData(?CloudOAuthRefreshData $data): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `\Bitrix\Main\Mail\Smtp\CloudOAuthRefreshData` | Объект с идентификатором ящика и сроком действия токена. `null` сбрасывает записанное значение |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Значение записывает класс `Bitrix\Main\Mail\Smtp\OAuthConfigPreparer`, когда готовит OAuth-конфигурацию в облаке. В обычной установке данные не заполняются.

Метод принимает `null` и очищает записанные данные.

## Примеры

**Пример.** Код записывает данные обновления и проверяет, что сохранен тот же объект:

```php
<?php
use Bitrix\Main\Mail\Smtp\CloudOAuthRefreshData;
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$data = new CloudOAuthRefreshData('demo@example.ru', 3600);
$result = $config->setCloudOAuthRefreshData($data);

var_dump($result === $config);
var_dump($config->getCloudOAuthRefreshData() === $data);
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [getCloudOAuthRefreshData](get-cloud-oauth-refresh-data.md)
- [getIsOauth](get-is-oauth.md)
