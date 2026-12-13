---
tags: [мтап, понятие, примитив, лекция4, лекция5, блок2]
aliases: [Monitor.Wait, Monitor.Pulse, Monitor.PulseAll, Pulse, Wait/Pulse, PulseAll]
---

# Monitor.Wait и Monitor.Pulse

Механизм [[Monitor]], позволяющий **временно отпустить** блокировку внутри `lock` и дождаться сигнала.

| Метод | Что делает |
|---|---|
| `Monitor.Wait(obj)` | **отпускает** блокировку `obj`, ставит поток в **очередь ожидания** и усыпляет его на этой строке |
| `Monitor.Pulse(obj)` | будит **одного** ожидающего |
| `Monitor.PulseAll(obj)` | будит **всех** ожидающих |

Все три вызываются только **внутри** `lock (obj)`, иначе `SynchronizationLockException`.

## Последовательность (слайд)
```
Consumer                     Producer
Monitor.Enter(lockObj)
  ...полезная работа
Monitor.Wait(lockObj)  ──┐   (блокировка свободна)
  (спит)                 │   Monitor.Enter(lockObj)
                         │     ...кладёт задачу
                         │   Monitor.Pulse(lockObj)
                         └─  Monitor.Exit(lockObj)
  (просыпается, снова владеет lockObj)
  ...продолжает с той же строки
Monitor.Exit(lockObj)
```
- Разбуженный поток продолжит **только после того, как producer выйдет** из `lock`. Повторного `Enter` в коде нет: поток «заходит изнутри» критической секции.
- **Гарантия критической секции сохраняется**: в каждый момент блокировкой владеет один поток. Противоречия определению `lock` нет.

## Зачем
1. **Временно отпустить блокировку**, например consumer'у, который ждёт задач под `lock`.
2. **Защита от [[Busy waiting]]**: вместо polling'а со [[SpinWait]] воркер спит и получает **обратную связь** от producer'а. Задачи появились — воркера будят, иначе он не тратит CPU.

## Пример
См. [[Producer-consumer#Push через Wait и Pulse]].

## Pulse или PulseAll
- Поставили одну задачу → `Pulse` (зачем будить всех).
- Поставили много задач → `PulseAll`. Внутри `lock` всё равно работает один поток, остальные дождутся своей очереди.

> [!warning] Pulse до Wait теряется
> У Monitor **нет памяти** сигнала. Если `Pulse` случился, когда никто ещё не ждёт, он просто пропадёт, и поток, позже вызвавший `Wait`, может уснуть навсегда (демо `PulseBeforeWait` в примерах). Поэтому перед `Wait` всегда проверяют **условие** (есть ли задачи в очереди), а не ждут вслепую. `AutoResetEvent`, наоборот, «запоминает» `Set()`.

## Пример на C#
```csharp
var queue = new Queue<int>();
var sync = new object();

// consumer
new Thread(() =>
{
    while (true)
    {
        int item;
        lock (sync)
        {
            while (queue.Count == 0)     // while, а не if: проснулись — проверяем снова
                Monitor.Wait(sync);      // отпускаем lock и спим до Pulse
            item = queue.Dequeue();      // снова владеем lock
        }
        Console.WriteLine(item);         // обработка — вне lock
    }
}) { IsBackground = true }.Start();

// producer
lock (sync)
{
    queue.Enqueue(42);
    Monitor.Pulse(sync);                 // разбудить одного ждущего
}                                        // он продолжит только после выхода отсюда
```

## Связи
[[Monitor]] · [[Producer-consumer]] · [[AutoResetEvent и ManualResetEvent]] · [[Thread pool]] · [[Лекция 4 — Advanced-синхронизация и producer-consumer]]
