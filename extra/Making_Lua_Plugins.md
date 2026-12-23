# Making Lua plugins for Vesper
Vesper's Workshop lets you make your own modules. A Lua plugin is a single `.lua` file. Lua is built into Vesper, so there's nothing to install: write it, save it, and it runs.

> **Read this first.** Plugins can read and change Minecraft's memory and act for you in game. A bad one can crash your game, break your worlds or get you banned. Only run code you understand, or code from someone you trust. That includes code an AI wrote.
> **Last but not least.** Yes, this whole document was made by AI. It should explain enough for you to build on, or to copy and paste into an AI and have it make you a module.

## Getting started
1. Open the ClickGUI and turn on **Workshop** in the ClickGUI module's settings. This adds the **Workshop** tab and a **Scripts** category.
2. In the Workshop tab, type a name, pick what to start from (**Starter** is fine) and press **+ New plugin**.
3. Edit it and press **Ctrl+S**. It loads straight away.
4. Find your module in the **Scripts** category and switch it on.

Anything your plugin prints, and any error it hits, shows up in the Workshop **Console**.

**Autocomplete.** The editor suggests Vesper's functions as you type. Press **Tab** to pick one, or use the arrows and then **Enter**. Inside the brackets of a call, a small tip shows what the function takes, with the argument you're on highlighted. Inside quotes it suggests names: your settings in `script.get("`, key names in `vesper.key_down("`, packet names in `vesper.watch_packet("`, and so on. Typing `on_tick` on an empty line and pressing Tab writes the whole `function on_tick() ... end` for you. **Ctrl+Space** opens the list any time. Turn it off with the **Autocomplete** switch under the editor.

**Find and replace.** **Ctrl+F** finds text in your code and **Ctrl+H** replaces it. **Enter** goes to the next match, **Shift+Enter** to the one before, and **Esc** closes the bar.

**Errors.** When your plugin breaks, the line that did it turns red. Hover its line number to read why.

**Templates.** Next to **+ New plugin** you can pick a ready-made example to build on, like a HUD box, a window with buttons or a block highlighter. They're a good way to see how things fit together.

### Using a plugin someone sent you
1. Put the `.lua` file in `%APPDATA%\Vesper Client\scripts`. The **Open folder** button takes you there.
2. Press **Reload all**.
3. Read it through, then press **Allow running**. A plugin you didn't make in the editor won't run until you do.

### Names and descriptions
- The module's name is the file name without `.lua`, so `Auto GG.lua` becomes **Auto GG**.
- Names can be up to 40 characters, can't use `\ / : * ? " < > |`, and can't be the same as another module.
- A description line in the first 12 lines shows up as the module's description:

```lua
-- description: Shows your coords and warns you when your health is low
```

## How a plugin is laid out
```lua
-- description: What it does, in one line

-- settings go at the top, never inside a function
script.bool("Show coords", true)
script.slider("Warn at", 6, 1, 20, 1)

-- your own variables
local warned = false

-- callbacks. Vesper calls these for you, and they're all optional
function on_enable() end
function on_disable() end
function on_frame(dt) end
function on_render() end
function on_tick() end
function on_packet(id, name) end
function on_gui() end
function on_chat(line, user, message) end
function on_send(text) end
function on_event(name, ...) end
function on_join() end
function on_leave() end
function on_hurt(amount, health) end
function on_death(x, y, z) end
function on_respawn() end
function on_attack(entity) end
function on_block_break(x, y, z, block) end
function on_slot(slot) end
function on_dimension(name) end
```

| Callback | When it runs |
|---|---|
| `on_enable()` | When the module is switched on |
| `on_disable()` | When the module is switched off |
| `on_frame(dt)` | Every frame while it's on. `dt` is the seconds since the last frame |
| `on_render()` | Every frame while it's on and you're in a world. **Drawing only works here** |
| `on_tick()` | 20 times a second while it's on and you're in a world. **Reading blocks, `set_velocity` and `mine` only work here** |
| `on_packet(id, name)` | When a packet you're watching comes in (see Packets) |
| `on_gui()` | Every frame while the ClickGUI is open. **Windows only work here** (see Windows) |
| `on_chat(line, user, message)` | For every chat line that comes in. `user` and `message` are only there when a player said it, otherwise they're `nil` |
| `on_send(text)` | Just before **you** send a chat message. Return `false` to stop it, or a string to send that instead |
| `on_event(name, ...)` | When another plugin calls `vesper.emit` (see Plugins talking to each other) |
| `on_join()`, `on_leave()` | When you get into a world or server, and when you leave it |
| `on_hurt(amount, health)` | When you lose health. `amount` is how much, `health` is what's left |
| `on_death(x, y, z)`, `on_respawn()` | When you die, with the spot you died at, and when you're back |
| `on_attack(entity)` | When you hit something. `entity` is a table like the ones from `vesper.entities()` |
| `on_block_break(x, y, z, block)` | When **you** break a block. `block` is what it was, like `"stone"` |
| `on_slot(slot)` | When you switch hotbar slot, 1-9 |
| `on_dimension(name)` | When you change dimension: `"Overworld"`, `"Nether"` or `"TheEnd"` |

If a callback hits an error, the module switches itself off and the error shows in the Console. Fix it, save, and switch it back on.

**Frame or tick?** `on_frame` runs as fast as your FPS. `on_tick` runs at the game's own speed, 20 times a second, whatever your FPS. Use `on_tick` for anything to do with the game itself (moving, mining, attacking, reading blocks) and `on_render` for drawing. Chat, notifications and setting changes you make in `on_tick` or `on_send` happen on the next frame.

The events are only about you. A few things to know:
- `on_attack` means you swung at it. The server can still refuse the hit.
- `on_block_break` can also fire when a server puts the block straight back, like in a protected spawn.
- If the game freezes for more than a second, what happened in that time is skipped.

## Settings: `script.*`
Settings show up in the ClickGUI like any other module's and are saved in your config. **Put them at the top of the file**, not inside a function. Each one gives back its current value.

| Function | What it makes |
|---|---|
| `script.bool(name, default, [description])` | A switch. Gives `true` or `false` |
| `script.slider(name, default, min, max, [step], [description])` | A slider. Gives a number. Leave out `step` and it picks one for you |
| `script.mode(name, {"A", "B", "C"}, [default], [description])` | A pick list. `default` is an option's name or number (1 is the first). Gives the picked option's name |
| `script.color(name, r, g, b, [a], [description])` | A colour picker, 0-255 each. Gives a colour |
| `script.key(name, [default], [description])` | A key bind, like `"G"`, `"F5"`, `"Shift"` or `"Mouse 4"`. Gives the key's name |
| `script.text(name, [default], [description])` | A text box. Gives what's typed in it, up to 256 characters |
| `script.list(name, {"a", "b", "c"}, [{"a"}], [description])` | A list where you can pick as many as you like, out of 256 at most. The second list is what's picked to start with. Gives a list of the picked ones |

| Function | What it does |
|---|---|
| `script.get(name)` | A setting's value, or `nil` if there's no setting with that name |
| `script.set(name, value)` | Changes one of your settings and saves it. Gives `true` if it worked. A list takes a table, like `{"stone", "dirt"}` |
| `script.off()` | Switches this module off when the current callback ends |
| `script.hud([x], [y])` | Turns the plugin into a HUD box you can move (see HUD boxes) |
| `script.name`, `script.file` | The module's name and file name |

```lua
script.mode("Units", {"Blocks", "Chunks"}, "Blocks")
script.key("Key", "G", "Press it to say your coords")

function on_frame(dt)
    if script.get("Units") == "Chunks" then
        -- ...
    end
end
```

List options are kept in lower case with `_` for spaces, so `"Gold Ore"` comes back as `"gold_ore"`. That's how Minecraft writes block and item names too, so you can compare them directly.

## The game: `vesper.*`
### Chat and messages
| Function | What it does |
|---|---|
| `vesper.chat(...)` | Puts a line in **your** chat. Nobody else sees it |
| `vesper.say(text)` | Sends a chat message **as you** |
| `vesper.command("/time set day")` | Runs a game command. Only `/` commands work, not Vesper's `.` ones. Gives `true` if it was sent |
| `vesper.notify(text)` or `vesper.notify(title, text)` | Shows a Vesper notification |
| `vesper.log(...)` or `print(...)` | Writes a line in the Workshop Console |
| `warn(...)` | The same, but as a warning |

### You
`vesper.player()` gives a table, or `nil` when you're not in a world.

| Field | What it is |
|---|---|
| `x`, `y`, `z` | Where your feet are |
| `vx`, `vy`, `vz` | How fast you're moving, in blocks per tick |
| `yaw`, `pitch` | Where you're looking |
| `health`, `max_health`, `hunger` | |
| `on_ground` | `true` or `false` |
| `name` | Your name |
| `held` | The item in your hand, like `"diamond_sword"`. `""` when your hand is empty |
| `slot` | Your hotbar slot, 1-9 |
| `dimension` | `"Overworld"`, `"Nether"` or `"TheEnd"` |
| `addr` | Your memory address, for `mem.*` |

### Your effects
`vesper.effects()` gives a list of the potion effects you have.

| Field | What it is |
|---|---|
| `id` | The effect's number |
| `name` | Like `"speed"` or `"night_vision"` |
| `level` | 1 for the normal one, 2 for II, and so on |
| `seconds` | How long is left. `nil` if it never runs out |

```lua
for _, e in ipairs(vesper.effects()) do
    vesper.log(e.name .. " " .. e.level .. ", " .. (e.seconds and util.format_time(e.seconds) or "forever"))
end
```

### Players and mobs
`vesper.entities([range])` gives a list of everything near you, **nearest first**. `range` is in blocks: 64 if you leave it out, 1024 at most, and `0` means everything loaded.

| Field | What it is |
|---|---|
| `name` | A player's name, or the mob's |
| `id` | Like `"zombie"` or `"player"` |
| `kind` | `"Player"`, `"Hostile"`, `"Passive"`, `"Item"`, `"Vehicle"`, `"Armor stand"`, `"Projectile"`, `"XP"` or `"Other"` |
| `player` | `true` if it's a player |
| `x`, `y`, `z` | Where its feet are |
| `dist` | How far away it is, in blocks |
| `health`, `max_health` | |
| `held` | The item in its hand, `""` for nothing |
| `addr` | Its memory address, for `vesper.attack` or `mem.*` |

```lua
for _, e in ipairs(vesper.entities(32)) do
    if e.player then vesper.log(e.name .. " is " .. math.floor(e.dist) .. " blocks away") end
end
```

### Items
| Function | What it gives |
|---|---|
| `vesper.inventory()` | All 36 slots. 1-9 are the hotbar. Empty slots have `id` `""` |
| `vesper.armor()` | `{head =, chest =, legs =, feet =}` |
| `vesper.hand()`, `vesper.offhand()` | What's in your hand and offhand |
| `vesper.container()` | What's in the chest you have open (see Chests) |

Each item is a table:

| Field | What it is |
|---|---|
| `id` | Like `"diamond_sword"`. `""` for nothing |
| `count` | How many |
| `damage`, `max_damage` | How worn it is. `max_damage` is `0` if it doesn't wear out |
| `block` | `true` if it's a block you can place |
| `enchants` | A list of `{id =, level =}`. `id` is the game's number for the enchantment, like `9` for Sharpness |

```lua
for i, item in ipairs(vesper.inventory()) do
    if item.id == "golden_apple" then vesper.log(item.count .. " gapples in slot " .. i) end
end
```

### Chests
`vesper.container()` gives what's inside the chest, barrel or shulker box you have open, or `nil` when none is.

| Field | What it is |
|---|---|
| `screen` | The name of the screen that's open |
| `items` | One item per slot, the same tables as `vesper.inventory()`. Empty slots have `id` `""` |

Vesper only reads the chest while a plugin keeps asking, so call it from `on_tick` or `on_frame`. The very first call gives `nil` even with a chest open. It works for chests, ender chests, barrels, shulker boxes, hoppers, droppers and dispensers, but not furnaces.

```lua
function on_render()
    local chest = vesper.container()
    if not chest then return end
    local diamonds = 0
    for _, item in ipairs(chest.items) do
        if item.id == "diamond" then diamonds = diamonds + item.count end
    end
    draw.text(20, 20, diamonds .. " diamonds in here", vesper.accent())
end
```

### Blocks
| Function | What it does |
|---|---|
| `vesper.block(x, y, z)` | The block at that spot: `local name, data = vesper.block(x, y, z)`. **Only in `on_tick`.** Unloaded chunks usually read as `"air"` |
| `vesper.looking()` | What your crosshair is on. Works anywhere |

`vesper.looking()` gives a table with `type`, which is `"block"`, `"entity"` or `"none"`:
- For a block: `x`, `y`, `z`, `face` and `block` (its name).
- For an entity: `entity`, its address for `vesper.attack`.
- For both: `hit_x`, `hit_y`, `hit_z`, the exact spot.

A **face** is one side of a block. You can give it as a number or a name: `0` `"down"`, `1` `"up"`, `2` `"north"`, `3` `"south"`, `4` `"west"`, `5` `"east"`.

```lua
function on_tick()
    local me = vesper.player()
    if not me then return end
    if vesper.block(me.x, me.y - 1, me.z) == "lava" then vesper.chat("you're standing on lava") end
end
```

### Looking
| Function | What it does |
|---|---|
| `vesper.look(yaw, pitch)` | Turns your view to face that way |
| `vesper.turn(yaw, pitch)` | Turns your view by that much |
| `vesper.look_at(x, y, z)` | Turns your view to face a spot. Gives `true` if it worked |
| `vesper.server_look(yaw, pitch)` | Makes the server think you're looking there, without moving your screen. Call it with nothing to stop |

### Moving and keys
| Function | What it does |
|---|---|
| `vesper.move(forward, strafe, [jump], [sneak])` | Holds your movement keys. `forward` and `strafe` go from -1 to 1 (a positive `strafe` goes right). `jump` and `sneak` are `true` or `false`. All `0` lets go |
| `vesper.hold(key, [down])` | Holds a key down. `false` lets it go. Uses the same key names as `key_down` |
| `vesper.tap(key)` | Presses a key once |
| `vesper.select_slot(n)` | Switches to hotbar slot `n`, 1-9 |
| `vesper.set_velocity(x, y, z)` | Sets your speed, in blocks per tick. **Only in `on_tick`** |
| `vesper.stop()` | Lets go of every key, move and server look your plugin is holding |

`"Mouse 1"` and `"Mouse 2"` press your real mouse buttons, so holding `"Mouse 2"` eats, blocks with a shield or draws a bow. They're only pressed while Minecraft is in front and no menu is open.

Everything your plugin holds is let go when it switches off.

### Clicking
| Function | What it does |
|---|---|
| `vesper.click([button])` | Clicks whatever your crosshair is on. `"left"` (the default) or `"right"` |
| `vesper.attack(entity)` | Hits an entity and swings your arm. Give it one from `vesper.entities()`, or its `addr`. Gives `true` if it went through |
| `vesper.swing()` | Swings your arm |
| `vesper.use_block(x, y, z, [face])` | Right clicks a block. That opens it, or places what you're holding on that face. `face` is `"up"` if you leave it out |
| `vesper.mine(x, y, z, [face])` | Mines a block, like holding left click. Call it every tick: it gives `"mining"`, then `"broken"` when it's done, or `nil` if it can't. **Only in `on_tick`** |
| `vesper.stop_mining()` | Stops mining |

### Packets
Packets are the messages the server sends your game. Pick the ones you want with `vesper.watch_packet`, and `on_packet(id, name)` runs each time one comes in. You find out which packet arrived, but not what's inside it.

| Function | What it does |
|---|---|
| `vesper.watch_packet(packet)` | Starts watching a packet, by name like `"SetActorMotion"` or by number like `40`. Packets start coming in once you're in a world. Gives `false` if Vesper already knows that one can't be watched |
| `vesper.block_packet(packet, [on])` | Stops that packet before your game sees it, while your plugin is on. `false` lets them through again. Gives `false` for packets that can't be blocked, like the ones your connection needs. Blocking the wrong packet can break things in game, so switch the plugin off if it does |
| `vesper.packet_id(name)` | A packet's number from its name, `nil` if it's unknown |
| `vesper.packet_name(id)` | A packet's name from its number |

```lua
vesper.watch_packet("SetActorMotion")

function on_packet(id, name)
    vesper.log("got " .. name)
end
```

### Chat
`on_chat(line, user, message)` runs for every line that shows up in chat. `on_send(text)` runs when you send one, so you can change it or stop it.

```lua
function on_chat(line, user, message)
    if user and message:lower():find("gg") then vesper.log(user .. " said gg") end
end

function on_send(text)
    if text == "coords" then
        local me = vesper.player()
        if me then return string.format("I'm at %.0f %.0f %.0f", me.x, me.y, me.z) end
    end
end
```

### Sounds
| Function | What it does |
|---|---|
| `vesper.sound(name, [volume], [pitch])` | Plays one of Minecraft's own sounds. Only you hear it. `volume` and `pitch` are 1 if you leave them out. Gives `true` if it was sent to the game. A name the game doesn't know just stays silent |
| `vesper.stop_sound([name])` | Stops a sound, or every sound if you leave out the name |

The names are the ones `/playsound` uses, like `"random.orb"`, `"random.levelup"`, `"note.pling"` or `"random.anvil_land"`.

```lua
function on_hurt(amount, health)
    if health <= 6 then vesper.sound("note.pling", 1, 0.6) end
end
```

### The server
| Function | What it gives |
|---|---|
| `vesper.server()` | `{name =, address =, own_world =}`. `own_world` is `true` in your own world, and `address` is `nil` there. The whole thing is `nil` when you're not in one |
| `vesper.players()` | Everyone on the server's player list: `{name =, device =}` for each |
| `vesper.scoreboard()` | The board on the side of the screen: `{title =, lines = {{name =, score =}, ...}}`, top line first. `nil` when there isn't one |
| `vesper.ping()` | Your ping in milliseconds, `nil` when it's unknown |
| `vesper.fps()` | Your FPS |

```lua
local board = vesper.scoreboard()
if board then
    for _, line in ipairs(board.lines) do vesper.log(line.name) end
end
```

### Music
`vesper.music()` tells you what's playing in Spotify while Vesper's **Spotify** module is on. It gives `nil` when nothing is known.

| Field | What it is |
|---|---|
| `title`, `artist` | The song |
| `playing` | `true` or `false` |
| `pos`, `len` | Where the song is and how long it is, in seconds. `len` is `0` when it's unknown |
| `lyric` | The lyric line being sung right now, when there is one |

### Keys, screen and time
| Function | What it does |
|---|---|
| `vesper.key_down(key)` | `true` while a key is held. `key` is a name like `"G"`, `"Shift"` or `"Mouse 1"`, or a key code |
| `vesper.key_code(name)` | A key's code from its name. `0` if it's unknown |
| `vesper.in_world()` | `true` in a world or on a server |
| `vesper.menu_open()` | `true` while the ClickGUI, HUD Editor or a game screen like chat or your inventory is open |
| `vesper.time()` | A clock in seconds, handy for timers |
| `vesper.screen()` | Your screen size: `local w, h = vesper.screen()` |

### Other modules
You can **read** any module, but you can only **change** Workshop modules. Vesper's own are off limits.

| Function | What it does |
|---|---|
| `vesper.enabled(name)` | `true` or `false` for any module. `nil` if there's no module by that name |
| `vesper.get(module, setting)` | A setting's value as text, the way the config saves it. `nil` if it's not found |
| `vesper.toggle(name, [on])` | Switches a Workshop module on (`true`) or off (`false`). Leave `on` out to flip it |
| `vesper.set(module, setting, value)` | Changes a Workshop module's setting. Gives `true` if it worked |

### Colours
Colours are numbers. **Always make them with these two**. Hex written by hand comes out the wrong colour.

| Function | What it gives |
|---|---|
| `vesper.color(r, g, b, [a])` | A colour from 0-255 values. `a` is 255 if you leave it out |
| `vesper.accent([alpha])` | Your Vesper theme colour. `alpha` goes from 0 to 1 |
| `vesper.theme_color(offset, [alpha])` | A colour along your theme's gradient. `offset` goes from 0 to 1, so moving it over time makes your drawing flow with the theme |
| `vesper.theme()` | Your theme: `{name =, accent =, accent2 =, text =, dim =, background =}` |

## Drawing: `draw.*`
Drawing **only works in `on_render()`**. Positions are in screen pixels, with `0, 0` at the top left. Colours are optional and default to white.

| Function | What it draws |
|---|---|
| `draw.text(x, y, text, [colour], [size])` | Text in the HUD font, with a shadow |
| `draw.text_size(text, [size])` | Measures text: `local w, h = draw.text_size("hi")`. Works anywhere |
| `draw.rect(x1, y1, x2, y2, [colour], [rounding], [thickness])` | A box outline |
| `draw.fill(x1, y1, x2, y2, [colour], [rounding])` | A filled box |
| `draw.line(x1, y1, x2, y2, [colour], [thickness])` | A line |
| `draw.circle(x, y, radius, [colour], [thickness])` | A circle outline |
| `draw.fill_circle(x, y, radius, [colour])` | A filled circle |
| `draw.gradient(x1, y1, x2, y2, c1, c2, [c3], [c4])` | A filled box that fades. Two colours go top to bottom. Four are the corners: top left, top right, bottom right, bottom left |
| `draw.triangle(x1, y1, x2, y2, x3, y3, colour, [thickness])` | A triangle outline. `draw.fill_triangle` without `thickness` fills it |
| `draw.poly({x1, y1, x2, y2, ...}, colour, [thickness], [closed])` | Lines through every point, up to 1,024 points. `draw.fill_poly(points, colour)` fills the shape, up to 256 points |
| `draw.arc(x, y, radius, from, to, colour, [thickness])` | Part of a circle, in degrees. 0 is to the right and it goes clockwise. Good for rings that fill up |
| `draw.shadow(x1, y1, x2, y2, [size], [colour], [rounding])` | A soft shadow around a box. Draw it before the box |
| `draw.card(x1, y1, x2, y2, [alpha])` | A box in the same style as Vesper's own HUD, following your HUD **Look** (Vesper, Sterling or Glass) |
| `draw.clip(x1, y1, x2, y2)` | Anything drawn after it only shows inside that box, until `draw.unclip()` |
| `draw.font([name])` | Changes the font for the `draw.text` calls after it. `draw.fonts()` lists the names, like `"bold"`, `"mono"`, `"minecraft"`, `"pixel"`. Leave the name out to go back to normal. It resets every frame |
| `draw.text_centered(x, y, text, [colour], [size])` | Text centred on `x` |
| `draw.progress(x1, y1, x2, y2, fraction, colour, [back], [rounding])` | A bar filled from 0 to 1 |

To draw on something in the world, like a name over a player's head, use `vesper.to_screen(x, y, z)`. It turns a spot in the world into screen pixels: `local sx, sy = vesper.to_screen(x, y, z)`. It gives `nil` when the spot is behind you or off screen, and always in `on_tick`, so use it in `on_render` or `on_frame`.

### Drawing in the world
These take world coordinates instead of screen pixels, and sit in the world like a real thing. They show through walls, and boxes and lines hide while a menu is open.

| Function | What it draws |
|---|---|
| `draw.block(x, y, z, [colour], [fill])` | A box round one block. `fill` is a second colour for the inside |
| `draw.box3d(x1, y1, z1, x2, y2, z2, [colour], [thickness], [fill])` | A box between two corners |
| `draw.line3d(x1, y1, z1, x2, y2, z2, [colour], [thickness])` | A line between two spots |
| `draw.text3d(x, y, z, text, [colour], [size])` | Text centred on a spot. Gives `false` when that spot isn't on screen |

```lua
function on_render()
    local look = vesper.looking()
    if look.type == "block" then
        draw.block(look.x, look.y, look.z, vesper.accent(), vesper.accent(0.2))
    end
end
```

### Item icons
`draw.item(x, y, item, [size], [alpha])` draws an item's icon with its count and durability bar, with `x, y` as its top left corner. `item` is a name like `"diamond_sword"`, or an item table from `vesper.inventory()`, `vesper.armor()` and the rest.

```lua
function on_render()
    local worn = vesper.armor()
    for i, slot in ipairs({"head", "chest", "legs", "feet"}) do
        if worn[slot].id ~= "" then draw.item(20, 200 + i * 28, worn[slot], 24) end
    end
end
```

### HUD boxes: `hud.*`
Put `script.hud()` at the top of the file and your plugin becomes a HUD box. You can drag it around in the HUD Editor, and the spot is saved. `script.hud(x, y)` sets where it starts, from 0 to 1 across the screen.

| Function | What it does |
|---|---|
| `hud.origin()` | The box's top left corner: `local x, y = hud.origin()`. Draw from there |
| `hud.size(w, h)` | Tells the HUD Editor how big your box is, so it can be grabbed. Call it every time you draw |

## Windows: `ui.*`
Your plugin can have its own windows with buttons, sliders and text boxes. They show while the ClickGUI is open, in Vesper's own style, and you can drag them around. Make them in `on_gui()` with `ui.window`, and put everything that goes in the window inside its function.

```lua
local name, size, loud = "Steve", 4, false

function on_gui()
    ui.window("My plugin", function()
        ui.text("Hello " .. name)
        name = ui.input("Name", name, "type a name")
        size = ui.slider("Size", size, 1, 10, 1)
        loud = ui.checkbox("Loud", loud)
        if ui.button("Say hi") then vesper.chat("hi " .. name) end
    end, {w = 260, auto_size = true})
end
```

Widgets give back their new value, so set your variable to what they return. Most also give a second value, `true` on the frame it changed.

| Function | What it gives |
|---|---|
| `ui.window(title, fn, [options])` | A window. `options` can have `x`, `y`, `w`, `h`, `auto_size = true` (fits what's in it) and `no_title = true`. Up to 8 per plugin |
| `ui.text(text, [colour])` | A line of text |
| `ui.button(label, [w], [h])` | `true` when it's clicked |
| `ui.checkbox(label, value)` | `true` or `false` |
| `ui.slider(label, value, min, max, [step])` | A number |
| `ui.input(label, text, [hint])` | A text box. `hint` shows while it's empty |
| `ui.combo(label, value, options)` | A pick list. Give it the picked option's name to get a name back, or its number (1 is the first) to get a number |
| `ui.color(label, colour)` | A colour picker |
| `ui.collapsing(label, fn)` | A section you can fold away. `fn` draws what's inside |
| `ui.progress(fraction, [label])` | A bar filled from 0 to 1 |
| `ui.separator()`, `ui.spacing()` | A line, or a bit of space |
| `ui.same_line([spacing])` | Puts the next widget next to the last one instead of under it |
| `ui.width(w)` | How wide the next widget is |
| `ui.tooltip(text)` | Shows `text` while the mouse is over the last widget |
| `ui.hovered()` | `true` while the mouse is over the last widget |

Give two widgets the same label and they'll fight over clicks. Add `##` and anything after it to tell them apart: `ui.button("Go##1")` and `ui.button("Go##2")` both show "Go".

## Timers and waiting
| Function | What it does |
|---|---|
| `vesper.after(seconds, fn)` | Runs `fn` once, that many seconds from now. Gives an id |
| `vesper.every(seconds, fn)` | Runs `fn` over and over, that often. Gives an id |
| `vesper.cancel(id)` | Stops a timer from `after` or `every`, or a task. Gives `false` if it was already done |
| `vesper.spawn(fn, ...)` | Starts a task: `fn` runs alongside your plugin and can wait. Gives an id you can `cancel` |
| `vesper.wait([seconds])` | **Only inside a task.** Pauses the task for that long, or for one frame with no number. The game keeps running while it waits |

Timers and tasks run on the frame, before `on_frame`. They stop when the module is switched off. You can have up to 256 timers and 64 tasks at once.

```lua
function on_enable()
    vesper.spawn(function()
        vesper.chat("3")
        vesper.wait(1)
        vesper.chat("2")
        vesper.wait(1)
        vesper.chat("1")
        vesper.wait(1)
        vesper.chat("go!")
    end)
end
```

## Plugins talking to each other
| Function | What it does |
|---|---|
| `vesper.emit(name, ...)` | Sends an event to every other plugin that's on. They get it next frame in `on_event(name, ...)`. Up to 16 values, each `nil`, `true`/`false`, a number or text |
| `vesper.share(key, value)` | Puts a value where every plugin can read it. `nil` takes it out |
| `vesper.shared(key)` | Reads a value any plugin shared, `nil` if there isn't one |

Shared values are gone when you eject Vesper. To keep something, use `storage`.

## Saved data: `storage.*`
Each plugin gets its own little save file, kept when you close the game. It's in `scripts\data`, named after your plugin.

| Function | What it does |
|---|---|
| `storage.get(key, [default])` | A saved value, or `default` (`nil` if you leave it out) |
| `storage.set(key, value)` | Saves a value: `true`/`false`, a number or text. `nil` deletes it. Gives `false` when it's over the limits |
| `storage.keys()` | A list of everything saved |
| `storage.clear()` | Deletes everything this plugin saved |

```lua
local kills = storage.get("kills", 0)

function on_chat(line)
    if line:find("You killed") then
        kills = kills + 1
        storage.set("kills", kills)
    end
end
```

## Helpers: `util.*` and `ease.*`
Small things you'd otherwise write yourself.

| Function | What it does |
|---|---|
| `util.clamp(v, lo, hi)`, `util.lerp(a, b, t)`, `util.map(v, a1, b1, a2, b2)` | Keep a number in a range, blend two numbers, or move a number from one range to another |
| `util.round(n, [places])` | Rounds, to `places` decimals if you give it |
| `util.dist(x1, y1, z1, x2, y2, z2)`, `util.dist2d(x1, z1, x2, z2)` | How far apart two spots are |
| `util.angle_to(x, y, z)` | The yaw and pitch you'd need to look at a spot: `local yaw, pitch = util.angle_to(x, y, z)` |
| `util.approach(current, target, speed, dt)` | Slides a number smoothly toward a target. Call it every frame with `dt` |
| `util.anim(start, [speed])` | A number that animates by itself: `a:to(1)` sets where it's going, `a:update(dt)` moves it and gives the value, and `a:set(0)` jumps straight there |
| `util.cooldown(seconds)` | Gives a function that says `true` at most once every that many seconds |
| `util.pressed(key)` | `true` once when a key goes down, not the whole time it's held. Call it every frame |
| `util.list(text, [sep])` | Turns `"stone, dirt, sand"` into a list. Handy with `script.text` |
| `util.split(s, [sep])`, `util.trim(s)`, `util.starts(s, prefix)`, `util.ends(s, suffix)` | Text helpers |
| `util.format_time(seconds)`, `util.commas(n)` | `"1:05"` and `"1,234,567"` |
| `util.contains(t, v)`, `util.keys(t)`, `util.copy(t)` | Table helpers |
| `util.rgb(r, g, b, [a])`, `util.hsv(h, s, v, [a])` | Make a colour. In `hsv`, `h` goes from 0 to 1 around the rainbow |
| `util.rainbow([speed], [offset], [alpha])` | A colour that cycles through the rainbow over time |
| `util.mix(c1, c2, t)`, `util.fade(colour, mult)`, `util.unpack_color(colour)` | Blend two colours, make one see-through, or get its `r, g, b, a` back |
| `ease.out_cubic(t)` and friends | Turn a straight 0-to-1 into a smoother one for animations. There's `linear`, `in_quad`, `out_quad`, `in_out_quad`, `in_cubic`, `out_cubic`, `in_out_cubic`, `out_back`, `out_elastic` and `out_bounce` |

## Memory: `mem.*` (advanced)
This is for people who know reverse engineering. Addresses are plain whole numbers. A bad address won't crash the game: a failed read gives `nil` and a failed write gives `false`. Writing the wrong value to a good address still can, though. Vesper's own code and hooks can't be written to.

**`mem` is full trust.** Raw memory gets around every other rule in this guide, so a plugin that uses it can do anything on your PC. Vesper warns you about that before you allow one someone sent you.

| Function | What it does |
|---|---|
| `mem.base()` | Where `Minecraft.Windows.exe` starts |
| `mem.scan("48 8B ?? 05")` | An IDA-style pattern scan in the game. Gives the first hit or `nil`. Results are cached, so scanning every frame is fine |
| `mem.sig(name)` | One of Vesper's own named signatures, like `"Actor::getNameTag"`. The names are in the Discord |
| `mem.off(name)` | One of Vesper's named offsets, like `"Actor.rotation"`. `nil` if the name is unknown |
| `mem.rel(addr, [at], [len])` | Follows a rip-relative instruction. The defaults (`3`, `7`) fit `mov` / `lea reg, [rip + x]` |
| `mem.chain(addr, {o1, o2, ...})` | Follows a pointer chain, `[[addr] + o1] + o2...`, up to 64 offsets |
| `mem.player()` | Your player's address. `nil` outside a world |
| `mem.read_u8/i8/u16/i16/u32/i32/u64/i64/ptr(addr)` | Reads a whole number |
| `mem.read_float/double/bool(addr)` | Reads a decimal or a true/false |
| `mem.read_string(addr, [max])` | Reads text up to the first zero byte, 256 bytes unless you give a `max` |
| `mem.read_bytes(addr, count)` | Reads raw bytes as a Lua string |
| `mem.write_u8/i8/.../i64(addr, value)` | Writes a whole number. Gives `true` if it worked |
| `mem.write_float/double/bool(addr, value)` | Writes a decimal or a true/false |
| `mem.write_string(addr, text)` | Writes text with a zero byte on the end |
| `mem.write_bytes(addr, data)` | Writes exactly the bytes you give it |

Each read or write can be up to 1 MB.

## What Lua has in here
You get Lua 5.4 with `string`, `table`, `math`, `utf8` and `coroutine`.

To keep you safe, `io`, `os`, `require`, `debug`, `dofile`, `loadfile` and `string.dump` are left out, `load()` only takes text, and `__gc` can't be used. `collectgarbage` only takes `"collect"`, `"step"`, `"count"` and `"isrunning"`. Use `vesper.time()` for time.

### Limits
| Limit | |
|---|---|
| Each callback | About 5 million Lua instructions, or 1 second. Past that it stops with "script took too long". `on_packet` shares what `on_frame` left that frame |
| Patterns | `string.find`, `match`, `gmatch` and `gsub` stop with "pattern too complex" if a pattern takes too long |
| Text | Chat, logs and drawn text are cut at 4,096 characters, and what `on_send` gives back at 4,000 |
| Lists | `table.move`, and `table.insert` / `table.remove` at a position, refuse lists over 16 million items. `table.sort` refuses over 1 million |
| Memory | 256 MB per plugin |
| Drawing | 50,000 draw calls per frame, and the same again for `ui` calls. `draw.box3d`, `draw.block` and `draw.item` count as 4 each. Text can be up to size 300, and `draw.clip` can be 32 deep |
| Settings | 256 characters in a `script.text`, 256 options in a `script.list`, 64 in a `script.mode` |
| Sounds | 8 every twentieth of a second, shared by all plugins. `volume` goes from 0 to 4 and `pitch` from 0.1 to 4 |
| Windows | 8 per plugin. 64 options in a `ui.combo`, and about 1,000 characters in a `ui.input` |
| Timers and tasks | 256 timers and 64 tasks at once |
| Events | 16 values per `vesper.emit`, with text cut at 4,096 characters |
| Shared values | 1,024 between all plugins. Text is cut at 64 KB |
| Saved data | 1,000 keys, 64 KB per value, 1 MB per plugin. A key can be up to 256 characters, same for `vesper.share` |
| `mem` | 1 MB per read or write |

### When Minecraft updates
After a Minecraft update, every plugin is switched off once at startup, because an update can break `mem` code. Switch them back on once you know they still work.

## Errors you might see
These stop the plugin. The Console shows which line they came from.

| Error | What to do |
|---|---|
| `settings have to be declared at the top of the script, not inside a function` | Move your `script.bool`, `script.slider`... calls to the top of the file |
| `draw functions only work inside on_render` | Move your `draw.*` calls into `on_render` |
| `vesper.block only works inside on_tick` | Move it into `on_tick`. Same for `set_velocity` and `mine` |
| `put script.hud() at the top of the script first` | Add `script.hud()` at the top before using `hud.*` |
| `script took too long (stuck in a loop?)` | A loop that never ends, or too much work in one go. Spread it over several frames |
| `too many draw calls in one frame` | You're drawing more than the limit. Skip what's far away or off screen |
| `number is inf or nan` | A sum went wrong before the call, often a divide by zero |
| `colour expected (a number from vesper.color)` | You gave something that isn't a colour. Check the order of the values |
| `unknown key` | `vesper.hold` or `vesper.tap` got a key name it doesn't know |
| `slot has to be 1 to 9` | `vesper.select_slot` got a slot that isn't on the hotbar |
| `pattern too complex` | A `string.find` / `match` / `gsub` pattern did too much work. Make it simpler or search a smaller string |
| `ui.window only works inside on_gui` | Move your `ui.window` into `on_gui` |
| `ui functions only work inside ui.window in on_gui` | Put your `ui.button`, `ui.slider`... calls inside the window's function |
| `vesper.wait only works inside a vesper.spawn task` | Wrap the code that waits in `vesper.spawn(function() ... end)` |
| `too many timers (256 at most)` / `too many tasks (64 at most)` | You're starting new ones without the old ones finishing. Cancel them, or reuse one `vesper.every` |
| `only nil, booleans, numbers and strings can go here` / `storage takes nil, booleans, numbers and strings` | `vesper.emit`, `vesper.share` and `storage.set` can't take tables |

These are only warnings in the Console. The plugin keeps running, but that call did nothing:

| Warning | What it means |
|---|---|
| `only game commands work here, like /time set day` | `vesper.command` got something that doesn't start with `/` |
| `only works on Workshop modules` | You tried to switch or change one of Vesper's own modules |

## Examples
### Coords and a low-health warning
This is the plugin you get from **New plugin**.

```lua
-- description: Your coords on screen, and a heads up when your health gets low
script.bool("Show coords", true)
script.slider("Warn at", 6, 1, 20, 1)

local warned = false

function on_enable()
    warned = false
end

function on_frame(dt)
    local me = vesper.player()
    if not me then return end
    local warnAt = script.get("Warn at")
    if me.health <= warnAt and not warned then vesper.notify("Low health", "find some food") end
    warned = me.health <= warnAt
end

function on_render()
    local me = vesper.player()
    if not script.get("Show coords") or not me then return end
    local text = string.format("%.0f, %.0f, %.0f", me.x, me.y, me.z)
    local w, h = vesper.screen()
    local tw = draw.text_size(text)
    draw.fill(w / 2 - tw / 2 - 8, 40, w / 2 + tw / 2 + 8, 66, vesper.color(0, 0, 0, 150), 6)
    draw.text(w / 2 - tw / 2, 45, text, vesper.accent())
end
```

### Press a key to share your coords
```lua
-- description: Press a key to put your coords in chat
script.key("Key", "G")
script.bool("Send to everyone", false, "Off = only you see it")

local was = false

function on_frame(dt)
    local down = vesper.key_down(script.get("Key"))
    if down and not was and not vesper.menu_open() then
        local me = vesper.player()
        if me then
            local text = string.format("I'm at %.0f %.0f %.0f in the %s", me.x, me.y, me.z, me.dimension)
            if script.get("Send to everyone") then vesper.say(text) else vesper.chat(text) end
        end
    end
    was = down
end
```

### A movable box of nearby players
```lua
-- description: Players near you, in a box you can move in the HUD Editor
script.hud(0.01, 0.3)
script.slider("Range", 32, 8, 128, 4)
script.color("Title colour", 255, 255, 255)

function on_render()
    local x, y = hud.origin()
    local lines = {}
    for _, e in ipairs(vesper.entities(script.get("Range"))) do
        if e.player then lines[#lines + 1] = string.format("%s  %.0fm", e.name, e.dist) end
        if #lines >= 8 then break end
    end
    if #lines == 0 then lines[1] = "Nobody nearby" end

    local _, lh = draw.text_size("A")
    local w = draw.text_size("Nearby players") + 16
    for _, l in ipairs(lines) do w = math.max(w, draw.text_size(l) + 16) end
    local h = 12 + lh * (#lines + 1) + 4

    draw.fill(x, y, x + w, y + h, vesper.color(0, 0, 0, 140), 6)
    draw.text(x + 8, y + 6, "Nearby players", script.get("Title colour"))
    for i, l in ipairs(lines) do
        draw.text(x + 8, y + 10 + lh * i, l, vesper.color(220, 220, 220))
    end
    hud.size(w, h)
end
```

### Highlight the blocks you pick
```lua
-- description: Puts a box round blocks near you, pick which ones in the settings
script.list("Blocks", {"diamond_ore", "deepslate_diamond_ore", "ancient_debris", "gold_ore", "iron_ore", "chest"}, {"diamond_ore", "deepslate_diamond_ore"})
script.slider("Range", 8, 2, 16, 1)

local found, building = {}, {}
local layer = nil

-- one layer of blocks a tick, so it never lags
function on_tick()
    local me = vesper.player()
    if not me then return end
    local r = script.get("Range")
    layer = layer or -r
    local want = {}
    for _, id in ipairs(script.get("Blocks")) do want[id] = true end
    local px, py, pz = math.floor(me.x), math.floor(me.y), math.floor(me.z)
    for x = -r, r do
        for z = -r, r do
            local name = vesper.block(px + x, py + layer, pz + z)
            if name and want[name] then building[#building + 1] = {px + x, py + layer, pz + z} end
        end
    end
    layer = layer + 1
    if layer > r then found, building, layer = building, {}, nil end
end

function on_render()
    for _, b in ipairs(found) do draw.block(b[1], b[2], b[3], vesper.accent(), vesper.accent(0.15)) end
end
```

### A sound and a counter for your hits
```lua
-- description: Counts your hits, with a sound for every 10 and a note when you die
script.text("Sound", "random.orb", "Any sound /playsound knows")

local hits = 0

function on_attack(entity)
    hits = hits + 1
    if hits % 10 == 0 then
        vesper.sound(script.get("Sound"))
        vesper.notify("Hits", hits .. " so far")
    end
end

function on_death(x, y, z)
    vesper.chat(string.format("you died at %.0f %.0f %.0f after %d hits", x, y, z, hits))
    hits = 0
end
```

### Hit the nearest hostile mob
```lua
-- description: Looks at and hits the nearest hostile mob in reach
script.slider("Reach", 3, 1, 6, 0.5)
script.slider("Hits a second", 8, 1, 20, 1)

local wait = 0

function on_tick()
    wait = wait - 1
    if wait > 0 then return end
    for _, e in ipairs(vesper.entities(script.get("Reach"))) do
        if e.kind == "Hostile" then
            vesper.look_at(e.x, e.y + 1, e.z)
            vesper.attack(e)
            wait = math.floor(20 / script.get("Hits a second"))
            return
        end
    end
end
```

### Names over players' heads
```lua
-- description: Shows players' names and health over their heads
function on_render()
    for _, e in ipairs(vesper.entities(64)) do
        if e.player then
            local sx, sy = vesper.to_screen(e.x, e.y + 2.2, e.z)
            if sx then
                local text = string.format("%s  %.0f", e.name, e.health)
                local tw = draw.text_size(text)
                draw.text(sx - tw / 2, sy, text, vesper.accent())
            end
        end
    end
end
```

### Lyrics that follow your music
```lua
-- description: The current Spotify lyric under your crosshair, in your theme's colours
script.slider("Size", 22, 12, 48, 1)

function on_render()
    local song = vesper.music()
    if not song or not song.playing or not song.lyric then return end
    local w, h = vesper.screen()
    local size = script.get("Size")
    local tw, th = draw.text_size(song.lyric, size)
    local x, y = w / 2, h / 2 + 60
    draw.shadow(x - tw / 2 - 14, y - 8, x + tw / 2 + 14, y + th + 8, 14)
    draw.card(x - tw / 2 - 14, y - 8, x + tw / 2 + 14, y + th + 8)
    draw.text_centered(x, y, song.lyric, vesper.theme_color(vesper.time() * 0.2), size)
    if song.len > 0 then
        draw.progress(x - tw / 2, y + th + 4, x + tw / 2, y + th + 6, song.pos / song.len, vesper.accent())
    end
end
```

## What plugins can't do
Some of these are blocked to keep you safe, and some just aren't in Vesper yet. If you need one, ask in the Discord.
- **Your own sounds.** Plugins can play Minecraft's sounds, but not your own sound files, and they can't hear any audio. They can follow the song through `vesper.music()`, but only when the Spotify module is on, and only to the second, not the beat.
- **Files.** Plugins can't read or write files. All they can save is their own settings and their `storage`.
- **Internet.** No web requests, webhooks or Discord bots.
- **Your PC.** Plugins can't run programs or use your clipboard.
- **Other files.** A plugin is one file. It can't load code from another plugin, but plugins can talk with `vesper.emit` and `vesper.share`.
- **Vesper's own modules.** Plugins can read them, but can't switch them or change their settings, and can't run `.` commands.
- **Menus while you play.** Windows only show while the ClickGUI is open. During play there's no mouse, so a HUD can be drawn but not clicked.
- **Pictures.** Plugins can draw item icons and use Vesper's fonts, but can't show your own images.
- **Other players' events.** The events are about you. For things that happen to other players, check for them yourself in `on_tick`.
- **Packet contents.** Plugins see which packets come in and can block them, but can't see what's inside them or send their own. For chat, use `on_chat` and `on_send`.
- **Closed chests.** Plugins only see inside a chest while you have it open, and they can't move items around.
- **Far away things.** Plugins only see what your game has loaded.
- **Slow code.** `vesper.wait` pauses a task without lagging the game, but a long loop in one go still does. Spread big jobs over several frames.

Made something good? If it's good, we might add it to Vesper as a real module with our own touch, and you'll get the credit.
