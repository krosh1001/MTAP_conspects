---
tags: [мтап, понятие, лекция7, блок3]
aliases: [Task.WhenAll, Task.WhenAny, Task.WaitAll, Task.WaitAny, Task.Delay, Таймаут, WhenAll, WhenAny]
---

# WhenAll и WhenAny

| Метод | Возвращает | Завершается, когда | Блокирует поток? |
|---|---|---|---|
| `Task.WhenAll(tasks)` | `Task` (или `Task<T[]>`) | завершились **все** задачи | нет (сама задача) |
| `Task.WhenAny(tasks)` | `Task<Task>` — **ту задачу, что завершилась первой** | завершилась **любая** | нет |
| `Task.WaitAll(tasks)` | `void` | все | **да** |
| `Task.WaitAny(tasks)` | `int` — индекс | любая | **да** |

- `WaitAll` ≈ `WhenAll(...).Wait()`, `WaitAny` ≈ `WhenAny(...).Wait()` — синтаксический сахар, блокирующий.
- `WhenAll`/`WhenAny` сами по себе **ничего не ждут** — они возвращают задачу. Ждать её: `await` (неблокирующе) или `.Wait()` (блокирующе).
- `WhenAny` **не отменяет** остальные задачи — они продолжают работать.
- Если задачи возвращают результат, `await Task.WhenAll(tasksOfInt)` вернёт массив `int[]`.
- Если какие-то задачи упали, задача `WhenAll` будет Faulted (дождавшись **всех**). `await` бросит только **одно** из исключений (какое — не гарантировано), все лежат в `whenAllTask.Exception.InnerExceptions`.

## Классика: таймаут через WhenAny
```csharp
var request = SendRequestAsync(token);           // запрос в другой сервис
var budget  = Task.Delay(TimeSpan.FromSeconds(10));

var completed = await Task.WhenAny(request, budget);
if (completed == budget && !request.IsCompleted)
{
    // таймаут: отвечаем клиенту 408; запрос сам НЕ остановился —
    // его нужно отменить через CancellationToken
}
```
`Task.Delay(t)` — задача, которая завершится через время `t`. Асинхронный, неблокирующий аналог `Thread.Sleep`.
Проверять лучше «аккуратно»: `completed == budget && !request.IsCompleted` или `request.IsCompletedSuccessfully`, а не просто `completed == budget`.

## Отмена
`CancellationToken` передают внутрь запроса. Например, токен от `new CancellationTokenSource(timeout)` сам перейдёт в отменённое состояние по истечении таймаута → [[ParallelOptions]].

## Связи
[[Task Parallel Library]] · [[async и await]] · [[CancellationToken]] · [[Parallel.ForEachAsync]] · [[Лекция 7 — Task API и async-await]]
