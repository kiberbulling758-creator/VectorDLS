# Visual Mod для Minecraft 1.21.11 (Fabric)

Свой визуальный мод: HUD, зум, яркость, эффекты ударов. Это честный клиентский мод без читов.

## 1. Версии

- Minecraft: 1.21.11
- Fabric Loader: 0.18.1
- Fabric API: 0.141.1+1.21.11
- Yarn: 1.21.11+build.4
- Loom: 1.14-SNAPSHOT
- Java: 21

## 2. gradle.properties

```
org.gradle.jvmargs=-Xmx2G
minecraft_version=1.21.11
yarn_mappings=1.21.11+build.4
loader_version=0.18.1
mod_version=1.0.0
maven_group=com.flamex.visualmod
archives_base_name=visualmod
fabric_version=0.141.1+1.21.11
```

## 3. build.gradle

```
plugins {
    id 'fabric-loom' version '1.14-SNAPSHOT'
}

version = project.mod_version
group = project.maven_group

base {
    archivesName = project.archives_base_name
}

dependencies {
    minecraft "com.mojang:minecraft:${project.minecraft_version}"
    mappings "net.fabricmc:yarn:${project.yarn_mappings}:v2"
    modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"
}

processResources {
    inputs.property "version", project.version
    filesMatching("fabric.mod.json") {
        expand "version": project.version
    }
}

tasks.withType(JavaCompile).configureEach {
    it.options.release = 21
}

java {
    withSourcesJar()
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}
```

## 4. src/main/resources/fabric.mod.json

```
{
  "schemaVersion": 1,
  "id": "visualmod",
  "version": "${version}",
  "name": "Visual Mod",
  "description": "HUD, zoom, fullbright and hit effects.",
  "environment": "client",
  "entrypoints": {
    "client": ["com.flamex.visualmod.VisualModClient"]
  },
  "depends": {
    "fabricloader": ">=0.18.1",
    "minecraft": "1.21.11",
    "java": ">=21",
    "fabric-api": "*"
  }
}
```

## 5. Сборка jar

В папке проекта выполни команду `gradlew build`. Готовый файл появится в папке build/libs, берёшь тот, у которого нет слова sources в имени.

## 6. Главный класс

Файл src/main/java/com/flamex/visualmod/VisualModClient.java. Он регистрирует клавиши и подключает HUD.

```java
package com.flamex.visualmod;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.fabricmc.fabric.api.client.rendering.v1.hud.HudElementRegistry;
import net.minecraft.client.option.KeyBinding;
import net.minecraft.client.util.InputUtil;
import net.minecraft.util.Identifier;
import org.lwjgl.glfw.GLFW;

public class VisualModClient implements ClientModInitializer {
    public static boolean zooming = false;
    public static boolean fullbright = false;
    public static boolean hudEnabled = true;

    private static KeyBinding zoomKey;
    private static KeyBinding brightKey;
    private static KeyBinding hudKey;

    @Override
    public void onInitializeClient() {
        KeyBinding.Category cat = KeyBinding.Category.create(Identifier.of("visualmod", "main"));
        zoomKey = KeyBindingHelper.registerKeyBinding(
            new KeyBinding("key.visualmod.zoom", InputUtil.Type.KEYSYM, GLFW.GLFW_KEY_C, cat));
        brightKey = KeyBindingHelper.registerKeyBinding(
            new KeyBinding("key.visualmod.bright", InputUtil.Type.KEYSYM, GLFW.GLFW_KEY_B, cat));
        hudKey = KeyBindingHelper.registerKeyBinding(
            new KeyBinding("key.visualmod.hud", InputUtil.Type.KEYSYM, GLFW.GLFW_KEY_H, cat));

        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            zooming = zoomKey.isPressed();
            while (brightKey.wasPressed()) fullbright = !fullbright;
            while (hudKey.wasPressed()) hudEnabled = !hudEnabled;
        });

        HudElementRegistry.addLast(Identifier.of("visualmod", "info"), new InfoHud());
    }
}
```

## 7. HUD с FPS и координатами

Файл InfoHud.java в той же папке. Рисует FPS, координаты и направление взгляда в левом верхнем углу.

```java
package com.flamex.visualmod;

import net.fabricmc.fabric.api.client.rendering.v1.hud.HudElement;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.gui.DrawContext;
import net.minecraft.client.render.RenderTickCounter;

public class InfoHud implements HudElement {
    @Override
    public void render(DrawContext ctx, RenderTickCounter tickCounter) {
        if (!VisualModClient.hudEnabled) return;
        MinecraftClient mc = MinecraftClient.getInstance();
        if (mc.player == null || mc.options.hudHidden) return;

        String fps = mc.getCurrentFps() + " FPS";
        String pos = String.format("XYZ: %.1f / %.1f / %.1f",
            mc.player.getX(), mc.player.getY(), mc.player.getZ());
        String dir = "Направление: " + mc.player.getHorizontalFacing().asString();

        ctx.fill(4, 4, 150, 40, 0x90000000);
        ctx.drawTextWithShadow(mc.textRenderer, fps, 8, 8, 0xFF55FFFF);
        ctx.drawTextWithShadow(mc.textRenderer, pos, 8, 18, 0xFFFFFFFF);
        ctx.drawTextWithShadow(mc.textRenderer, dir, 8, 28, 0xFFFFFFFF);
    }
}
```

Клавиши по умолчанию: C это зум, B это полная яркость, H это включить или выключить HUD.

## 8. Зум и полная яркость (миксины)

Файл src/main/java/com/flamex/visualmod/mixin/GameRendererMixin.java. Уменьшает угол обзора, пока зажата клавиша зума.

```java
package com.flamex.visualmod.mixin;

import com.flamex.visualmod.VisualModClient;
import net.minecraft.client.render.GameRenderer;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

@Mixin(GameRenderer.class)
public class GameRendererMixin {
    @Inject(method = "getFov", at = @At("RETURN"), cancellable = true)
    private void visualmod$zoom(net.minecraft.client.render.Camera camera, float tickProgress,
                                boolean changingFov, CallbackInfoReturnable<Float> cir) {
        if (VisualModClient.zooming) {
            cir.setReturnValue(cir.getReturnValue() * 0.25f);
        }
    }
}
```

Файл LightmapMixin.java. Делает мир светлым без зелья ночного зрения: подменяет значение гаммы.

```java
package com.flamex.visualmod.mixin;

import com.flamex.visualmod.VisualModClient;
import net.minecraft.client.option.SimpleOption;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

@Mixin(SimpleOption.class)
public class LightmapMixin<T> {
    @Inject(method = "getValue", at = @At("RETURN"), cancellable = true)
    @SuppressWarnings("unchecked")
    private void visualmod$bright(CallbackInfoReturnable<T> cir) {
        if (VisualModClient.fullbright && cir.getReturnValue() instanceof Double d
                && d >= 0.0 && d <= 1.0 && ((Object) this) == net.minecraft.client.MinecraftClient
                .getInstance().options.getGamma()) {
            cir.setReturnValue((T) Double.valueOf(15.0));
        }
    }
}
```

Файл visualmod.mixins.json в src/main/resources.

```
{
  "required": true,
  "package": "com.flamex.visualmod.mixin",
  "compatibilityLevel": "JAVA_21",
  "client": ["GameRendererMixin", "LightmapMixin"],
  "injectors": { "defaultRequire": 1 }
}
```

В fabric.mod.json добавь строку, которая подключает миксины: “mixins”: \[“visualmod.mixins.json”\].

## 9. Что дальше и важная оговорка

Названия методов Minecraft в 1.21.11 менялись от версии к версии, поэтому какие-то имена в миксинах, например getFov, могут потребовать правки под твои Yarn-маппинги. Я не мог скомпилировать проект отсюда, так что код не проверен сборкой. Если Gradle выдаст ошибку, пришли её текст, и я исправлю.

Ещё не добавлены: цифры урона над целью, частицы при ударе и плавная анимация предметов. Могу дописать их следующим шагом.

## 10. Частицы при ударе и цифры урона

Файл src/main/java/com/flamex/visualmod/HitEffects.java. При ударе по существу вокруг него вспыхивают критические частицы, а над прицелом всплывает число нанесённого урона и плавно исчезает. Это только картинка на твоём экране.

```java
package com.flamex.visualmod;

import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.event.player.AttackEntityCallback;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.gui.DrawContext;
import net.minecraft.entity.LivingEntity;
import net.minecraft.particle.ParticleTypes;
import net.minecraft.util.ActionResult;

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class HitEffects {
    private static class Popup {
        final String text;
        final long born;
        final int xOffset;
        Popup(String text, long born, int xOffset) {
            this.text = text;
            this.born = born;
            this.xOffset = xOffset;
        }
    }

    private static final List<Popup> popups = new ArrayList<>();
    private static LivingEntity target;
    private static float lastHealth;
    private static int ticksLeft;

    public static void init() {
        AttackEntityCallback.EVENT.register((player, world, hand, entity, hitResult) -> {
            if (world.isClient() && entity instanceof LivingEntity living) {
                target = living;
                lastHealth = living.getHealth();
                ticksLeft = 40;
                for (int i = 0; i < 14; i++) {
                    double dx = (world.random.nextDouble() - 0.5) * 0.8;
                    double dy = world.random.nextDouble() * living.getHeight();
                    double dz = (world.random.nextDouble() - 0.5) * 0.8;
                    world.addParticleClient(ParticleTypes.CRIT,
                        living.getX() + dx, living.getY() + dy, living.getZ() + dz,
                        dx * 0.3, 0.2, dz * 0.3);
                }
            }
            return ActionResult.PASS;
        });

        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            if (target == null) return;
            if (target.isRemoved() || --ticksLeft <= 0) {
                target = null;
                return;
            }
            float health = target.getHealth();
            if (health < lastHealth) {
                String text = String.format("-%.1f", lastHealth - health);
                int x = (int) ((Math.random() - 0.5) * 40);
                popups.add(new Popup(text, System.currentTimeMillis(), x));
            }
            lastHealth = health;
        });
    }

    public static void renderPopups(DrawContext ctx, MinecraftClient mc) {
        int cx = ctx.getScaledWindowWidth() / 2;
        int cy = ctx.getScaledWindowHeight() / 2;
        long now = System.currentTimeMillis();
        Iterator<Popup> it = popups.iterator();
        while (it.hasNext()) {
            Popup p = it.next();
            float age = (now - p.born) / 1000f;
            if (age > 1.0f) {
                it.remove();
                continue;
            }
            int alpha = (int) (255 * (1.0f - age));
            if (alpha < 8) alpha = 8;
            int color = (alpha << 24) | 0xFF5555;
            int y = cy - 14 - (int) (age * 30);
            ctx.drawCenteredTextWithShadow(mc.textRenderer, p.text, cx + p.xOffset, y, color);
        }
    }
}
```

Чтобы это заработало, сделай две правки в уже созданных файлах.

1. В VisualModClient.java в конце метода onInitializeClient добавь строку: HitEffects.init();
2. В InfoHud.java в самом начале метода render, сразу после строки с MinecraftClient mc, добавь строку: HitEffects.renderPopups(ctx, mc); Она должна стоять до проверки hudEnabled, чтобы цифры урона показывались, даже если панель с FPS выключена.

Если Gradle ругается на world.addParticleClient, в 1.21.11 это название могло отличаться: замени его на world.addParticle с теми же аргументами и пришли мне текст ошибки, если не поможет.
