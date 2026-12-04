# Archivos pendientes de Parásitos v1.5.5

Este archivo es una guía para saber qué archivos faltan y dónde subirlos. No hace falta crear carpetas nuevas: usa las rutas que aparecen aquí.

## Estado de la revisión

- Los archivos JSON actuales son válidos.
- `Parasitos_v155_BP/scripts/main.js` tiene sintaxis válida.
- La estructura principal de los Behavior Pack y Resource Pack ya está organizada.
- Los modelos, entidades cliente y texturas de objetos que ya existían fueron conservados.
- Todavía no hay archivos de audio `.ogg` personalizados.

## 1. Entidades BP de los infectados actuales — completado

Las 11 definiciones BP ya fueron añadidas a `Parasitos_v155_BP/entities/` y verificadas:

```text
infected_chicken.json
infected_cow.json
infected_fox.json
infected_human.json
infected_llama.json
infected_pig.json
infected_sheep.json
infected_spider.json
infected_trader_llama.json
infected_turtle.json
infected_wolf.json
```

Todas tienen identificador `parasitos:` correcto, familia parasitaria y loot table existente. `infected_turtle.json` también incluye los eventos de combate acuático que usa `main.js`:

```text
parasitos:enable_water_combat
parasitos:disable_water_combat
```

No faltan más entidades BP de los infectados actuales. Los próximos archivos de entidades serán los de la expansión del Overworld, indicada más abajo.

## 2. Objetos BP — completado

Las definiciones de los tres objetos ya fueron añadidas a `Parasitos_v155_BP/items/` y verificadas:

```text
parasite_core.json
purifier_serum.json
living_scythe.json
```

Sus identificadores, recetas e iconos coinciden. Los componentes personalizados de `purifier_serum` y `living_scythe` también están registrados en `scripts/main.js`.

## 3. Texturas de entidades actuales — completado

Las 14 texturas PNG ya fueron añadidas a:

```text
Parasitos_v155_RP/textures/entity/parasitos/
```

También se añadieron sus 14 archivos `texture_set.json` y sus mapas `.tga` MERS. Los PNG coinciden con las dimensiones de sus modelos y todas las referencias de los `texture_set` apuntan a archivos existentes.

Tamaños verificados según los modelos actuales:

| Textura | Tamaño |
|---|---:|
| `blood_skybox.png` | 256 x 256 |
| `flesh_abomination.png` | 256 x 128 |
| `infected_cow.png` | 128 x 64 |
| `infected_fox.png` | 128 x 64 |
| `infected_llama.png` | 128 x 64 |
| `infected_pig.png` | 128 x 64 |
| `infected_sheep.png` | 128 x 64 |
| `infected_trader_llama.png` | 128 x 64 |
| `infected_turtle.png` | 128 x 64 |
| `infected_chicken.png` | 64 x 64 |
| `infected_human.png` | 64 x 64 |
| `infected_spider.png` | 64 x 64 |
| `infected_wolf.png` | 64 x 64 |
| `larva_parasito.png` | 64 x 64 |

Observación PBR: `blood_skybox.png` mide 256 x 256, pero `blood_skybox_mers.tga` mide 64 x 64. Conviene reemplazar ese `.tga` por una versión de 256 x 256 para que el mapa PBR tenga la misma resolución.

## 4. Sonidos personalizados: aplazados

Por ahora no se preparó ninguna carpeta de sonidos ni se añadieron archivos `.ogg`. Se conserva `Parasitos_v155_RP/sounds.json` porque ya formaba parte del proyecto y actualmente usa sonidos vanilla con variaciones de pitch.

Cuando decidas trabajar en el audio, volveremos a crear una estructura para sonidos de criaturas, objetos y Luna Roja, y conectaremos los archivos mediante `sounds.json`.

## 5. Primera expansión del Overworld

Para cada uno de estos mobs nuevos:

```text
horse
donkey
mule
goat
rabbit
bee
polar_bear
panda
cat
ocelot
```

Archivos necesarios para un mob infectado completo:

```text
Parasitos_v155_BP/entities/infected_<mob>.json
Parasitos_v155_BP/loot_tables/entities/loot_infected_<mob>.json
Parasitos_v155_RP/entity/infected_<mob>.entity.json
Parasitos_v155_RP/models/entity/infected_<mob>.geo.json
Parasitos_v155_RP/textures/entity/parasitos/infected_<mob>.png
```

Ejemplo para el caballo:

```text
Parasitos_v155_BP/entities/infected_horse.json
Parasitos_v155_BP/loot_tables/entities/loot_infected_horse.json
Parasitos_v155_RP/entity/infected_horse.entity.json
Parasitos_v155_RP/models/entity/infected_horse.geo.json
Parasitos_v155_RP/textures/entity/parasitos/infected_horse.png
```

Archivos opcionales para cada mob nuevo:

```text
Parasitos_v155_BP/spawn_rules/infected_<mob>.json
Parasitos_v155_RP/textures/items/parasitos/spawn_egg_infected_<mob>.png
Parasitos_v155_RP/textures/items/parasitos/spawn_egg_infected_<mob>.texture_set.json
Parasitos_v155_RP/textures/items/parasitos/spawn_egg_infected_<mob>_mers.tga
```

Los huevos de aparición son opcionales. Las reglas de aparición también son opcionales si el mob solo aparecerá mediante infección, Luna Roja o comandos.

## 6. Archivos que ya existen y no hace falta volver a subir

```text
Parasitos_v155_BP/scripts/main.js
Parasitos_v155_RP/textures/item_texture.json
Parasitos_v155_RP/sounds.json
Parasitos_v155_RP/animations/parasitos.animation.json
Parasitos_v155_RP/models/entity/*.geo.json actuales
Parasitos_v155_RP/entity/*.entity.json actuales
```

Cuando subas nuevos archivos, puedes mantener exactamente estos nombres. Yo revisaré los JSON, conectaré los identificadores, añadiré las traducciones y actualizaré el script sin que tengas que reorganizarlos manualmente.
