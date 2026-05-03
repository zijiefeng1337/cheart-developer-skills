# Cheart Scripts API Reference

This document contains a consolidated reference for the Cheart Scripts API, synthesized from the official documentation.

## Core Mandates & Environment
- **Language:** BeanShell 3.0 (BSH).
- **Pitfall:** Colors are `long`. `0xFF00FF00` is a `long`. Don't cast to `int`.
- **Pitfall:** Variable scoping in `if/else` requires prior initialization.
- **Timing:** `me.setRotation` and `me.placeBlock` MUST be in `player_update`.
- **Timing:** `render.*` in `render_2d`/`render_screen`. `render3d.*` in `render_3d`.

---

## 1. Top-Level Objects

### `me` (Context)
- **Chat/Log:** `log(msg)`, `chat(msg)`, `subChat(msg)`, `clientCommand(msg)`, `baritoneCommand(msg)`.
- **Player/World:** `getPlayer()`, `getWorld()`, `getServer()`, `getUsername()`, `isMoving()`, `getFPS()`.
- **Properties (Self):** `getBool(key)`, `getInt(key)`, `getNumber(key)`, `setBool(key, val)`, etc.
- **Movement/Rotation:** `getMovementDelta()`, `setMovementDelta(x, y, z)`, `getRotation()`, `setRotation(yaw, pitch, speed, moveFix)`.
- **Actions:** `attack(entity)`, `dropItem(slot)`, `swapItem(inv, hotbar)`, `placeBlock(x, y, z, face, hand)`.
- **Raytrace:** `raycast(range)`, `raycastBlock(range)`, `raycastEntity(range)`.
- **Screen:** `registerScreen(name)`, `openScreen(name)`, `closeScreen()`.
- **Misc:** `async(methodName)`, `unsafe()`.

### `moduleManager`
- **Query:** `get(name)`, `self()`, `all()`, `byCategory(cat)`, `isEnabled(name)`.
- **Toggle:** `enable(name)`, `disable(name)`, `toggle(name)`.

### `inventory`
- **Slots:** `getSlot()`, `setSlot(slot)`, `getStackInSlot(slot)`, `getSize()`.
- **Container:** `getChest()`, `getChestSize()`, `getStackInChestSlot(slot)`.
- **Interaction:** `click(slot, button, mode)` (Modes: 0=PICKUP, 1=QUICK_MOVE, 2=SWAP, 4=THROW).
- **Spoofing:** `startSpoof(slot)`, `stopSpoof()`, `switchTo(slot)`, `switchBack()`.

### `packet`
- **Send:** `send(PacketView)`, `sendNoEvent(PacketView)`, `sendSequenced(methodName)`.
- **Factories:** `createServerboundChatPacket(msg)`, `createServerboundSwingPacket(hand)`, `createServerboundMovePlayerPacketPos(x,y,z,onGround)`, etc.

### `render` (2D)
- **Rects:** `rect(x,y,w,h,color)`, `outline(x,y,w,h,thick,color)`, `round(x,y,w,h,rad,color)`.
- **Text:** `text(str,x,y,color)`, `textCentered(str,cx,y,color)`, `textWidth(str)`.
- **Projection:** `worldToScreen(x,y,z)`, `worldBoxToScreenEntity(entity)`.

### `render3d` (3D)
- **Boxes:** `box(minX,minY,minZ, maxX,maxY,maxZ, color)`, `boxEntity(entity, color)`.
- **Text:** `text(str, x,y,z, scale, shadow)`.
- **Utility:** `clearDepth()`, `interpolatedPos(entity)`.

### `bridge` (Cross-script)
- **Shared Map:** `add(key, val)`, `get(key)`, `has(key)`.
- **Methods:** `addPublicMethod(ns, name)`, `invokePublicMethod(ns, name, args...)`.

---

## 2. API Objects

### `Entity`
- `getId()`, `getName()`, `getPosition()`, `getMotion()`, `isOnGround()`, `isDead()`, `distanceTo(other)`.
- **LivingEntity:** `getHealth()`, `getMaxHealth()`, `getHeldItem()`, `getPotionEffects()`, `isConsuming()`.
- **LocalPlayer:** `jump()`, `setSpeed(bps)`, `sendChatMessage(msg)`.

### `World`
- `getEntity(id)`, `getEntities()`, `getPlayerEntities()`, `getBlockAt(x,y,z)`, `isAir(x,y,z)`.
- `getTime()`, `getDimension()`, `getScoreboard()`.

### `ItemStack`
- `isEmpty()`, `getCount()`, `getName()`, `getId()`, `isEnchanted()`, `getEnchantmentLevel(id)`.

### `Block`
- `getType()`, `getName()`, `getPosition()`, `isAir()`, `isSolid()`.

---

## 3. Events Reference
- `tick`: Every tick.
- `player_update`: Required for rotations/block place.
- `render_2d` / `render_3d`: Drawing.
- `send_packet` / `receive_packet`: Packet intercept.
- `chat`: Message intercept.
- `key_pressed`: Input.

---

## 4. Annotations
- `@Module(name, category, key, defaultEnabled)`
- `@Command(name, aliases, description)`
- `@EventTarget(events, priority)`
- `@OnLoad`, `@OnUnload`, `@OnEnable`, `@OnDisable`
