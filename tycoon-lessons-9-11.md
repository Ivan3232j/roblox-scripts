# Модуль 2. Тайкун — уроки 9–11

> Продолжение после урока 8 «Табло и монеты».
> Формат как на сайте: теория (заголовок + текст или список), потом скрипты (где лежит, код, что можно менять).

---

## Урок 9. Уровень и покупка

### Теория

**Второе значение на табло**
В папку leaderstats можно положить сколько угодно значений. Добавляем «Уровень» — он будет показывать, насколько прокачан игрок. Начинаем с 1, а не с 0.

**Кнопка-кликер**
ClickDetector ловит клик мышкой по детали. Каждый клик даёт столько монет, какой у игрока уровень: 1-й уровень — 1 монета, 3-й — 3 монеты.

**ProximityPrompt**
Подсказка «Нажми E», которая появляется, когда игрок подходит к детали. Событие Triggered срабатывает, когда игрок нажал кнопку.

**Логика покупки**
- Считаем цену
- Если монет хватает — списываем монеты и повышаем уровень
- Если не хватает — показываем, сколько монет ещё нужно

**Цена растёт с уровнем**
Цена = уровень × 100. На 1-м уровне 100 монет, на 2-м 200, на 3-м 300. Так каждая следующая покупка дороже предыдущей.

### Скрипты

**Табло с уровнем**
Где: Script в ServerScriptService — один раз на всю игру (заменяет табло из урока 8)

```lua
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
    local stats = Instance.new("Folder")
    stats.Name = "leaderstats"   -- имя менять нельзя!
    stats.Parent = player

    local coins = Instance.new("IntValue")
    coins.Name = "Монеты"        -- название твоей валюты
    coins.Parent = stats
    coins.Value = 0

    local lvl = Instance.new("IntValue")
    lvl.Name = "Уровень"
    lvl.Parent = stats
    lvl.Value = 1
end)
```

Что можно менять:
- «Уровень» — можно назвать «Ранг», «Сила», «Этаж»
- lvl.Value = 1 — с какого уровня начинает игрок

**Кнопка-кликер**
Где: Script внутри детали. Внутри этой же детали нужен ClickDetector

```lua
local button = script.Parent

button.ClickDetector.MouseClick:Connect(function(player)
    if player then
        local coins = player.leaderstats["Монеты"]
        local lvl = player.leaderstats["Уровень"]
        coins.Value = coins.Value + lvl.Value
    end
end)
```

Что можно менять:
- coins.Value + lvl.Value — сколько даёт клик. Попробуй lvl.Value * 2

**Покупка уровня**
Где: Script внутри детали. Внутри этой же детали нужен ProximityPrompt

```lua
local button = script.Parent

button.ProximityPrompt.Triggered:Connect(function(player)
    if player then
        local coins = player.leaderstats["Монеты"]
        local lvl = player.leaderstats["Уровень"]

        local cost = lvl.Value * 100

        if coins.Value >= cost then
            coins.Value = coins.Value - cost
            lvl.Value = lvl.Value + 1
        else
            local msg = Instance.new("Message")
            local neededCoins = cost - coins.Value
            msg.Text = "Не хватает " .. tostring(neededCoins) .. " монет"
            msg.Parent = player.PlayerGui

            task.delay(2, function()
                if msg then
                    msg:Destroy()
                end
            end)
        end
    end
end)
```

Что можно менять:
- 100 в строке cost — во сколько раз дорожает уровень
- task.delay(2, ...) — сколько секунд висит надпись
- В Lua текст склеивается через .. (две точки), а не через +

---

## Урок 10. Дроппер и лента

### Теория

**Сердце любого тайкуна**
- Дроппер — каждые несколько секунд выпускает кубик
- Лента — везёт кубик вперёд
- Коллектор — ловит кубик и превращает его в монеты

**Как устроена лента**
Лента сама стоит на месте, но толкает всё, что на ней лежит. Для этого задаём ей скорость поверхности — AssemblyLinearVelocity.

**LookVector**
Направление, куда «смотрит» передняя грань детали. Лента толкает кубики именно туда. Если кубики едут не в ту сторону — поверни ленту на 180°.

**Цикл while**
while true do ... end повторяет код бесконечно. Внутри обязательно должна быть пауза task.wait — иначе игра зависнет.

**Как собрать на карте**

```
Workspace
└─ Tycoon (Model)
   ├─ Dropper (Part, Anchored)   — висит над началом ленты
   │   └─ Script
   ├─ Belt (Part, Anchored)      — длинная плоская деталь
   │   └─ Script
   └─ Collector (Part, Anchored) — стоит в конце ленты
       └─ Script
```

**Уровень снова пригодился**
Коллектор даёт за кубик столько монет, какой у игрока уровень. Значит, покупка уровня из урока 9 теперь ускоряет весь тайкун.

### Скрипты

**Лента**
Где: Script внутри длинной плоской детали. Деталь должна быть Anchored

```lua
local belt = script.Parent
belt.AssemblyLinearVelocity = belt.CFrame.LookVector * 8
```

Что можно менять:
- 8 — скорость ленты
- Кубики едут не туда — поверни ленту инструментом Rotate на 180°

**Дроппер**
Где: Script внутри детали над началом ленты. Деталь должна быть Anchored

```lua
local dropper = script.Parent

while true do
    local block = Instance.new("Part")
    block.Name = "Drop"
    block.Size = Vector3.new(1, 1, 1)
    block.Position = dropper.Position - Vector3.new(0, 2, 0)
    block.Parent = workspace
    task.wait(2)
end
```

Что можно менять:
- task.wait(2) — как часто падают кубики
- Vector3.new(1, 1, 1) — размер кубика
- Name = "Drop" не меняй — по этому имени коллектор узнаёт кубик

**Коллектор**
Где: Script внутри детали в конце ленты. Деталь должна быть Anchored

```lua
local collector = script.Parent

collector.Touched:Connect(function(hit)
    if hit.Name == "Drop" then
        hit:Destroy()
        local player = game.Players:GetPlayers()[1]
        local coins = player.leaderstats["Монеты"]
        local lvl = player.leaderstats["Уровень"]
        coins.Value = coins.Value + lvl.Value
    end
end)
```

Что можно менять:
- coins.Value + lvl.Value — сколько стоит кубик. Попробуй lvl.Value * 5
- GetPlayers()[1] — первый игрок на сервере. Для игры одному этого хватает

---

## Урок 11. Покупаем второй дроппер

### Теория

**Склад и витрина**
Всё, что лежит в ServerStorage, игрок не видит, и скрипты там не работают. Как только кнопка переносит предмет в Workspace — он появляется, и его скрипт сам запускается.

**Как подготовить дроппер**
- Скопируй первый дроппер (Ctrl + D) вместе со скриптом
- Назови копию Dropper2 и поставь чуть дальше над лентой
- Перетащи Dropper2 в ServerStorage

**Как собрать на карте**

```
ServerStorage
└─ Dropper2 (Part, Anchored)
    └─ Script        — тот же скрипт дроппера

Workspace
└─ Tycoon (Model)
   └─ BuyDropper (Part, Anchored)
       ├─ ProximityPrompt
       └─ Script
```

**Кнопка исчезает**
После покупки кнопка удаляет сама себя. Так один и тот же дроппер нельзя купить дважды.

### Скрипты

**Кнопка покупки дроппера**
Где: Script внутри кнопки. Внутри кнопки нужен ProximityPrompt, в ServerStorage — Dropper2

```lua
local button = script.Parent
local cost = 50

button.ProximityPrompt.Triggered:Connect(function(player)
    local coins = player.leaderstats["Монеты"]
    if coins.Value >= cost then
        coins.Value = coins.Value - cost
        game.ServerStorage.Dropper2.Parent = workspace.Tycoon
        button:Destroy()
    end
end)
```

Что можно менять:
- cost — цена дроппера
- Dropper2 — имя предмета на складе. Так же можно покупать ленту, стену или декор
- Для третьей покупки скопируй кнопку и поменяй имя предмета и цену
