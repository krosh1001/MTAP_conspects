---
tags: [мтап, понятие, лекция8, блок4]
aliases: [ForEachAsync, Асинхронный Parallel.ForEach]
---

# Parallel.ForEachAsync

**Параллельная обработка коллекции, где тело — `async`-лямбда.** Появился в .NET 6.

Раньше передать `async`-лямбду в `Parallel.ForEach` было нельзя: внутри нужен `await`, а для этого лямбда должна быть `async`. `Parallel.ForEach` такую лямбду не ждёт: `async void`, задача «убегает».

## Замена трюка с семафором
Трюк лектора с прошлой лекции: `SemaphoreSlim(10)` + `Task.Run` без `await` + в конце забрать все 10 мест → [[async и await#Трюк лектора — ограничение параллелизма без списка задач]].
`Parallel.ForEachAsync` — **сахар** для той же конструкции:
```csharp
await Parallel.ForEachAsync(
    items,
    new ParallelOptions { MaxDegreeOfParallelism = 10, CancellationToken = token },
    async (item, ct) =>
    {
        await ProcessAsync(item, ct);   // внутри можно await
    });
```
Проверено ✅: 20 элементов, `MaxDegreeOfParallelism = 3`, внутри `await Task.Delay` — одновременно выполнялось не больше **3**.
Опции те же → [[ParallelOptions]], [[CancellationToken]].

## Почему не Task.WhenAll
Вопрос с прошлой лекции: почему бы не создать кучу задач и не вызвать `WhenAll`?
- `WhenAll` получает **уже созданные** задачи. Если последовательность ленивая (`Select` без `ToArray`), он перечислит её и **запустит все сразу**.
- Параллелизм не ограничен: 10 000 сетевых запросов одновременно → DoS своими руками.
- Семафор / `ForEachAsync` запускают задачи **лениво**, не больше N одновременно.

Код лектора взят из реального обработчика заданий: на каждое нужно сходить по сети, и больше 10 одновременно нельзя.

## Связи
[[Parallel.For и Parallel.ForEach]] · [[WhenAll и WhenAny]] · [[Асинхронная блокировка]] · [[Лекция 8 — Advanced async]]
