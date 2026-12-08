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

## Урок 10. Дроппер и его уровень

### Теория

**Сердце любого тайкуна**

- Дроппер — выпускает один кубик в секунду
- Лента — везёт кубик вперёд
- Коллектор — ловит кубик и превращает его в монеты

**Как устроена лента**

Лента сама стоит на месте, но толкает всё, что на ней лежит. Для этого задаём ей скорость поверхности — AssemblyLinearVelocity.

**LookVector**

Направление, куда «смотрит» передняя грань детали. Лента толкает кубики именно туда. Если кубики едут не в ту сторону — поверни ленту на 180°.

**Цикл while**

while true do ... end повторяет код бесконечно. Внутри обязательно должна быть пауза task.wait — иначе игра зависнет.

**Собери линию в Explorer**

```text
Workspace
└─ Dropper (Model)
   ├─ Dropper (Part) — висит над началом ленты
   ├─ Belt (Part) — длинная плоская лента
   ├─ Collector (Part) — стоит в конце ленты
   │  ├─ LVLValue (IntValue)
   │  └─ BillboardGui
   │     └─ TextLabel
   └─ BuyUpgr (Part) — кнопка рядом с лентой
      └─ ProximityPrompt
```

**Настрой детали**

- На всех четырёх деталях включи Anchored. Оставь CanTouch включённым у Collector.
- В Collector задай LVLValue.Value = 1. Для таблички включи TextScaled, задай BackgroundTransparency = 1 и подними BillboardGui над коллектором через StudsOffset.

**За что отвечает каждый уровень**

«Уровень» на табло управляет доходом за клик. LVLValue хранит уровень конкретного дроппера и определяет доход за кубик. Улучшение дроппера стоит его текущий уровень × 10 монет.

### Практика

#### Шаг 1. Запускаем ленту

Новый Script в Workspace → Dropper (Model) → Belt

```luau
local belt = script.Parent
belt.AssemblyLinearVelocity = belt.CFrame.LookVector * 8
```

- LookVector задаёт направление, а 8 — скорость. В Play встань на ленту. Она должна везти к Collector. Если везёт обратно, поверни её на 180°.

#### Шаг 2. Выпускаем кубики

Новый Script в Workspace → Dropper (Model) → Dropper (Part)

```luau
local dropper = script.Parent

while true do
    local block = Instance.new("Part")
    block.Name = "Drop"
    block.Size = Vector3.new(1, 1, 1)
    block.Position = dropper.Position - Vector3.new(0, 2, 0)
    block.Parent = workspace
    task.wait(1)
end
```

- Кубик появится на 2 studs ниже детали Dropper. В Play дождись двух кубиков и проверь, что они падают на ленту и едут к коллектору.

#### Шаг 3. Меняем кубики на монеты

Новый Script в Workspace → Dropper (Model) → Collector

```luau
local collector = script.Parent
local level = collector.LVLValue

collector.Touched:Connect(function(hit)
    if hit.Name ~= "Drop" then return end
    hit:Destroy()

    local player = game.Players:GetPlayers()[1]
    local stats = player and player:FindFirstChild("leaderstats")
    if not stats then return end

    local coins = stats["Монеты"]
    coins.Value = coins.Value + level.Value
end)
```

- Имя Drop связывает кубик с коллектором. GetPlayers()[1] отдаёт монеты первому игроку, поэтому проверяй эту версию в одиночном Play.
- Дождись, когда кубик коснётся Collector. Кубик исчезнет, а «Монеты» на табло вырастут на 1.

#### Шаг 4. Показываем уровень над лентой

Второй Script в Collector. Назови его ShowLevel

```luau
local collector = script.Parent
local level = collector.LVLValue
local label = collector.BillboardGui.TextLabel

local function showLevel()
    label.Text = "LVL " .. level.Value
end

showLevel()
level:GetPropertyChangedSignal("Value"):Connect(showLevel)
```

- showLevel() рисует надпись при запуске. Сигнал Value запускает ту же функцию при изменении уровня.
- В Play найди над коллектором LVL 1.

#### Шаг 5. Считаем и показываем цену

Новый Script в Workspace → Dropper (Model) → BuyUpgr

```luau
local button = script.Parent
local prompt = button.ProximityPrompt
local level = button.Parent.Collector.LVLValue

local function showPrice()
    local price = level.Value * 10
    prompt.ActionText = "Купить за " .. price .. " монет"
end

prompt.ObjectText = "Уровень +1"
showPrice()
```

- button.Parent — модель линии. В ней лежит Collector со значением LVLValue.
- В Play подойди к BuyUpgr. Подсказка должна показывать 10 монет. Покупку подключим следующим шагом.

#### Шаг 6. Покупаем улучшение

В конец того же Script в BuyUpgr, после вызова showPrice()

```luau
prompt.Triggered:Connect(function(player)
    local coins = player.leaderstats["Монеты"]
    local price = level.Value * 10

    if coins.Value < price then
        prompt.ActionText = "Не хватает монет"
        task.delay(1, showPrice)
        return
    end

    coins.Value = coins.Value - price
    level.Value = level.Value + 1
    showPrice()
end)
```

- В Play проверь сообщение «Не хватает монет», затем набери 10 монет и купи улучшение у BuyUpgr. Увидишь LVL 2 и цену 20 монет. Следующий кубик даст 2 монеты, а уровень игрока на табло останется прежним.
- Самостоятельно предскажи цену следующего улучшения и доход после него. Затем проверь оба числа в Play.

---

## Урок 11. Покупаем дроппер и дом

### Теория

**Склад и витрина**

Всё, что лежит в ServerStorage, игрок не видит, и скрипты там не работают. Как только кнопка переносит предмет в Workspace — он появляется, и его скрипт сам запускается.

**Как подготовить дроппер**

- Выдели модель Dropper в Workspace, нажми Ctrl + D и назови копию Dropper2. Внутри останутся все детали, скрипты и отдельное значение LVLValue.
- Передвинь всю копию в свободное место рядом с первой линией. Поставь модель дома Treehouse в другом свободном месте.
- Перетащи Dropper2 и Treehouse в ServerStorage. Кнопки покупки оставь в Workspace.

**Склад и кнопки в Explorer**

```text
ServerStorage
├─ Dropper2 (Model)
└─ Treehouse (Model)
Workspace
├─ Dropper (Model)
├─ BuyDrop (Part)
│  └─ ProximityPrompt
└─ BuyHouse (Part)
   └─ ProximityPrompt
```

**Настрой подсказки**

Включи Anchored у кнопок. В ProximityPrompt задай ObjectText «Второй дроппер» и «Дом». Для обеих кнопок задай ActionText «Купить за 50 монет».

### Практика

#### Шаг 1. Готовим кнопку покупки

Новый Script в Workspace → BuyDrop

```luau
local button = script.Parent
local prompt = button.ProximityPrompt
local model = game.ServerStorage.Dropper2
local cost = 50
```

- model — постройка, которую достанем со склада. Убедись, что ты положил туда всю модель Dropper2.

#### Шаг 2. Проверяем, хватает ли монет

В конец того же Script в BuyDrop

```luau
prompt.Triggered:Connect(function(player)
    local coins = player.leaderstats["Монеты"]

    if coins.Value < cost then
        return
    end

    -- Здесь появится покупка
end)
```

- Triggered передаёт игрока, который нажал кнопку. Если у него меньше 50 монет, return завершает обработку нажатия.

#### Шаг 3. Достаём постройку со склада

Вместо комментария «Здесь появится покупка» внутри функции в BuyDrop

```luau
    coins.Value = coins.Value - cost
    model.Parent = workspace
    button:Destroy()
```

- В Play нажми E у BuyDrop сначала с суммой меньше 50, затем с 50 монетами или больше. При успешной покупке спишутся 50 монет, кнопка исчезнет, вторая линия заработает.
- Подними уровень одной линии и сравни таблички. У каждой копии своё значение LVLValue.
- Самостоятельно сделай покупку дома. Скопируй Script из BuyDrop в BuyHouse и поменяй имя модели в строке local model на Treehouse. В Play купи дом за 50 монет.
