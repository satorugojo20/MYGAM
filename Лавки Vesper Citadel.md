---
tags:
  - roblox/геймдизайн
  - roblox/концепты
---

# Лавки Vesper Citadel

Десять идей для торговой площадки в [[Концепция режима|Vesper Citadel]]. Каждый рисунок показывает пару существующих лавок в новом оформлении. Слева **Sell Loot**, справа **Gear Shop**. Автор выбрал №03 **Winter Canvas** для моделирования в Blender.

## Модель Winter Canvas

Бордовая Sell Loot и синяя Gear Shop собраны по выбранному эскизу. На крыше лежит снег, передние полотнища свёрнуты над прилавками, стойки опираются на каменные грузы. У Sell Loot мешок и лоток с монетами, у Gear Shop щит, шлем и снаряжение. Английские вывески выполнены проектным Vesper Display.

![[Market Stall Concepts/Winter Canvas - Blender.png]]

Сцена находится в `Lobby/WinterCanvas.blend`, исходник сборки в `Lobby/BuildWinterCanvas.py`. Две лавки разложены по отдельным коллекциям. Шрифт и ресурсы запакованы. Плитка, камера и свет студийного рендера вынесены в отдельную коллекцию. Файл повторно открыт в Blender, проверен вид спереди и сзади.

### Доработка вывесок и прилавков

По замечанию автора из контуров букв на обеих вывесках убраны пересечения. Для сцены запакована версия Vesper Display `Lobby/VesperDisplay-Lettering.ttf`. Обе надписи используют один золотой материал. [Документация FontTools об очистке контуров](https://fonttools.readthedocs.io/en/latest/ttLib/removeOverlaps.html)

У Sell Loot появились весы, журнал, прошитый мешок со шнуром и монеты с клеймами. У Gear Shop доработаны забрало шлема, выпуклый щит с заклёпками, обмотка рукояти, рулоны ткани и флакон с этикеткой. В сцене добавлены две камеры для крупных планов.

![[Market Stall Concepts/Winter Canvas - Sell Loot.jpg]]

![[Market Stall Concepts/Winter Canvas - Gear Shop.jpg]]

### Лавки в Roblox Studio

Обе лавки Winter Canvas установлены на Market Court в `Workspace.VesperCitadel.Market.WinterCanvas`. Бордовая **Sell Loot** стоит слева, синяя **Gear Shop** справа. Старые прилавки и навесы перенесены в `ServerStorage.ArchivedMarketStalls`. У новых прилавков и стоек есть коллизии. Тёплая подсветка освещает вывески и предметы.

В Play проверены стыки с плиткой, обзор с прохода и ходьба от точки появления до обеих лавок. Карта сохранена в `AncientEclipseSerpent/Pets_With_EclipseSerpent.rbxl`. После загрузки сохранённой копии Studio успешно подгрузила все 42 меша.

![[Market Stall Concepts/Winter Canvas - Roblox.jpg]]

По просьбе автора увеличен игровой масштаб обеих лавок. Они стали на 24% выше, на 22% глубже и на 7,5% шире. Прилавки, стойки, вывески, предметы, коллизии и подсветка подогнаны под новый размер. Ящики перенесены к краю площадки. В Play проверены стыки с плиткой и проход от точки появления к обеим лавкам.

![[Market Stall Concepts/Winter Canvas - Larger in Roblox.jpg]]

## Листы для сравнения

![[Market Stall Concepts/Market Court 01-05.jpg]]

![[Market Stall Concepts/Market Court 06-10.jpg]]

## Рисунки в полном размере

1. [[Market Stall Concepts/01 - Stone Arcade.png|Stone Arcade]] — две стрельчатые арки под общей сланцевой крышей.
2. [[Market Stall Concepts/02 - Oak Overhang.png|Oak Overhang]] — дубовые павильоны с выступающими навесами на подкосах.
3. [[Market Stall Concepts/03 - Winter Canvas.png|Winter Canvas]] — низкие походные шатры из бордового и синего полотна.
4. [[Market Stall Concepts/04 - Iron Market.png|Iron Market]] — общая кованая крыша с матовым стеклом.
5. [[Market Stall Concepts/05 - Rune Forge.png|Rune Forge]] — оценочная стойка рядом с лавкой-кузницей.
6. [[Market Stall Concepts/06 - Avalanche Gables.png|Avalanche Gables]] — два отдельных укрытия с высокими заснеженными двускатными крышами.
7. [[Market Stall Concepts/07 - Relic Caravans.png|Relic Caravans]] — две торговые повозки с откидными прилавками.
8. [[Market Stall Concepts/08 - Froststone Niches.png|Froststone Niches]] — две лавки в нишах под общей скальной полкой.
9. [[Market Stall Concepts/09 - Serpent Eaves.png|Serpent Eaves]] — два павильона с изогнутыми карнизами и змеиным орнаментом.
10. [[Market Stall Concepts/10 - Watchtower Counters.png|Watchtower Counters]] — две бывшие дозорные будки, переделанные под лавки.

## Промпты ImageGen

Встроенный ImageGen применён отдельно к каждому рисунку. Общий промпт задаёт один ракурс, масштаб, зимнюю готическую архитектуру и точный английский текст на вывесках. В конце общего промпта добавлено направление конкретного варианта.

**Общий промпт**

```text
Use case: stylized-concept. Create a NEW original polished hand-drawn game environment concept illustration for a pair of market stalls in Vesper Citadel, an original snowy gothic dark-fantasy Roblox lobby. Current game context has two adjacent outdoor market counters, amber light, slate pavements, snowy cliff setting, and ornate gold lettering. Design the buildings to be practical to model in Blender and Roblox at an approachable stylized mid-poly scale. Both counters must be simultaneously apparent in ONE illustration, distinct left and right shops within a coordinated design. Left shop: buyer of loot, small scale, a tied bag, a coin tray. Right shop: gear vendor, one recognizable shield or rack, a few simplistic gear objects. Exact signs: "SELL LOOT" and "GEAR SHOP", simple readable gold medieval serif text on dark wood or metal, no other words. Same comparison composition: WIDE landscape 3:2 or 4:3, both adjacent shops centered and entirely inside frame with an even margin, moderately front-facing three-quarter eye-level view showing fronts and a little right side and roof slope; counter height around waist. Drawn architectural concept art with clear confident pencil/ink contours, controlled painterly gouache shadows over readable big polygonal shapes, premium stylized concept drawing over muted cold slate gray plain backdrop and one small slab of stone ground. Snow deposits along roof and base, small amber accents, dark fantasy but enough soft daylight to see all shapes. Minimal backdrop with vague bluish gray atmosphere, zero mountains/towers that compete, no customers or figures, no HUD, no captions, no other text, no multiple panels, no collage, no straight photograph, no pixel art, no ultra-detail grain. Design direction for THIS artwork:
```

**Направления отдельных вариантов**

1. **Stone Arcade**. Gothic ashlar market arcade, two open pointed stone arches under one stepped slate ridge; carved center pier, short weathered stone counters with dark oak faces, slender antique bronze molding. Strong distinctive silhouette of two adjacent pointed vaults. Dark forest-green boards.
2. **Oak Overhang**. A pair of timber guild booths with tall half-timbered gable backs and projecting deep cantilevered wooden canopies, large visible diagonal knee braces, offset rooflines, hand-forged tie plates, and forest-green and oxblood painted wooden panels. Architecture feels weathered and sheltered.
3. **Winter Canvas**. Two low, broad, tightly pitched expedition tents set up as market counters, heavy muted burgundy and indigo canvas with snow caught along ridges, weighted stone feet, taut rolled-up front panels, thick leather edging, simple removable counters. Soft textile silhouette distinct from any permanent building.
4. **Iron Market**. Two compact counters beneath a single shared Gothic wrought-iron canopy made of three conspicuous ribbed arches and small frosted blue-gray glass panels, thin pointed iron tracery, patinated brass joints, charcoal counter panels. Airy elegant canopy and dark iron lattice.
5. **Rune Forge**. A rugged market set made from chunky cut black basalt, copper and dark oak. Left is a weighing desk under a shallow iron hood; right has an integrated compact glowing hearth behind its counter, with weapon hooks and tool racks. Distinct asymmetric chimney silhouette, tiny ember orange reflections, a handful of carved red-brown seals.
6. **Avalanche Gables**. Two steep, separate A-frame snow sheds with pronounced snow-laden slate roofs almost reaching the counter sides; triangular openings with thick curved braces, dark timber and pale uneven stone plinths, warm gilded small signs. Compact Alpine Gothic winter-shelter silhouette.
7. **Relic Caravans**. Two parked medieval trader carts repurposed as stalls; broad small iron-bound wheels, one low curved slatted canopy and one flat wooden caravan roof with canvas valance, aged olive and deep wine wood, counters fold outward, restrained luggage and snow only on surfaces. The setups look stable and grounded.
8. **Froststone Niches**. Two broad open recesses in a single low stylized natural slate outcrop, carefully squared bronze counter frames and short counters, diagonal rock strata and small frosted crystals as side accents, restrained cold teal glazing. Roof forms a horizontal geological shelf, mostly black slate with a little snow. Shallow freestanding backdrop with no surrounding mountain fill.
9. **Serpent Eaves**. A matched pair of low fantasy timber pavilions with gentle swept slate eaves and subtle carved serpent heads on the end caps, inspired by the citadel's snake gate motif. Deep oxblood beams and soot-black tiles, slim bronze trim, open bays, angular counter joinery; both roofs curve in profile. Original gabled medieval dark-fantasy design.
10. **Watchtower Counters**. Two compact former guard kiosks converted to shops, octagonal lower silhouettes with stout stone piers, open front display windows, broken low battlement detailing on one and a pointed conical slate cap on the other. Timber counters fitted at the base and small hanging aged gold plaques. No full castle: structures only one storey with the counters at waist level.
