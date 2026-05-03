# Cheart Scripts Development Skill

This skill provides comprehensive knowledge and patterns for developing scripts for the Cheart client using BeanShell 3.0.

## Environment Overview
- **Language:** BeanShell 3.0 (Scripting language, loosely based on Java)
- **Host:** Minecraft 1.20.1 Forge 47.3+, Java 17
- **Script Location:** Opened via `.scripts folder` command in-game.
- **Reloading:** Use `.scripts reload [<name>]` to apply changes without restarting.

## Top-Level Objects
| Name | Description |
| :--- | :--- |
| `me` | Player, world, chat, movement, raytrace, and async tasks. |
| `moduleManager` | Query or toggle all Cheart modules. |
| `inventory` | Inventory, containers, and slot spoofing. |
| `packet` | 47+ Serverbound packet factories and sending. |
| `notify` | Right-side notifications. |
| `bridge` | Cross-script data sharing and method calls. |
| `render` | 2D GUI drawing and world-to-screen projection. |
| `render3d` | 3D world drawing. |

## Critical Pitfalls (AI MUST KNOW)
1. **Color Handling:** Hex literals (e.g., `0xFF4CAF50`) are `long` in BSH. API color parameters are `long`. **Never** cast them to `int` as it will throw errors for values > `Integer.MAX_VALUE`.
2. **Event Values:** Use specific methods like `event.getInt("button")` or `event.getNumber("x")`. Avoid `(int)` or `(Number)` casts on `event.get("...")`.
3. **Variable Scoping:** Variables defined inside `if/else` blocks without prior initialization become block-scoped. Initialize them before the block.
4. **Callbacks:** Use method name strings for callbacks (e.g., `vm.registerButton("id", "Name", "onBtnClick")`). You cannot implement Java interfaces directly.

## Timing Rules
- `me.setRotation` / `me.placeBlock`: **Must** be in `player_update` event.
- `render.*`: **Must** be in `render_2d` or `render_screen`.
- `render3d.*`: **Must** be in `render_3d` (usually `post` phase).
- `HttpClient.*`: **Must** be wrapped in `me.async("methodName")` to avoid freezing the game.

## Common Templates

### 1. Basic Module with Slider
```java
@Module(name="Example", category="PLAYER", defaultEnabled=false)
void meta(vm) {
    vm.registerSliderDouble("speed", "Speed", 0.0, 5.0, 2.0, 0.1);
}

@EventTarget(events="tick")
void onTick(event) {
    p = me.getPlayer();
    if (p == null) return;
    double speed = me.getNumber("speed");
}
```

### 2. 2D ESP (Box)
```java
@EventTarget(events="render_2d")
void onRender(e) {
    self = me.getPlayer();
    if (self == null) return;
    for (ent : me.getWorld().getPlayerEntities()) {
        if (ent.getId() == self.getId()) continue;
        r = render.worldBoxToScreenEntity(ent);
        if (r == null) continue;
        render.outline(r[0], r[1], r[2]-r[0], r[3]-r[1], 1.0, 0xFF00FF00);
    }
}
```

### 3. Asynchronous HTTP Request
```java
volatile String pendingMsg = null;

@Command(name="check")
void exec(args) { me.async("fetchData"); }

void fetchData() {
    r = HttpClient.get("https://api.example.com");
    if (r.isOk()) pendingMsg = r.body;
}

@EventTarget(events="tick")
void onTick(e) {
    if (pendingMsg != null) {
        me.log(pendingMsg);
        pendingMsg = null;
    }
}
```

## Annotations Reference

### @Module
Mark a script as a toggleable module.
```java
@Module(name="Foo", category="COMBAT", description="...", key=-1, defaultEnabled=false)
void meta(valueManager) { /* Register properties here */ }
```
- **name**: Display name.
- **category**: `COMBAT`, `EXPLOIT`, `MOVE`, `PLAYER`, `VISUAL`, `WORLD`.
- **key**: Default GLFW keycode.
- **defaultEnabled**: Enable on load.

### @Command
Register a chat command.
```java
@Command(name="hi", aliases="hey,hello", description="...")
void exec(args) { /* args[0] is command name, args[1+] are params */ }
```

### @EventTarget
Subscribe to events.
```java
@EventTarget(events="tick", priority="MEDIUM")
void onTick(event) { }
```
- **events**: Event name (connect multiple with `+`).
- **priority**: `VERY_LOW`, `LOW`, `MEDIUM`, `HIGH`, `VERY_HIGH`.

### Lifecycle Annotations
- `@OnLoad`: Called after script load.
- `@OnUnload`: Called before script unload.
- `@OnEnable`: Called when module enabled.
- `@OnDisable`: Called when module disabled.

## Project Examples
Full project examples (Scaffold, ESP, Click GUI) are available in [PROJECT_EXAMPLES.md](./PROJECT_EXAMPLES.md).

## API Reference
Detailed API documentation is available in [API_REFERENCE.md](./API_REFERENCE.md).

### Quick Summary:
- **me**: Context, log, chat, movement, rotation, raytrace.
- **moduleManager**: Toggle/Query modules.
- **inventory**: Slot control, clicking, spoofing.
- **packet**: Packet factories and sending.
- **render / render3d**: 2D and 3D drawing.
- **bridge**: Cross-script communication.
- **Entity / World / Block / ItemStack**: Core game object wrappers.

## Commands
- `.scripts list`: List all scripts.
- `.scripts reload`: Reload all scripts.
- `.scripts events`: View active event subscriptions.
