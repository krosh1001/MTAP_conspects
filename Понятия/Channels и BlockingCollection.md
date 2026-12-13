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

## Пример на C#
```csharp
// Channel: асинхронный producer-consumer, ограниченная очередь на 100 элементов
var channel = Channel.CreateBounded<int>(100);   // using System.Threading.Channels

var producer = Task.Run(async () =>
{
    for (var i = 0; i < 10; i++)
        await channel.Writer.WriteAsync(i);       // очередь полна → асинхронно ждём
    channel.Writer.Complete();                    // «больше ничего не будет»
});

await foreach (var item in channel.Reader.ReadAllAsync())   // пусто → асинхронно ждём
    Console.WriteLine(item);                                // 0..9 по порядку (FIFO)

// BlockingCollection: то же самое, но с блокировкой потока
using var queue = new BlockingCollection<int>(boundedCapacity: 100);
var p = Task.Run(() => { for (var i = 0; i < 10; i++) queue.Add(i); queue.CompleteAdding(); });
foreach (var item in queue.GetConsumingEnumerable())        // поток спит, пока пусто
    Console.WriteLine(item);
```
`ReadAllAsync` → [[IAsyncEnumerable и await foreach]].

## Связи
[[Producer-consumer]] · [[Concurrent-коллекции]] · [[Thread pool]] · [[Лекция 5 — Thread pool и data parallelism]]
