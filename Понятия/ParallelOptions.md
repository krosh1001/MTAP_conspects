---
tags: [мтап, понятие, лекция5, блок2]
aliases: [MaxDegreeOfParallelism, TaskScheduler, Степень параллелизма, Graceful shutdown]
---

# ParallelOptions

Опции, которые есть у `Parallel.Invoke`, `Parallel.For`, `Parallel.ForEach` (и аналогов в других библиотеках).

## MaxDegreeOfParallelism
Ограничивает, сколько действий выполняется **одновременно**. Обязательно уметь им управлять:
- **чтобы не убить себя**: не хотим 100% CPU на сервере или временно притормаживаем при баге;
- **чтобы не убить чужой сервис**: если внутри действий ходим по сети в БД или другой сервис, без ограничения получится DoS/DDoS собственными руками.

## CancellationToken
**Сигнал на остановку** снаружи — для мягкой остановки (*graceful shutdown*).
- Альтернатива грубому `Thread.Abort` (убийство потока снаружи, `ThreadAbortException` посреди кода — сейчас запрещено) → [[Thread и Task]].
- По сути это «флажок», который код сам проверяет в цикле: пора заканчивать — выходим.
- На сигнал можно не реагировать, но лучше реагировать: иначе создадите себе проблемы.
- Останавливают через `CancellationTokenSource.Cancel()`. Подробно — на лекции 8 → [[CancellationToken]].

## TaskScheduler
Управляет тем, **как задачи раскладываются** на исполнение: по одному, пачками, в каком порядке. Близко к [[Partitioners]].

## Пример на C#
```csharp
using var cts = new CancellationTokenSource();
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 4,        // не больше 4 итераций одновременно
    CancellationToken = cts.Token,     // мягкая остановка снаружи
};
try
{
    Parallel.For(0, 1_000_000, options, i => Process(i));
}
catch (OperationCanceledException)     // cts.Cancel() → новые итерации не стартуют
{
    Console.WriteLine("Остановлено");
}
```

## Связи
[[Parallel.Invoke]] · [[Parallel.For и Parallel.ForEach]] · [[Parallel.ForEachAsync]] · [[Partitioners]] · [[CancellationToken]] · [[Лекция 5 — Thread pool и data parallelism]]
