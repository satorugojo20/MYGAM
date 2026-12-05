# Эффекты портала Hapjeong Gate

Десять идей для существующей стрельчатой арки в [[Концепция режима|Vesper Citadel]]. Иллюстрации сгенерированы встроенным ImageGen. Каждая показывает ключевой кадр. Под изображением описано движение эффекта.

Для Blender автор выбрал **01 Jade Serpent**. В сцене `Lobby/Portal/JadeSerpent.blend` арка, анимированный эффект и окружение предпросмотра вынесены в отдельные коллекции. В шестисекундном цикле нефритовые ленты собирают силуэт змеи, глаза вспыхивают, затем свечение ослабевает и искры рассеиваются по проёму. Временная шкала размечена по фазам. Источник сборки — `Lobby/Portal/BuildJadeSerpent.py`.

Сцена повторно открыта в Blender, проверены фазы эффекта и совпадение начала и конца цикла. Рендер сохранён в `Lobby/Portal/Jade Serpent - Blender.png`, видео полного цикла — в `Lobby/Portal/Jade Serpent - VFX.mp4`.

![[Portal VFX Concepts/Portal VFX 01-05.jpg]]

![[Portal VFX Concepts/Portal VFX 06-10.jpg]]

## Варианты

### 01 Jade Serpent

![[Portal VFX Concepts/01 - Jade Serpent.png]]

Нефритовый туман сворачивается в спираль-змею. Глаза вспыхивают у вершины и растворяются.

### 02 Frost Mirror

![[Portal VFX Concepts/02 - Frost Mirror.png]]

Иней ползёт от края к центру, по ледяному зеркалу проходит голубая волна.

### 03 Ember Curtain

![[Portal VFX Concepts/03 - Ember Curtain.png]]

Янтарные нити ниспадают занавесом, искры поднимаются от порога.

### 04 Storm Thread

![[Portal VFX Concepts/04 - Storm Thread.png]]

Фиолетовые разряды перескакивают между рунами и коротко сходятся в центре.

### 05 Runic Orrery

![[Portal VFX Concepts/05 - Runic Orrery.png]]

Три кольца поворачиваются по разным осям и оставляют световые следы.

### 06 Railway Echo

![[Portal VFX Concepts/06 - Railway Echo.png]]

Сквозь рябь видны рельсы и платформа Hapjeong Station. По завесе пробегает холодная вспышка.

### 07 Eclipse Pulse

![[Portal VFX Concepts/07 - Eclipse Pulse.png]]

Бордовый импульс расширяется от центра, обломки обсидиана дрейфуют у края.

### 08 Aurora Veil

![[Portal VFX Concepts/08 - Aurora Veil.png]]

Бирюзовые и сиреневые ленты колышутся, как северное сияние.

### 09 Silver Tide

![[Portal VFX Concepts/09 - Silver Tide.png]]

По серебряной воде расходятся круги. Капли по краям поднимаются вверх.

### 10 Fractured Space

![[Portal VFX Concepts/10 - Fractured Space.png]]

Пространство раскрывается по бирюзовому разлому, полупрозрачные осколки расходятся в глубину.

## Промпты ImageGen

К общему промпту для каждого изображения добавлялось своё описание эффекта.

```text
Use case: stylized-concept. Create a new professional environment concept illustration for ONE VFX variation of Hapjeong Gate in Vesper Citadel, a snowy dark-fantasy Roblox lobby. Single image in horizontal 3:2 landscape. Show ONE complete medieval pointed limestone arch, directly from the front, approximately human-scale with a good open walkway, centered in frame and filling most of the image. Two low simple warm braziers sit well outside the doorway and weathered carved stone suggests the present gothic cliff citadel. Restrained stone arch with slim gold inlay and very subtle serpentine details; matched consistent composition, icy gray masonry, slight snow, slate-blue background. Stylized high-end 3D game concept: chunky readable surfaces, localized light spilling from the specified effect onto existing stone; low-to-moderate bloom so the shapes and portal are easy to read, refined enough for art direction, reproducible with a handful of layers. The specific portal VFX is the only big focal point. A still frame capturing the motion cues, no animation panels, no split views, no grid, no captions, labels, letters, logos, watermark, faces, people or creatures outside the gate. Keep the exterior neutral and all effects limited mostly to the opening. THIS concept's VFX:
```

1. **Jade Serpent**. Jade-green mist coils clockwise into an unmistakable serpent spiral inside the entrance. Its segmented translucent body is traced by soft jade light. Two tiny eye-like flashes form near the crown, then dissolve into floating cinders. Dark center with a few pine-green wisps.
2. **Frost Mirror**. A vertical dark ice mirror with a mirror-smooth blue center. Jagged frost grows inward from the outer rim, breaking into tiny floating flakes; one clean ice-blue pulse travels across the plane. Palely luminous snow near the floor.
3. **Ember Curtain**. A wall of transparent amber embers drawn as thin descending filaments in warm gold and copper, with a clean darker walkway opening in the center. A few sparks rise again as they reach the stone, leaving a subtle orange reflection on the snow.
4. **Storm Thread**. Sparse thin electric violet forks connect three engraved anchor points on the inner rim. The arcs tend toward the rim, then briefly snap inward into a white-lilac branching line with purple afterglow. Quiet ink-dark center, modest reflected spill.
5. **Runic Orrery**. Three slender suspended bronze and gold-illuminated nested rings rotate like the geometry of an armillary sphere, with clearly different tilt and depth. Ancient engraved marks leave small arc-shaped trails. Frame remains stone and doorway at human scale. Rings are readable around an open smoky center.
6. **Railway Echo**. Through a dim rippling green-blue veil, a distant abandoned underground railway platform and two rails appear inside the portal like a window into the first dungeon. Cool white fluorescent glints from that place reflect on the inner arch. A traveling thin cyan scan ripple along the surface breaks up the view at the edge.
7. **Eclipse Pulse**. A thin bloody garnet rim encloses an almost black passage, with a deep-red elliptical pulse expanding outward. Suspended obsidian fragments drift slowly on the perimeter and throw off only a few garnet particles. Hints of a red eclipse shadow, no blood or horror imagery.
8. **Aurora Veil**. Translucent mint and lavender ribbons behave like a soft northern-light fabric filling the open arch from top to bottom, layered wispy folds, a few cold glints near the threshold, cool luminous trails toward one side. Sweeping vertical flow, recognizable soft fabric effect distinct from an ice mirror.
9. **Silver Tide**. Cool silver and pale blue concentric ripples across a vertical dark liquid sheet, responding to a pebble-like impulse a little below center. Small droplets climb upward in defiance of gravity along the edges. A clean pale reflection on wet gray stone near the sill.
10. **Fractured Space**. A tall pale cyan split in dark space inside the door, opening into several offset translucent glass-like depth planes. Thin incomplete slivers hover at various depths and drift slowly around the split, revealing a bright teal core without washing out the masonry. Graphically distinct fractured rhythm.
