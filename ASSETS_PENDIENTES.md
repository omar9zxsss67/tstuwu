# Archivos pendientes de Parásitos v1.5.5

Este archivo es una guía para saber qué archivos faltan y dónde subirlos. No hace falta crear carpetas nuevas: usa las rutas que aparecen aquí.

## Estado de la revisión

- Los archivos JSON actuales son válidos.
- `Parasitos_v155_BP/scripts/main.js` tiene sintaxis válida.
- La estructura principal de los Behavior Pack y Resource Pack ya está organizada.
- Los modelos, entidades cliente y texturas de objetos que ya existían fueron conservados.
- Todavía no hay archivos de audio `.ogg` personalizados.

## 1. Entidades BP que faltan para los infectados actuales

Las reglas de aparición ya están en `Parasitos_v155_BP/spawn_rules/`, pero faltan las definiciones reales de las entidades. Sube estos archivos a `Parasitos_v155_BP/entities/`:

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

Cada definición debe usar el identificador correspondiente, por ejemplo:

```json
"identifier": "parasitos:infected_cow"
```

También debe incluir los eventos que usa el script para la tortuga infectada:

```text
parasitos:enable_water_combat
parasitos:disable_water_combat
```

Las entidades infectadas deberían enlazar con sus loot tables cuando corresponda. Por ejemplo:

```json
"minecraft:loot": {
  "table": "loot_tables/entities/loot_infected_cow.json"
}
```

## 2. Objetos BP que faltan

Las recetas ya existen, pero faltan las definiciones de estos objetos. Sube estos archivos a `Parasitos_v155_BP/items/`:

```text
parasite_core.json
purifier_serum.json
living_scythe.json
```

Sus identificadores deben ser:

```text
parasitos:parasite_core
parasitos:purifier_serum
parasitos:living_scythe
```

## 3. Texturas de entidades actuales

Sube las texturas PNG a:

```text
Parasitos_v155_RP/textures/entity/parasitos/
```

Archivos pendientes:

```text
blood_skybox.png
flesh_abomination.png
larva_parasito.png
infected_chicken.png
infected_cow.png
infected_fox.png
infected_human.png
infected_llama.png
infected_pig.png
infected_sheep.png
infected_spider.png
infected_trader_llama.png
infected_turtle.png
infected_wolf.png
```

Tamaños recomendados según los modelos actuales:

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

## 4. Sonidos personalizados

El archivo `Parasitos_v155_RP/sounds.json` ya existe, pero actualmente utiliza sonidos vanilla con variaciones de pitch. Los archivos `.ogg` personalizados deben ir dentro de estas carpetas:

```text
Parasitos_v155_RP/sounds/parasitos/infected/
Parasitos_v155_RP/sounds/parasitos/larva/
Parasitos_v155_RP/sounds/parasitos/abomination/
Parasitos_v155_RP/sounds/parasitos/items/
Parasitos_v155_RP/sounds/parasitos/blood_moon/
```

Nombres recomendados para los sonidos de criaturas:

```text
infected_<mob>_ambient_01.ogg
infected_<mob>_ambient_02.ogg
infected_<mob>_hurt_01.ogg
infected_<mob>_death_01.ogg
infected_<mob>_step_01.ogg
```

Ejemplo:

```text
sounds/parasitos/infected/infected_cow_ambient_01.ogg
sounds/parasitos/infected/infected_cow_hurt_01.ogg
sounds/parasitos/infected/infected_cow_death_01.ogg
sounds/parasitos/infected/infected_cow_step_01.ogg
```

Sonidos especiales sugeridos:

```text
sounds/parasitos/larva/larva_ambient_01.ogg
sounds/parasitos/larva/larva_hurt_01.ogg
sounds/parasitos/larva/larva_death_01.ogg
sounds/parasitos/abomination/abomination_ambient_01.ogg
sounds/parasitos/abomination/abomination_hurt_01.ogg
sounds/parasitos/abomination/abomination_death_01.ogg
sounds/parasitos/items/infection_transform_01.ogg
sounds/parasitos/items/purifier_use_01.ogg
sounds/parasitos/items/scythe_hit_01.ogg
sounds/parasitos/blood_moon/blood_moon_start_01.ogg
sounds/parasitos/blood_moon/blood_moon_ambient_01.ogg
```

Preferiblemente usa audio `.ogg` mono para sonidos de criaturas y `.ogg` estéreo solamente para ambientes globales. Después de subirlos, ajustaré `sounds.json` para conectarlos correctamente.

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
