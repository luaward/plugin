---
name: luau-performance
description: Write, audit, and optimize high-performance Luau code for smooth frame times, low garbage-collection pressure, and zero periodic stutters across both raw Luau and protected or compiled builds. Use whenever writing, reviewing, refactoring, or debugging Luau scripts, Roblox LocalScripts or ModuleScripts, UI status loops, inventory/catalog scanners, heartbeat/render loops, or investigating FPS drops, frame spikes, periodic hitches, or growing memory in Luau.
---

# Luau Performance Engineering

Write Luau that stays fast, predictable, and hitch-free everywhere: in raw Luau, inside Roblox Studio, on mobile devices, and after heavy ahead-of-time compilation or script protection transforms.

Transforms and extra abstraction layers amplify whatever cost already exists inside hot loops. Eliminating quadratic scans, allocation storms, and redundant engine calls at the source produces huge wins in raw Luau and prevents multi-hundred-millisecond freezes in compiled or protected builds.

## 1. Measure Before Optimizing

Never guess where a hitch comes from. Capture a 10 to 15 second frame-time and memory distribution before and after every change using `RunService.RenderStepped`, `os.clock()`, and `gcinfo()`:

```luau
local RunService = game:GetService("RunService")

local function profileFrames(durationSeconds: number)
    local samples = table.create(math.ceil(durationSeconds * 120))
    local spikes = {}
    local t0 = os.clock()
    local prevMem = gcinfo()
    local conn

    conn = RunService.RenderStepped:Connect(function(dt)
        local ms = dt * 1000
        samples[#samples + 1] = ms
        local curMem = gcinfo()
        local dMem = curMem - prevMem
        prevMem = curMem
        if ms >= 25 then
            spikes[#spikes + 1] = string.format("%.2fs: %.2fms (dMem=%+dKB)", os.clock() - t0, ms, dMem)
        end
    end)

    task.wait(durationSeconds)
    conn:Disconnect()

    local elapsed = os.clock() - t0
    table.sort(samples)
    local n = #samples
    local function pct(p: number): number
        return samples[math.max(1, math.min(n, math.ceil(n * p)))] or 0
    end
    local sp30, sp50, sp100 = 0, 0, 0
    for _, ms in ipairs(samples) do
        if ms >= 30 then sp30 += 1 end
        if ms >= 50 then sp50 += 1 end
        if ms >= 100 then sp100 += 1 end
    end
    return {
        fps = n / elapsed,
        p50 = pct(0.50),
        p95 = pct(0.95),
        p99 = pct(0.99),
        max = samples[n] or 0,
        sp30 = sp30,
        sp50 = sp50,
        sp100 = sp100,
        spikes = spikes,
    }
end
```

What to look for:
- **Periodic spikes every 1.0s, 2.0s, or 5.0s with large `+dMem`**: A recurring timer loop is doing an O(N^2) scan, spawning threads/closures per item, or rebuilding UI unconditionally.
- **High `p99`/`max` with normal `p50`**: Occasional synchronous bursts (GC sweep, `:GetDescendants()`, bulk table creation, or heavy UI relayout) on the main thread.
- **Steady memory rise across minutes**: Leaked `RBXScriptConnection`s, unbounded caches holding destroyed `Instance` references, or uncancelled background tasks.

## 2. Never Spawn Threads or Closures Per Item in a Loop

Creating a coroutine/thread (`task.spawn`, `coroutine.create`) plus temporary vararg tables (`table.pack`) inside a per-item helper multiplies quickly. Even 200 items x 5 calls/sec = 1,000 dead threads per second and megabytes of garbage collection churn.

**Bad (thread storm per item):**
```luau
for _, item in ipairs(catalog) do
    local score = runInChildThread(calcScore, item) -- spawns 300+ threads every tick!
end
```

**Good (direct call, or batch the entire pass into ONE unit of work):**
```luau
-- Prefer calling pure Luau directly, or if an isolated pass is needed,
-- run ONE batched pass per tick rather than spawning per item.
local results = computeAllScoresBatch(catalog)
```

## 3. Turn Nested Engine Scans into O(N) Pre-Indexed Maps

Calling `:GetChildren()`, `:GetDescendants()`, or `:FindFirstChild()` inside nested loops is the single most common source of periodic stutters. Each `:GetChildren()` allocates a brand-new Luau array and crosses the engine bridge.

**Bad (O(Catalog x Rooms x PlacedItems) = 80,000+ iterations + 800 GetChildren calls):**
```luau
for _, catalogEntry in ipairs(catalog:GetChildren()) do
    for _, room in ipairs(rooms) do
        for _, placed in ipairs(plot.Items:GetChildren()) do -- called 800x per tick!
            if placed:GetAttribute("Zone") == room.name then
                -- ...
            end
        end
    end
end
```

**Good (O(PlacedItems + Catalog x Rooms) with ONE GetChildren call):**
```luau
-- 1. Pre-index placed items ONCE per pass
local byZoneUse = {}
for _, placed in ipairs(plot.Items:GetChildren()) do
    local zoneName = placed:GetAttribute("Zone")
    local useKey = placed:GetAttribute("Use")
    if zoneName and useKey then
        local bucket = byZoneUse[zoneName]
        if not bucket then
            bucket = {}
            byZoneUse[zoneName] = bucket
        end
        bucket[useKey] = placed
    end
end

-- 2. O(1) lookups inside the inner loop
for _, entry in ipairs(cachedCatalog) do
    for _, room in ipairs(rooms) do
        local found = byZoneUse[room.name] and byZoneUse[room.name][entry.use]
        -- ...
    end
end
```

## 4. Cache Static Metadata Once

Immutable game data (catalog entries, prices, rarity/tier tables, display names, static configuration) rarely or never changes during a session. Read and normalize it once into a flat plain-Luau array and map:

```luau
local catalogCache = nil

local function getCatalogCache(catalogFolder)
    if catalogCache then
        return catalogCache
    end
    local list = {}
    local byId = {}
    for _, item in ipairs(catalogFolder:GetChildren()) do
        local entry = {
            name = item.Name,
            display = tostring(item:GetAttribute("DisplayName") or item.Name),
            use = tostring(item:GetAttribute("Use") or ""),
            price = tonumber(item:GetAttribute("Price")) or 0,
        }
        list[#list + 1] = entry
        byId[entry.name] = entry
    end
    catalogCache = { list = list, byId = byId }
    return catalogCache
end
```

Reading plain Luau table fields (`entry.price`) avoids repeated `Instance:GetAttribute()` bridge crossings and repeated pure-function recomputations on every refresh tick.

## 5. Dirty-Check UI and Instance Property Writes

Writing the exact same string or value to `TextLabel.Text`, custom UI paragraph setters (`:SetDesc(...)`), or layout-affecting properties on every tick still triggers property pipelines, string formatting, localization hooks, and UI relayout.

```luau
local lastRendered = {}

local function setTextIfChanged(key: string, label, nextText: string)
    if not label then
        return
    end
    if lastRendered[key] ~= nextText then
        lastRendered[key] = nextText
        label.Text = nextText
    end
end
```

If 8 of 10 status panels did not change this second, dirty-checking eliminates 80% of UI update work with zero staleness.

## 6. Prefer Events, Shared Snapshots, and Staggered Ticks

1. **Event-driven over polling**: Subscribe to `GetAttributeChangedSignal`, `GetPropertyChangedSignal`, `ChildAdded`, and `ChildRemoved` (coalesced with a dirty flag) instead of polling unchanged folders every second.
2. **Share intermediate work within a tick**: If 3 panels need `getRoomSummary(plot)` or `getUpgradeInfo(plot)`, compute each once at the top of `refreshStatus()` and pass the shared result down instead of recomputing 2 to 3 times per tick.
3. **Stagger heavy panels across slots**: Populate every panel on tick 0 so the UI is immediately complete on load. Afterward, update cheap live counters (coins, timers, countdowns) every 1s while rotating heavier summaries across 2 to 3 separate 1s slots:

```luau
local tickCount = 0
local cachedUpgrades, cachedRooms, cachedPlan

local function refreshStatus()
    local isFirst = (tickCount == 0)
    local slot = tickCount % 3
    tickCount += 1

    -- Cheap live counters update every 1s
    updateOverviewAndTimers()

    -- Heavy scans spread across 3 slots (never all in the same frame!)
    if isFirst or slot == 0 then
        cachedUpgrades = computeUpgrades()
    end
    if isFirst or slot == 1 then
        cachedRooms = computeRoomSummary()
    end
    if isFirst or slot == 2 then
        cachedPlan = computePlan(cachedUpgrades, cachedRooms)
    end
end
```

## 7. Hoist Loop Invariants and Keep Hot Loops Flat

Every lookup or helper call inside a loop running hundreds or thousands of times multiplies directly. In both raw Luau and heavily transformed/compiled builds, keeping hot inner loops flat matters enormously:

- **Hoist invariant reads outside the loop**: Read settings, filter tables, `local isTbl = type(filter) == "table"`, and thresholds once before `for`, not on every iteration.
- **Inline trivial checks inside hot loops**: Avoid calling multi-layer wrapper helpers (like `isSelected(control, value)` or `getCoins()`) 300 times per tick when reading the underlying table/number once outside the loop is cleaner and faster.
- **Keep `RenderStepped` / `Heartbeat` callbacks lean**: Never run network calls, full-tree scans, `table.sort` over hundreds of items, or multi-panel UI rebuilds inside `RenderStepped`. Use `RenderStepped` strictly for camera/visual interpolation; put gameplay logic on `Heartbeat` or throttled intervals (`0.2s` to `1.0s`).
- **Avoid `..` string concatenation inside loops**: Accumulate into an array (`lines[#lines + 1] = ...`) and call `table.concat(lines, "\n")` once.

## 8. Control Memory & Lifetime Cleanly

- **Pre-allocate and reuse scratch buffers**: Use `table.create(n)` when the size is known and `table.clear(buf)` to reuse scratch tables across ticks instead of allocating new tables every frame.
- **Always disconnect temporary connections**: Track every `RBXScriptConnection` created by a feature or UI view and `:Disconnect()` it on cleanup or unload.
- **Do not cache destroyed `Instance` references strongly**: Clear caches on `Destroying` / `AncestryChanged` or key caches by string IDs/primitives rather than holding strong references to transient Instances.
- **Avoid `getfenv` / `setfenv` in hot code**: Dynamic environment mutation disables Luau's safe-environment optimizations (`SAFEENV` / fast built-in dispatch) across the entire chunk, hurting throughput in raw Luau significantly.

## 9. Pre-Ship Performance Audit Checklist

Before shipping or compiling a Luau script, scan for these 9 items:
1. Zero `:GetChildren()` / `:GetDescendants()` / `:FindFirstChild()` inside nested loops.
2. Zero per-item `task.spawn` / `coroutine.create` / `table.pack` inside recurring loops.
3. Static catalog/config data cached once instead of re-parsed every tick.
4. Repeated summaries (`getStats`, `getSummary`) computed once and shared across callers in the same tick.
5. UI text/property updates guarded by dirty checks (`last ~= next`).
6. Heavy periodic panels staggered across ticks or driven by change events.
7. Filter/config values hoisted out of hot loops; `table.concat` used instead of loop `..`.
8. Zero `getfenv` / `setfenv` calls in hot code paths; all connections disconnected on teardown.
9. Verified with a 10-15s frame-time measurement (`p95`, `p99`, `max`, `sp30`, `sp50`) in both raw and final target build forms.
