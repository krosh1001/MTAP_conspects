---
tags: [мтап, понятие, лекция5, лекция8, блок4]
aliases: [CancellationTokenSource, Токен отмены, Отмена задач, OperationCanceledException, TaskCanceledException, ThrowIfCancellationRequested, IsCancellationRequested, CreateLinkedTokenSource, Token.Register]
---

# CancellationToken — отмена

**Сигнал «пора заканчивать», который передают внутрь потока, задачи или метода.** Мягкая альтернатива `Thread.Abort`. Тот бросал `ThreadAbortException` в любом месте кода, и заглушить его было нельзя: исключение всё равно летело дальше → [[Thread и Task]].

По сути это «умный булев флажок». Такой механизм есть во всех языках, а если нет — его пишут сами.

## Две части
- **`CancellationTokenSource`** — **пульт**: у него вызывают `Cancel()`. Создаёт тот, кто решает отменить. `IDisposable` — оборачиваем в `using`.
- **`CancellationToken`** (`cts.Token`) — **флажок**: только читать. Его передают внутрь.

```csharp
using var cts = new CancellationTokenSource();
var task = HandleAsync(cts.Token);   // токен — параметром метода
cts.Cancel();                        // сигнал снаружи
```

## Как реагировать внутри
```csharp
// мягко: проверили флаг и вышли сами
if (token.IsCancellationRequested) return;

// жёстко: бросить OperationCanceledException
token.ThrowIfCancellationRequested();
```
Исключение — обычный `OperationCanceledException`, его можно поймать в `catch`.

> [!important] Токен сам ничего не останавливает
> Передать токен в метод или задачу — только **предпосылка**. Если код не проверяет токен, отмена ни на что не повлияет: задача спокойно доработает до `RanToCompletion` ✅.
> Лектор считает это плюсом. Вы **сами выбираете точку**, где реагировать, и знаете, что делать с состоянием. Банковский перевод: отмена после проверок (только чтение) безопасна, просто выходим. Отмена посреди записи — решаем сами: откатить как транзакцию, дописать до конца или оставить половину, если код к этому готов.

## Когда нужна отмена
- **Долгие** операции. Отменять сетевой запрос на 1 секунду смысла нет.
- **Итеративные** вычисления (интегралы и т.п.): раз в N итераций проверяем, нужен ли ещё результат.
- **Классика — сетевой запрос.** Клиент выставил таймаут 10 с и бросил запрос. Он свои ресурсы освободил, а сервер продолжает тратить CPU на ответ, который никому не нужен. Поэтому HTTP-библиотеки передают токен с запросом, и сервер берёт его из объекта запроса и прокидывает дальше. Это **обратная связь с клиентом**.
- Пример лектора — распределённая БД: клиент записал полгигабайта и бросил. Дописывать (ресурсы впустую), удалять (не каждая структура умеет) или оставить порченые данные? Без токена даже не узнать, что запись больше никому не нужна.

Токен принимают почти все библиотечные async-методы: `Task.Delay(ms, token)`, `File.ReadAllTextAsync(path, token)`, HTTP-клиенты. У синхронных быстрых методов (`int.Parse`) токена нет — отменять нечего.

## Статус задачи — Faulted или Canceled
Проверено запуском ✅:

| Как запущено | Статус | `Wait()` | `Wait(token)` | `await` |
|---|---|---|---|---|
| `new Task(f)` **без** токена, внутри `ThrowIfCancellationRequested` | **Faulted** | `AggregateException` → `OperationCanceledException` | `AggregateException` | `OperationCanceledException` |
| `new Task(f, token)` / `Task.Run(f, token)`, тот **же** токен | **Canceled** | `AggregateException` → `TaskCanceledException` | **`OperationCanceledException`** | `TaskCanceledException` |
| `Task.Run(f, tokenA)`, внутри бросили по **другому** `tokenB` | **Faulted** | `AggregateException` | | |
| `async`-метод бросил `OperationCanceledException` (любой) | **Canceled** | `AggregateException` → `TaskCanceledException` | | `OperationCanceledException` |
| токен отменён **до** старта `Task.Run(f, token)` | **Canceled**, тело не выполнится | `AggregateException` | | |

- Токен в конструкторе задачи нужен, чтобы TPL **отличил** намеренную отмену (`Canceled`) от ошибки (`Faulted`). Без него придётся рыться в исключениях.
- `Task.Delay(ms, token)` при отмене бросает `TaskCanceledException` — наследника `OperationCanceledException`, поэтому `catch (OperationCanceledException)` ловит оба.

> [!warning] Уточнение — откуда OperationCanceledException у Wait(token)
> На лекции: «передали токен и в `Wait` — связь заметили, и вылетело настоящее исключение, не `AggregateException`». Лектор назвал это хитрым вопросом для собеседования: `Wait` **не всегда** заворачивает в `AggregateException`.
> Как на самом деле (проверено ✅): `Wait(token)` отменяет **само ожидание**. Никакой «связи» с токеном задачи нет:
> - задача `Canceled` и переданный в `Wait` токен отменён → `OperationCanceledException`, даже если это **другой** отменённый токен;
> - тот же `Wait` с неотменённым токеном → обычный `AggregateException`;
> - задача ещё **бежит**, а токен отменили → `Wait` бросит `OperationCanceledException`, а задача останется `Running`: прервалось ожидание, не работа;
> - задача завершилась успешно → `Wait(cancelledToken)` просто вернётся.

## Таймаут
```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));  // сам отменится через 5 с
await HandlerAsync(cts.Token);    // через ~5 с вылетит TaskCanceledException
// то же: cts.CancelAfter(TimeSpan.FromSeconds(5));
```
Таймаут сетевого запроса — это и есть отложенный `Cancel`. Альтернатива на задачах — `WhenAny(request, Task.Delay(t))` → [[WhenAll и WhenAny]].

## Связанные токены
```csharp
using var first  = new CancellationTokenSource(TimeSpan.FromSeconds(5));
using var second = new CancellationTokenSource(TimeSpan.FromSeconds(30));
using var combined = CancellationTokenSource.CreateLinkedTokenSource(first.Token, second.Token);
```
- `combined` срабатывает, как только сработал **любой** из исходных (логическое ИЛИ).
- Обратно не работает: `combined.Cancel()` **не** отменяет `first` и `second` ✅.
- Какой именно сработал, по `combined` не узнать. Нужно — храним исходные и проверяем их.
- Пример: таймаут клиента + общий таймаут сервера / остановка приложения.

## Register — колбэк на отмену
```csharp
using var reg = cts.Token.Register(() => Console.WriteLine("Canceled!"));
cts.Cancel();   // выполнит колбэки СИНХРОННО и только потом вернётся
```
Проверено ✅:
- `Cancel()` **ждёт** выполнения всех колбэков в вызывающем потоке.
- Колбэки выполняются в **обратном** порядке регистрации (последний — первым).
- `Register` на уже отменённом токене выполняет колбэк **сразу**.
- Исключение в колбэке вылетит из `Cancel()` в виде `AggregateException`.
- `Register` возвращает `CancellationTokenRegistration` (`IDisposable`): `Dispose` снимает колбэк.

## В ParallelOptions, PLINQ, IAsyncEnumerable
`new ParallelOptions { CancellationToken = token }` → [[ParallelOptions]], `.WithCancellation(token)` → [[PLINQ]], `await foreach (... in source.WithCancellation(token))` → [[IAsyncEnumerable и await foreach]].

## Связи
[[Статусы задач]] · [[Исключения в задачах]] · [[WhenAll и WhenAny]] · [[async и await]] · [[ParallelOptions]] · [[Лекция 8 — Advanced async]]
