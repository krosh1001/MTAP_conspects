---
tags: [мтап, понятие, лекция5, блок2]
aliases: [Data parallelism, Task parallelism, Параллелизм данных, Параллелизм задач]
---

# Data parallelism и task parallelism

Два принципиальных подхода к параллелизму. Их придумали ещё организаторы производства.

## Пример: завод автомобилей с автопилотом
Один воркер делает всё по очереди: **Engine → Transmission → Autopilot → Assembly**.

## Data parallelism
N воркеров, и **каждый проходит весь конвейер** целиком (4 одинаковые линии).
```
Worker 1: Engine → Transmission → Autopilot → Assembly
Worker 2: Engine → Transmission → Autopilot → Assembly
...
```
- 4 воркера дают 4× производительность.
- Задачи **однотипные** (их легко «клонировать»), **дорогие по CPU** (иначе будет [[Thread pool starvation|starvation]] из-за накладных расходов) и **слабо связаны**.
- Примеры: парсинг логов (каждая строка независима), преобразование набора матриц или картинок — любой **массив данных**, который можно делить.
- В реальном мире дорого (4 отдельных мини-завода), в коде — легко.

## Task parallelism
Воркеры **специализируются** на этапах:
```
Worker 1: Engine       ─┐
Worker 2: Transmission ─┼─→ Worker 4: Assembly
Worker 3: Autopilot    ─┘
```
- Задачи **небольшие**, **зависят друг от друга** (Assembly ждёт остальные этапы — топологическая сортировка) или от **IO** (сеть, диск).
- Пример: веб-сервер. Запрос → аутентификация → авторизация (по порядку) → параллельно подгрузить разные данные → … Получается **граф зависимостей**.
- В отличие от людей на заводе, поток может делать любую задачу: перекинуть воркер на другой этап ничего не стоит.

| | Data | Task |
|---|---|---|
| Задачи | однотипные, крупные, CPU-bound | мелкие, разные, часто IO-bound |
| Связь | слабая | зависимости (граф) |
| Пример | парсинг логов, матрицы | веб-сервер |
| В C# | [[Parallel.Invoke]], [[Parallel.For и Parallel.ForEach]], [[PLINQ]] | [[Task Parallel Library]], [[async и await]] |

> Лекция 5 — про data parallelism, все остальные лекции — про task parallelism.

## Пример на C#
```csharp
// Data parallelism: одна и та же операция над каждым элементом массива
var lines = File.ReadAllLines("app.log");
var errors = new ConcurrentBag<string>();
Parallel.ForEach(lines, line =>
{
    if (line.Contains("ERROR")) errors.Add(line);
});

// Task parallelism: разные задачи с зависимостями (граф)
var user = await AuthenticateAsync(request);              // сначала аутентификация
var profileTask = LoadProfileAsync(user);                 // потом параллельно
var ordersTask  = LoadOrdersAsync(user);                  // разные загрузки
await Task.WhenAll(profileTask, ordersTask);
return Render(profileTask.Result, ordersTask.Result);     // сборка ждёт обе
```

## Связи
[[Многопоточность, конкурентность, параллелизм]] · [[Partitioners]] · [[Лекция 5 — Thread pool и data parallelism]]
