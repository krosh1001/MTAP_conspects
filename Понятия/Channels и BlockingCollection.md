---
tags: [мтап, понятие, лекция5, блок2]
aliases: [Channels, Каналы, BlockingCollection, System.Threading.Channels]
---

# Channels и BlockingCollection

Готовые реализации «связи» в [[Producer-consumer]] на C#. На лекции — обзорно («остались за кадром»), разобраться можно самостоятельно, понимая общий подход.

## BlockingCollection
Обёртка над потокобезопасной коллекцией: consumer **блокируется** на взятии, пока элементов нет, а producer может блокироваться, если коллекция заполнена до предела.

## Channels (`System.Threading.Channels`)
Появились относительно недавно, удобнее для producer-consumer. Из документации Microsoft (слайд):
- реализация модели producer/consumer: producers **асинхронно** производят данные, consumers **асинхронно** потребляют;
- данные передаются через очередь FIFO;
- канал сам управляет синхронизацией;
- через опции создания настраивается:
  - сколько элементов можно хранить (bounded/unbounded);
  - что делать при переполнении (ждать, выбрасывать);
  - один или много producer'ов и consumer'ов.

Ссылка: https://learn.microsoft.com/en-us/dotnet/core/extensions/channels

## Связи
[[Producer-consumer]] · [[Concurrent-коллекции]] · [[Thread pool]] · [[Лекция 5 — Thread pool и data parallelism]]
