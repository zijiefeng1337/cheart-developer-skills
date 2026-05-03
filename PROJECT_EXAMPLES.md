# Cheart Scripts Complete Project Examples

This document contains full source code for several project-level examples for Cheart Scripts.

---

## 1. Scaffold (Simple Grim Scaffold)
A basic bridge-building script that handles rotation, block placing, and slot switching.

```java
int RADIUS_XZ = 3;
int RADIUS_Y = 2;
double REACH = 4.5;
double REACH_SQ  = REACH * REACH;
String[] FACES = new String[]{ "UP", "DOWN", "NORTH", "SOUTH", "WEST", "EAST" };
int[] DX = new int[]{ 0, 0, 0, 0,-1, 1 };
int[] DY = new int[]{ 1,-1, 0, 0, 0, 0 };
int[] DZ = new int[]{ 0, 0,-1, 1, 0, 0 };
float lastYaw = 0f;
float lastPitch = 0f;
boolean hasLastRot = false;
int baseX; int baseY; int baseZ;
String targetFace;

@Module(name="Scaffold2", category="MOVE", description="Simple Scaffold", defaultEnabled=false)
void meta(valueManager) {
    valueManager.registerSliderDouble("rotation_speed", "Rotation Speed", 30.0, 180.0, 180.0, 5.0);
    valueManager.registerBoolean("move_fix", "Move Fix", true);
    valueManager.registerBoolean("keep_rotation", "Keep Rotation", true);
}

@EventTarget(events="player_update")
void onPlayerUpdate(event) {
    player = me.getPlayer();
    if (player == null) return;

    double rotationSpeed = me.getNumber("rotation_speed");
    boolean moveFix = me.getBool("move_fix");
    boolean keepRotation  = me.getBool("keep_rotation");

    if (findTarget(player)) {
        int blockSlot = findBlockSlot();
        if (blockSlot < 0) { moduleManager.self().disable(); return; }

        int currentSlot = inventory.getSlot();
        if (blockSlot != currentSlot) inventory.switchTo(blockSlot);

        double[] hit = faceCenter(baseX, baseY, baseZ, targetFace);
        float[] rot = me.getRotation(hit[0], hit[1], hit[2]);

        me.setRotation(rot[0], rot[1], (float) rotationSpeed, moveFix);
        me.placeBlock(baseX, baseY, baseZ, targetFace, "MAIN_HAND");
        lastYaw = rot[0]; lastPitch = rot[1]; hasLastRot = true;
    } else if (keepRotation && hasLastRot) {
        me.setRotation(lastYaw, lastPitch, (float) rotationSpeed, moveFix);
    }
}

int findBlockSlot() {
    int cur = inventory.getSlot();
    if (cur >= 0 && cur < 9) {
        cs = inventory.getStackInSlot(cur);
        if (cs != null && !cs.isEmpty() && cs.isBlock()) return cur;
    }
    for (int i = 0; i < 9; i++) {
        s = inventory.getStackInSlot(i);
        if (s != null && !s.isEmpty() && s.isBlock()) return i;
    }
    return -1;
}

boolean findTarget(player) {
    world = me.getWorld();
    if (world == null) return false;
    pos = player.getPosition();
    int tx = (int) Math.floor(pos.x);
    int ty = (int) Math.floor(pos.y) - 1;
    int tz = (int) Math.floor(pos.z);
    if (!world.isReplaceable(tx, ty, tz)) return false;
    
    double tcx = tx + 0.5; double tcy = ty + 0.5; double tcz = tz + 0.5;
    double bestDistSq = Double.MAX_VALUE;
    boolean found = false;

    for (int dx = -RADIUS_XZ; dx <= RADIUS_XZ; dx++) {
        for (int dy = -RADIUS_Y; dy <= 0; dy++) {
            for (int dz = -RADIUS_XZ; dz <= RADIUS_XZ; dz++) {
                int cx = tx + dx; int cy = ty + dy; int cz = tz + dz;
                if (world.isReplaceable(cx, cy, cz) || world.isInteractable(cx, cy, cz)) continue;
                
                double pcx = cx + 0.5 - pos.x; double pcy = cy + 0.5 - pos.y; double pcz = cz + 0.5 - pos.z;
                if (pcx * pcx + pcy * pcy + pcz * pcz > REACH_SQ) continue;

                int bestFaceIdx = pickBestFace(cx, cy, cz, tx, ty, tz, world);
                if (bestFaceIdx < 0) continue;

                double ddx = cx + 0.5 - tcx; double ddy = cy + 0.5 - tcy; double ddz = cz + 0.5 - tcz;
                double distSq = ddx * ddx + ddy * ddy + ddz * ddz;
                if (distSq < bestDistSq) {
                    bestDistSq = distSq; baseX = cx; baseY = cy; baseZ = cz;
                    targetFace = FACES[bestFaceIdx]; found = true;
                }
            }
        }
    }
    return found;
}

int pickBestFace(int cx, int cy, int cz, int tx, int ty, int tz, world) {
    int best = -1; double bestD = Double.MAX_VALUE;
    double tcx = tx + 0.5; double tcy = ty + 0.5; double tcz = tz + 0.5;
    for (int i = 0; i < 6; i++) {
        if ("DOWN".equals(FACES[i])) continue;
        int nx = cx + DX[i]; int ny = cy + DY[i]; int nz = cz + DZ[i];
        if (!world.isReplaceable(nx, ny, nz)) continue;
        double ex = nx + 0.5 - tcx; double ey = ny + 0.5 - tcy; double ez = nz + 0.5 - tcz;
        double d  = ex * ex + ey * ey + ez * ez;
        if (d < bestD) { bestD = d; best = i; }
    }
    return best;
}

double[] faceCenter(int x, int y, int z, String face) {
    double cx = x + 0.5; double cy = y + 0.5; double cz = z + 0.5;
    if ("UP".equals(face))    cy = y + 1.0;
    if ("DOWN".equals(face))  cy = y;
    if ("NORTH".equals(face)) cz = z;
    if ("SOUTH".equals(face)) cz = z + 1.0;
    if ("WEST".equals(face))  cx = x;
    if ("EAST".equals(face))  cx = x + 1.0;
    return new double[]{ cx, cy, cz };
}

@OnEnable  void onEnable()  { hasLastRot = false; me.chat("§a[Scaffold2] on§r"); }
@OnDisable void onDisable() { inventory.switchBack(); me.chat("§c[Scaffold2] off§r"); }
```

---

## 2. Item Tags
Displays the name and count of items above dropped ItemEntities.

```java
@Module(name="Item Tags", category="VISUAL", description="Simple Item Tags", defaultEnabled=true)
void meta(vm) {
    vm.registerSliderDouble("scale",  "Text Scale",  0.5, 3.0, 1.5, 0.1);
    vm.registerSliderDouble("offset", "Y Offset",    0.2, 2.0, 0.6, 0.1);
    vm.registerBoolean("shadow", "Text Shadow", true);
    vm.registerBoolean("show_count", "Show Count",  true);
}

@EventTarget(events="render_3d")
void onRender3D(event) {
    if (!render3d.isPost()) return;
    world = me.getWorld();
    if (world == null) return;
    items = world.getItemEntities();
    if (items.isEmpty()) return;

    render3d.clearDepth();
    for (ent : items) {
        if (!(ent instanceof ItemEntity)) continue;
        pos = render3d.interpolatedPos(ent);
        if (pos == null) continue;

        label = ent.getItemName();
        if (label == null || label.isEmpty()) label = "Item";
        if (me.getBool("show_count") && ent.getItemCount() > 1) {
            label = label + " x" + ent.getItemCount();
        }

        render3d.text(label, pos.x, pos.y + me.getNumber("offset"), pos.z, 
                      me.getNumber("scale"), me.getBool("shadow"));
    }
}
```

---

## 3. Simple Click Gui
A functional Click GUI with draggable panels for all module categories.

```java
@Command(name="sgui", description="open script clickgui")
void openExec(args) { me.openScreen("script_clickgui"); }

@OnLoad void onLoad() { me.registerScreen("script_clickgui"); }

String[] CATS = new String[]{ "COMBAT", "EXPLOIT", "MOVE", "PLAYER", "VISUAL", "WORLD" };
int PANEL_W = 110; int HEADER_H = 18; int ROW_H = 14; int MAX_BODY = 240; int CORNER_R = 3;
long C_HEADER = 0xFF1E2430L; long C_BG = 0xE0101418L; long C_ROW = 0xFF1A1F28L;
long C_HOVER = 0xFF2A3340L; long C_ROW_ON = 0xFF3F8DFFL; long C_TEXT = 0xFFFFFFFFL; long C_DIM = 0xFFAAAAAAL;

Map panelX, panelY, panelScroll, panelModules;
int screenW = 854; int screenH = 480;
String draggingCat = null; double dragOffX, dragOffY;

@EventTarget(events="init")
void onInit(event) {
    screenW = event.getInt("width"); screenH = event.getInt("height");
    panelX = new LinkedHashMap(); panelY = new LinkedHashMap();
    panelScroll = new LinkedHashMap(); panelModules = new LinkedHashMap();
    int x = 16; int y = 30;
    for (cat : CATS) {
        panelX.put(cat, x); panelY.put(cat, y); panelScroll.put(cat, 0);
        panelModules.put(cat, moduleManager.byCategory(cat)); x += PANEL_W + 6;
    }
    draggingCat = null;
}

@EventTarget(events="render_screen")
void onRender(event) {
    if (!render.isActive() || panelModules == null) return;
    mx = event.getNumber("mouse_x"); my = event.getNumber("mouse_y");
    for (cat : CATS) drawPanel(cat, mx, my);
}

void drawPanel(cat, mx, my) {
    px = panelX.get(cat); py = panelY.get(cat); scroll = panelScroll.get(cat);
    list = panelModules.get(cat); if (list == null) return;
    bodyTotalH = list.size() * ROW_H;
    bodyVisibleH = bodyTotalH > MAX_BODY ? MAX_BODY : bodyTotalH;

    render.round(px, py, PANEL_W, HEADER_H, CORNER_R, C_HEADER, true, true, false, false);
    render.text(cat, px + 8, py + (HEADER_H - render.fontHeight()) / 2.0, C_TEXT);
    if (bodyVisibleH <= 0) return;
    render.round(px, py + HEADER_H, PANEL_W, bodyVisibleH, CORNER_R, C_BG, false, false, true, true);
    render.pushScissor(px, py + HEADER_H, PANEL_W, bodyVisibleH);

    rowY = py + HEADER_H - scroll;
    for (h : list) {
        if (rowY + ROW_H >= py + HEADER_H && rowY < py + HEADER_H + bodyVisibleH) {
            hover = mx >= px && mx < px + PANEL_W && my >= rowY && my < rowY + ROW_H;
            bg = h.isEnabled() ? C_ROW_ON : (hover ? C_HOVER : C_ROW);
            render.rect(px, rowY, PANEL_W, ROW_H, bg);
            render.text(h.getName(), px + 8, rowY + (ROW_H - render.fontHeight()) / 2.0, C_TEXT);
        }
        rowY += ROW_H;
    }
    render.popScissor();
    if (bodyTotalH > bodyVisibleH) {
        ratio = (double) bodyVisibleH / bodyTotalH;
        scrollH = (int) (bodyVisibleH * ratio);
        scrollOffsetY = (int) ((double) scroll / bodyTotalH * bodyVisibleH);
        render.rect(px + PANEL_W - 2, py + HEADER_H + scrollOffsetY, 2, scrollH, C_DIM);
    }
}

@EventTarget(events="mouse_clicked")
void onClick(event) {
    if (event.getInt("button") != 0 || panelModules == null) return;
    mx = event.getNumber("mouse_x"); my = event.getNumber("mouse_y");
    for (cat : CATS) {
        px = panelX.get(cat); py = panelY.get(cat);
        if (mx >= px && mx < px + PANEL_W) {
            if (my >= py && my < py + HEADER_H) {
                draggingCat = cat; dragOffX = mx - px; dragOffY = my - py; return;
            }
            totalH = HEADER_H + Math.min(MAX_BODY, panelModules.get(cat).size() * ROW_H);
            if (my >= py + HEADER_H && my < py + totalH) {
                scroll = panelScroll.get(cat); rowY = py + HEADER_H - scroll;
                for (h : panelModules.get(cat)) {
                    if (my >= rowY && my < rowY + ROW_H) { h.toggle(); return; }
                    rowY += ROW_H;
                }
            }
        }
    }
}

@EventTarget(events="mouse_dragged")
void onDrag(event) {
    if (draggingCat == null || event.getInt("button") != 0) return;
    panelX.put(draggingCat, (int)(event.getNumber("mouse_x") - dragOffX));
    panelY.put(draggingCat, (int)(event.getNumber("mouse_y") - dragOffY));
}

@EventTarget(events="mouse_scrolled")
void onScroll(event) {
    mx = event.getNumber("mouse_x"); my = event.getNumber("mouse_y");
    for (cat : CATS) {
        px = panelX.get(cat); py = panelY.get(cat);
        if (mx >= px && mx < px + PANEL_W && my >= py && my < py + 300) {
            list = panelModules.get(cat);
            maxScroll = Math.max(0, list.size() * ROW_H - Math.min(MAX_BODY, list.size() * ROW_H));
            newScroll = Math.max(0, Math.min(maxScroll, (int)panelScroll.get(cat) - (int)(event.getNumber("delta") * 20)));
            panelScroll.put(cat, newScroll); return;
        }
    }
}
```
