---
tags: [мтап, понятие, лекция6, блок3]
aliases: [ContinueWith, TaskContinuationOptions, Continuation, Продолжение, OnlyOnRanToCompletion, OnlyOnFaulted, OnlyOnCanceled]
---

# ContinueWith и TaskContinuationOptions

## ContinueWith
Создаёт **новую задачу (continuation)**, которая запустится после завершения предыдущей (antecedent). Предыдущая задача передаётся параметром.
```csharp
var taskA = Task.Run(() => 1 + 2);
var taskB = taskA.ContinueWith(a => a.Result + 3);   // a == taskA
Console.WriteLine(taskB.Result);                      // 6
```

> [!warning] Поток может смениться
> `taskA` и её продолжение могут выполняться на **разных** потоках пула: пулу всё равно, где исполнять задачу. Здесь это безобидно, но в `async/await` это источник багов (данные, привязанные к потоку; `lock`) → [[async и await]].

## Без опций продолжение выполняется ВСЕГДА
Даже если предыдущая задача упала или отменена. Тогда `a.Result` внутри продолжения бросит `AggregateException`, и само продолжение станет **Faulted**.

## TaskContinuationOptions
| Опция | Продолжение выполнится, если предыдущая… |
|---|---|
| `OnlyOnRanToCompletion` | завершилась успешно |
| `OnlyOnFaulted` | упала с исключением |
| `OnlyOnCanceled` | была отменена |
| `NotOnRanToCompletion` / `NotOnFaulted` / `NotOnCanceled` | всё, кроме указанного |
| `AttachedToParent` | (+) присоединить продолжение к родительской задаче → [[Дочерние задачи]] |

**Если условие не выполнено, продолжение не запускается и получает статус `Canceled`.** Если на нём сделать `Wait()`/`.Result`, вылетит `AggregateException` (внутри `TaskCanceledException`).

Пример с лекции:
```csharp
var completedTask = Task.FromResult(42);
var failedTask    = Task.FromException(new InvalidOperationException());
var cancelledTask = Task.FromCanceled(new CancellationTokenSource(0).Token);

var c1 = completedTask.ContinueWith(_ => { }, TaskContinuationOptions.OnlyOnCanceled);
var c2 = failedTask   .ContinueWith(_ => { }, TaskContinuationOptions.OnlyOnCanceled);
var c3 = cancelledTask.ContinueWith(_ => { }, TaskContinuationOptions.OnlyOnCanceled);
// c1: Canceled (не выполнилось), c2: Canceled (не выполнилось), c3: RanToCompletion (выполнилось)
```

## Перевод денег на ContinueWith — «лапша»
```csharp
var decreaseTask = ensureAccessTask
    .ContinueWith(_ => CheckMoney(),  TaskContinuationOptions.OnlyOnRanToCompletion)
    .ContinueWith(_ => DecreaseVasya(), TaskContinuationOptions.OnlyOnRanToCompletion);

var toPetya = decreaseTask.ContinueWith(_ => AddPetya(), TaskContinuationOptions.OnlyOnRanToCompletion);
var toSasha = decreaseTask.ContinueWith(_ => AddSasha(), TaskContinuationOptions.OnlyOnRanToCompletion);
toPetya.Wait(); toSasha.Wait();
```
Работает (два зачисления параллельно), но читать тяжело. Это предпосылка появления `async/await`. Сейчас `ContinueWith` используют в основном для хитрых случаев со связью родитель–ребёнок.

## Связи
[[Task Parallel Library]] · [[Статусы задач]] · [[Дочерние задачи]] · [[async и await]] · [[Лекция 6 — PLINQ и Task Parallel Library]]
