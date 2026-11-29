---
tags: [мтап, понятие, паттерн, лекция4, лекция5, блок2]
aliases: [Producer consumer, Продюсер-консьюмер, Производитель-потребитель, Consumer, Producer, Воркер]
---

# Producer-consumer

## Участники
- **Producer** (производитель) генерирует задачи или данные. Примеры: сервис, пишущий логи; пользователь, загрузивший PDF. Producer'ов может быть очень много.
- **Consumer** (потребитель, **воркер**) — **ограниченное** число исполнителей, которые обрабатывают поток данных.
- **Связь** — буфер, очередь, шина:
  - в программе — `ConcurrentQueue`, [[Channels и BlockingCollection|каналы]];
  - между сервисами — Kafka, RabbitMQ.

Это паттерн и уровня программы, и **архитектурный** (микросервисы). Проблемы на обоих уровнях одни и те же.

## Требования
1. **Быстрый producer**: по возможности lock-free / non-blocking. Пользователь A не должен ждать, пока загрузит PDF пользователь B.
2. **Заняты все consumer'ы**: за ресурс (ядра, сотрудников) заплачено, простой — это неэффективность.
3. **Соблюдается паттерн исполнения**:
   - **в порядке постановки** (FIFO);
   - **в порядке готовности к завершению**: пример с Госуслугами — не ждать медленное заявление, стоящее перед тобой, а отправить готовый результат сразу.

## Что делать consumer'у, когда задач нет
| Подход | Как | Минус |
|---|---|---|
| **Polling** | `while (true) { TryDequeue... SpinOnce(); }` | задачи может не быть долго, поток зря крутится и нагружает очередь |
| **Push / сигнал** | уснуть на `Monitor.Wait`, producer будит через `Monitor.Pulse` | сложнее код |

### Polling (SpinWait)
```csharp
void Worker()
{
    var spin = new SpinWait();
    while (true)
    {
        if (queue.TryDequeue(out var n)) { Process(n); spin.Reset(); }
        else spin.SpinOnce();
    }
}
```

### Push через Wait и Pulse
```csharp
void Worker()                                  // consumer
{
    lock (queue)
        while (true)
        {
            if (queue.TryDequeue(out var n)) Process(n);
            else Monitor.Wait(queue);          // отпустить lock и уснуть
        }
}

lock (queue)                                   // producer
{
    queue.Enqueue(task);
    Monitor.Pulse(queue);                      // разбудить одного воркера
}                                              // воркер проснётся только после выхода отсюда
```
Здесь обычная `Queue<T>`: доступ уже защищён `lock`, платить за concurrent-очередь незачем.
Плюс подхода — **обратная связь** от того, кто ставит задачи: воркеров будят ровно тогда, когда есть работа → [[Monitor.Wait и Monitor.Pulse]].

## Дальше
Пул потоков — producer-consumer, где consumer'ы — потоки → [[Thread pool]].

## Связи
[[AutoResetEvent и ManualResetEvent]] · [[SpinWait]] · [[Thread pool]] · [[Лекция 4 — Advanced-синхронизация и producer-consumer]]
