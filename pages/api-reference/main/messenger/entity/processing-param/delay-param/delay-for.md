---
title: Создать параметр с задержкой на интервал DelayParam::delayFor
description: Статический метод DelayParam::delayFor создает параметр отправки с задержкой, заданной интервалом DateInterval.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DelayParam::delayFor` создает параметр отправки с задержкой, заданной интервалом `\DateInterval`. Метод переводит интервал в секунды и передает их в конструктор [__construct](construct.md).

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam`:

```php
public static function delayFor(\DateInterval $interval): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| interval\* | `\DateInterval` | Задает интервал задержки, например `new \DateInterval('PT1H')` для одного часа |

## Возвращаемое значение

Метод возвращает объект `DelayParam`. Свойство `delay` содержит длину интервала в секундах.

## Особенности

- Метод считает длину интервала от текущего момента в часовом поясе UTC. Для интервала в месяцах и годах число секунд зависит от даты вызова.
- Для интервала с признаком `invert` метод возвращает отрицательную задержку. Задержка `0` и меньше обработку не откладывает, и сообщение доступно обработчику сразу после отправки.
- Метод считает секунды в момент вызова, а время доступности отсчитывается от момента отправки. Если между вызовом и отправкой прошло время, сообщение станет доступно обработчику на столько же позже.

## Примеры

**Пример.** Код создает параметр с задержкой на один час и выводит задержку в секундах:

```php
<?php
use Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$param = DelayParam::delayFor(new \DateInterval('PT1H'));

echo $param->delay;
```

Код выведет `3600`.

## Смотрите также

- [DelayParam::__construct](construct.md)
- [DelayParam::delayUntil](delay-until.md)
- [AbstractMessage::send](../../abstract-message/send.md)
