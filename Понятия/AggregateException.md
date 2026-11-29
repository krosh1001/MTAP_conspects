---
tags: [мтап, понятие, лекция5, блок2]
aliases: [Aggregate exception, InnerExceptions, Исключения в Parallel]
---

# AggregateException

При вызове `Parallel.*` исключения из действий **не выбрасываются как есть**. Они **заворачиваются** в общий `AggregateException`.

```csharp
try
{
    Parallel.Invoke(
        () => throw new ArgumentException(),
        () => throw new InvalidOperationException(),
        () => Console.WriteLine(3));
}
catch (ArgumentException) { }          // ❌ не поймается
catch (InvalidOperationException) { }  // ❌ не поймается
catch (AggregateException e)           // ✅ вот что прилетит
{
    foreach (var inner in e.InnerExceptions)
        Console.WriteLine(inner.GetType()); // ArgumentException, InvalidOperationException
}
```
- Внутри `InnerExceptions` лежат **все** исключения, реально выброшенные параллельными действиями (их может быть несколько).
- Так происходит практически всегда, когда вызываем `Parallel.что-то`.
- В `Parallel.For/ForEach` исключение ещё и **прерывает** весь цикл, как `Stop` → [[Parallel.For и Parallel.ForEach#Исключения]].

> То же самое с задачами: `task.Wait()`/`.Result` бросают `AggregateException`, а `await` и `GetAwaiter().GetResult()` — исходное исключение. `Flatten()` и `Handle()` → [[Исключения в задачах]].

## Связи
[[Parallel.Invoke]] · [[Parallel.For и Parallel.ForEach]] · [[Лекция 5 — Thread pool и data parallelism]]
