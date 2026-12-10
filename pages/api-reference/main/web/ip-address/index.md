---
title: IpAddress — работа с IP-адресами и подсетями
description: Класс Bitrix\Main\Web\IpAddress хранит IP-адрес, определяет его по имени хоста или URI, проверяет, частный ли адрес, входит ли он в подсеть IPv4, и переводит адрес в число или запись CIDR.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `IpAddress` нужен, когда код принимает IP-адрес или имя хоста извне и должен решить, что с ним делать. Например, проверить, что адрес не ведет во внутреннюю сеть, или найти адрес в списке подсетей.

Ядро использует класс в нескольких местах:

- [HttpClient](../http-client/index.md) с запретом [setPrivateIp](../http-client/set-private-ip.md) определяет адрес хоста методом [createByUri](create-by-uri.md) и отклоняет запрос, если [isPrivate](is-private.md) вернул `true`,
- менеджер геолокации ищет адрес посетителя в заголовке `X-Forwarded-For` и берет первый адрес, для которого [isIPv4](is-ipv4.md) вернул `true`, а [isPrivate](is-private.md) — `false`.

Для кеша менеджер геолокации группирует адреса по подсетям методами [toRange](to-range.md) и [matchRange](match-range.md). Клиент может подделать заголовок `X-Forwarded-For`, поэтому такой адрес подходит для выбора региона, но не для проверки доступа. Свой обработчик геолокации может проверить адрес методом [matchRange](match-range.md), пример есть в статье [Геолокация](../../../../advanced/geolocation.md#custom-handler).

Класс не проверяет адрес при создании. Объект можно создать из любой строки, а методы проверки покажут, корректный ли это адрес.

Методы [matchRange](match-range.md), [toUnsigned](to-unsigned.md) и [toRange](to-range.md) работают только с IPv4.

Объект можно привести к строке, магический метод `__toString` возвращает то же, что [get](get.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект из строки с IP-адресом | |
| [createByName](create-by-name.md) | Создает объект по имени хоста | |
| [createByUri](create-by-uri.md) | Создает объект по хосту из URI | |
| [get](get.md) | Возвращает адрес строкой | |
| [isPrivate](is-private.md) | Проверяет, что адрес частный, служебный или некорректный | |
| [isIPv4](is-ipv4.md) | Проверяет, что адрес в формате IPv4 | |
| [matchRange](match-range.md) | Проверяет, что адрес IPv4 входит в подсеть | |
| [toUnsigned](to-unsigned.md) | Возвращает адрес IPv4 беззнаковым числом в строке | |
| [toRange](to-range.md) | Возвращает подсеть адреса IPv4 в записи CIDR | |

## Смотрите также

- [HttpClient::setPrivateIp](../http-client/set-private-ip.md)
- [Uri](../uri/index.md)
- [Геолокация](../../../../advanced/geolocation.md)
