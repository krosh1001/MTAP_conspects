---
tags: [мтап, понятие, лекция5, блок2]
aliases: [Parallel Invoke, Класс Parallel]
---

# Parallel.Invoke

Самый простой способ параллельно вызвать несколько действий:
```csharp
Parallel.Invoke(
    () => DoA(),
    () => DoB(),
    () => DoC());
```
- Действия выполняются на потоках [[Thread pool|пула]]: вся «машинерия» менеджмента потоков уже зашита внутрь.
- Мы выступаем **producer'ом**: создаём кучу работы, а библиотека раскладывает её так, чтобы загрузить все ядра. Про параллелизм можно не думать — дефолтные настройки обычно нормальные.
- Возвращает управление, когда **все** действия завершились.

## С опциями
```csharp
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 1,
    CancellationToken = CancellationToken.None,
    TaskScheduler = TaskScheduler.Default
};
try
{
    Parallel.Invoke(options, actions);
}
catch (AggregateException e)          // а не ArgumentException/InvalidOperationException!
{
    foreach (var inner in e.InnerExceptions)
        Console.WriteLine(inner.GetType());
}
```
→ [[ParallelOptions]], [[AggregateException]].

## Связи
[[Parallel.For и Parallel.ForEach]] · [[Data parallelism и task parallelism]] · [[Лекция 5 — Thread pool и data parallelism]]
