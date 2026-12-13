---
tags: [мтап, лекция, блок4]
date: 2026-12-02
aliases: [Лекция 8]
---

# Лекция 8 — Advanced async (02.12)

[[Лекция 7 — Task API и async-await|← Лекция 7]] · [[00 Главная|Главная]]

> Четвёртый блок. Слайды: *AdvancedAsync*. Код: `AdvancedAsync.zip` (`Program.cs`) и `AdvancedAsync.ConfigureAwaitFalse.zip` (WinForms).
> Лектор назвал её **последней концептуальной лекцией курса**. Лекция 9 — дополнительная, «со звёздочкой»: устройство async/await под капотом, машина состояний, AsyncLocal.

## Часть 0. Повторение лекции 7
- `lock` + `await` нельзя: `await` может сменить поток, а `lock` привязан к потоку → [[async и await]].
- Снаружи не узнать, асинхронный ли метод на самом деле. Суффикс `Async` — только соглашение: внутри может не быть ни одной асинхронной операции.
- `await Task.WhenAll/WhenAny` — асинхронное ожидание многих задач → [[WhenAll и WhenAny]].
- Трюк с `SemaphoreSlim(10)` и задачами без `await`. Почему не `WhenAll`: он сразу запустит **все** задачи, а семафор запускает лениво и не больше 10. Сейчас то же самое делает `Parallel.ForEachAsync` → [[Parallel.ForEachAsync]].
- `AggregateException` — **дерево** исключений, ведь задачи тоже дерево с дочерними. `Flatten()` разворачивает до листьев. `Handle(e => bool)` — обработать часть, остальное пробросить наружу → [[AggregateException]], [[Исключения в задачах]].

## Часть 1. CancellationToken
→ [[CancellationToken]]
- Мягкая остановка вместо `Thread.Abort`. `CancellationTokenSource` — пульт (`Cancel()`), `CancellationToken` — флажок, который передают внутрь.
- Реагировать: `token.IsCancellationRequested` (мягко) или `token.ThrowIfCancellationRequested()` (бросает `OperationCanceledException`).
- **Сам токен ничего не останавливает**: на него нужно реагировать вручную. Зато вы сами выбираете место, где реагировать, и знаете, что откатить (пример с банковским переводом).
- Демо со статусами:
  - токен не передан в конструктор задачи → статус **Faulted**, `Wait()` → `AggregateException`;
  - передан в конструктор → **Canceled**, но `Wait()` всё ещё бросает `AggregateException`;
  - передан ещё и в `Wait(token)` → `OperationCanceledException` «настоящий». «Хитрый вопрос для собеседования»: `Wait` не всегда заворачивает в `AggregateException` (как это работает на самом деле — [[CancellationToken#Статус задачи — Faulted или Canceled|в заметке]]).
- В async-методе достаточно передать токен параметром и прокидывать его в библиотечные методы (`Task.Delay(100, token)`, `File.ReadAllTextAsync(..., token)`).
- Когда нужен: **долгие** операции (итеративные вычисления, сеть). Классика — клиент бросил запрос по таймауту, а сервер всё ещё считает. Токен из HTTP-запроса — обратная связь с клиентом. Случай с работы лектора: распределённая БД, клиент записал половину гигабайта и бросил.
- **Таймаут**: `new CancellationTokenSource(TimeSpan.FromSeconds(5))` сам отменится через 5 с.
- **Связанные токены**: `CreateLinkedTokenSource(a, b)` срабатывает, когда сработал **любой**. Какой именно — не узнать.
- **`Register(callback)`** — колбэк на отмену. `Cancel()` ждёт выполнения всех колбэков.

## Часть 2. Настройка ThreadPool
→ [[MinThreads и MaxThreads]]
- Слайд: воркер ищет задачи в своей очереди, потом в чужих. Чем больше потоков, тем дольше это линейное сканирование. Поэтому пул сам добавляет и убирает потоки.
- Один поток — пул ничего не создаёт. Первая задача — скачок до **MinThreads**. Дальше постепенно по нагрузке до **MaxThreads**. Выше — [[Thread pool starvation]].
- `ThreadPool.SetMinThreads(w, io)` / `SetMaxThreads(w, io)`. Два числа: **worker threads** и **completion port (IO) threads**. Вторые отслеживают завершение асинхронных операций и передают продолжения воркерам.
- Метрики пула (`ThreadCount`, `PendingWorkItemCount`…) показывают, когда стандартный универсальный пул не справляется и пора писать свой. Пример — приоритетные задачи: стандартный пул не умеет «бросить всё ради срочной».

## Часть 3. Асинхронная блокировка
→ [[Асинхронная блокировка]]
- Асинхронность не отменяет проблем синхронизации: синхронизация — про конкурентность за ресурс, асинхронность — про ожидание без блокировки.
- `lock` → `Monitor` → `Mutex` → семафор на одно место. `SemaphoreSlim(1, 1)` + `await WaitAsync()` + `try/finally { Release() }`. Семафор не смотрит на поток, смена потока после `await` ему не мешает.
- Разобрали исходники `SemaphoreSlim`: double-check по токену, внутренний `Monitor` на два счётчика, `WaitAsync` возвращает задачу-ожидатель.
- `volatile` в курсе подробно не разбирается: нужен редко → [[volatile, AsyncLocal и ValueTask]].

## Часть 4. IAsyncEnumerable
→ [[IAsyncEnumerable и await foreach]]
- `async IAsyncEnumerable<T>` + `yield return` + `await foreach`: перечисление, где каждый элемент получаем асинхронно. Пример — клиенты распределённых БД.

## Часть 5. ConfigureAwait(false)
→ [[ConfigureAwait(false)]]
- WinForms: обработчик кнопки вызывает `LongLongAsyncOperation().Wait()`, окно намертво зависает.
- Причина: `await` захватывает контекст UI-потока и хочет продолжить **на нём**, а UI-поток заблокирован в `.Wait()`. Поток ждёт сам себя → [[Deadlock]].
- `await ...ConfigureAwait(false)` — отказаться от возврата в захваченный контекст. Продолжение выполнит любой поток пула, окно снова отвечает.
- Грабля в основном старого кода: WinForms, WPF, клиенты на .NET Framework. В консоли и ASP.NET Core контекста нет.

## Что дальше
Слайд: **volatile**, **AsyncLocal**, **ValueTask** → [[volatile, AsyncLocal и ValueTask]]. На лекции 9: AsyncLocal, устройство async/await (state machine, awaiter, контекст). ValueTask разбирать не будут.

## Организационное
- Тест 3 на проверке. **Тест 4 — 14.12**, скорее всего последний: тест 5 выпал бы на зачётную неделю (28.12). Формулу баллов подстроят под 4 теста.
- Домашки не будет. Онлайн-задачи: проверка ThreadPool, затем ещё 2 задачи про асинхронность и асинхронные блокировки.

## Связанные заметки
[[CancellationToken]] · [[MinThreads и MaxThreads]] · [[Асинхронная блокировка]] · [[IAsyncEnumerable и await foreach]] · [[ConfigureAwait(false)]] · [[Parallel.ForEachAsync]] · [[volatile, AsyncLocal и ValueTask]] · [[async и await]] · [[Thread pool]] · [[Semaphore и SemaphoreSlim]] · [[Статусы задач]] · [[Исключения в задачах]]
