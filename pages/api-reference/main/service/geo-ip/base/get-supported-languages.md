---
title: Получить языки обработчика Base::getSupportedLanguages
description: Метод Base::getSupportedLanguages возвращает коды языков, на которых обработчик геолокации возвращает названия. Базовый класс возвращает пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getSupportedLanguages` возвращает коды языков, на которых обработчик возвращает названия мест — страны, региона, города.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function getSupportedLanguages()
```

## Возвращаемое значение

Метод возвращает массив кодов языков, например `['en', 'ru']`. Базовый класс возвращает пустой массив.

| Обработчик | Языки |
| --- | --- |
| `GeoIP2` | `de`, `en`, `es`, `fr`, `ja`, `pt-BR`, `ru`, `zh-CN` |
| `MaxMind` | `de`, `en`, `es`, `fr`, `ja`, `pt-BR`, `ru`, `zh-CN` |
| `Extension` | `en` |
| `SypexGeo` | `en`, `ru` |

## Особенности

Если вызов [Manager::getDataResult](../manager/get-data-result.md) передал непустой язык, `Manager` пропускает обработчики, у которых этого языка нет в списке. Обработчик, который не переопределил метод, участвует только в вызовах без языка.

## Примеры

**Пример.** Код выводит языки каждого обработчика:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $handler)
{
    echo $handler->getTitle() . ': ' . implode(', ', $handler->getSupportedLanguages()) . "\n";
}
```

На сайте с настройками геолокации после установки и русским языком интерфейса код выведет:

```text
GeoIP2: de, en, es, fr, ja, pt-BR, ru, zh-CN
Расширение GeoIP: en
Sypex Geo: en, ru
MaxMind: de, en, es, fr, ja, pt-BR, ru, zh-CN
```

## Смотрите также

- [Base::getDataResult](get-data-result.md)
- [Base::getProvidingData](get-providing-data.md)
- [Manager::getDataResult](../manager/get-data-result.md)
