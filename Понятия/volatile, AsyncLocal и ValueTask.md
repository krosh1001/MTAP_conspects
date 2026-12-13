---
tags: [мтап, понятие, лекция8, блок4]
aliases: [volatile, AsyncLocal, ValueTask, Что изучать дальше]
---

# volatile, AsyncLocal и ValueTask — что дальше

Слайд «Что дальше?» лекции 8. На курсе подробно **не разбирали**: это темы для самостоятельного изучения. По словам лектора, материала курса хватит «до уровня сеньора».

## volatile
Ключевое слово C#: особые указания компилятору и процессору. Нельзя оптимизировать чтения и записи поля (кэшировать в регистре, переставлять), ставятся **барьеры памяти**.
- Встречается во внутренностях [[ConcurrentDictionary и striped locking|ConcurrentDictionary]] и `SemaphoreSlim`: где нет `Interlocked`, нужен `volatile`.
- Нужен редко. Материалов мало, и трактуют его по-разному, хотя документация однозначна.
```csharp
private volatile bool stop;   // другой поток гарантированно увидит запись stop = true
```

## AsyncLocal
Способ сохранить данные **сквозь `await`**, хотя потоки при этом меняются. `[ThreadStatic]` и `ThreadLocal` после `await` теряются, потому что продолжение выполняет другой поток → [[async и await#Поток после await может смениться]]. Подробно — лекция 9.
```csharp
static readonly AsyncLocal<string> requestId = new();
requestId.Value = "42";
await Task.Delay(100);              // поток сменился
Console.WriteLine(requestId.Value); // всё ещё "42"
```

## ValueTask
**Оптимизация** накладных расходов: `Task` — объект в куче, async-метод — машина состояний. Полезен, когда метод **чаще завершается синхронно**.
Классика лектора: метод берёт значение из локального кэша (90 % попаданий — синхронно, просто словарь) и только при промахе идёт по сети в БД.
```csharp
ValueTask<User> GetUserAsync(int id) =>
    cache.TryGetValue(id, out var u) ? new ValueTask<User>(u)   // без выделения Task
                                     : new ValueTask<User>(LoadFromDbAsync(id));
```
Ограничение: `ValueTask` нельзя `await`'ить дважды.

## Связи
[[async и await]] · [[Атомарность чтения и записи]] · [[Лекция 8 — Advanced async]]
