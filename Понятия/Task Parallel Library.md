---
tags: [мтап, понятие, лекция6, блок3]
aliases: [TPL, Task, Task.Run, Task.Factory.StartNew, Task.Wait, Task.Result, Задача, Таска]
---

# Task Parallel Library (TPL)

Библиотека .NET для [[Data parallelism и task parallelism|task parallelism]]. Аналоги есть в Java, Go и других языках — подход везде один.

## Task
**Task** — абстракция действия, которое выполняется на [[Thread pool]]:
- её можно **запустить** и **отменить**;
- можно узнать **статус** → [[Статусы задач]];
- можно **декларативно указать зависимость** от других задач → [[ContinueWith и TaskContinuationOptions]], [[Дочерние задачи]], [[WhenAll и WhenAny]].

Цели TPL: максимально эффективно использовать CPU через пул и дать богатый API (ожидание, отмена, продолжения, статусы, исключения, свой scheduler).
Ограничение: пул не знает, сколько стоит ваша задача. Слишком мелкие задачи → [[Thread pool starvation]].

## Создание
```csharp
var t1 = new Task(() => DoWork());          // создана, но НЕ запущена (Created)
t1.Start();                                 // поставлена в пул

var t2 = Task.Run(() => DoWork());          // создать + запустить — самый частый способ
var t3 = Task.Run(() => File.ReadAllText("file.txt")); // Task<string> — с результатом

var t4 = Task.Factory.StartNew(() => DoWork(), TaskCreationOptions.AttachedToParent); // с опциями
```
`Task.Run(f)` ≈ `Task.Factory.StartNew(f, TaskCreationOptions.DenyChildAttach)`.

> [!warning] `new Task` без `Start()`
> Задача остаётся в `Created` навсегда. `Wait()` на ней **зависнет**.

## Ожидание — блокирующее
```csharp
t1.Wait();                  // блокирует поток до терминального статуса
string s = t3.Result;       // блокирует + достаёт результат
t3.GetAwaiter().GetResult(); // тоже блокирует, но исключение «честное»
```
Блокировать поток пула плохо: это ограниченный ресурс → starvation. Неблокирующее ожидание — `await` → [[async и await]].
Исключения: `Wait()`/`.Result` бросают [[AggregateException]] → [[Исключения в задачах]].

## Готовые задачи
| | Статус |
|---|---|
| `Task.CompletedTask` | RanToCompletion |
| `Task.FromResult(42)` | RanToCompletion, `Result = 42` |
| `Task.FromException(ex)` | Faulted |
| `Task.FromCanceled(token)` | Canceled (токен должен быть уже отменён) |

Нужны для тестов, заглушек и хитрых случаев. Пул не трогают.

## Гонки никуда не делись
Task — это всё ещё многопоточный код. Распараллелить и обеспечить безопасность доступа к общим данным — **две разные задачи** → [[Race condition]].

## Связи
[[Thread и Task]] · [[Thread pool]] · [[Статусы задач]] · [[Лекция 6 — PLINQ и Task Parallel Library]]
