# Archivos pendientes de Parásitos v1.5.6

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

No faltan más entidades BP de los infectados actuales; la expansión del Overworld está completada en la sección 5.

## 2. Objetos BP — completado

Las definiciones de los tres objetos ya fueron añadidas a `Parasitos_v155_BP/items/` y verificadas:

```text
parasite_core.json
purifier_serum.json
living_scythe.json
```

Sus identificadores, recetas e iconos coinciden. Los componentes personalizados de `purifier_serum` y `living_scythe` también están registrados en `scripts/main.js`.

## 3. Texturas de entidades actuales — completado

Las 34 texturas PNG de las entidades ya fueron añadidas a:

```text
Parasitos_v155_RP/textures/entity/parasitos/
```

También se añadieron sus 34 archivos `texture_set.json` y sus mapas `.tga` MERS. Los PNG coinciden con las dimensiones de sus modelos y todas las referencias de los `texture_set` apuntan a archivos existentes.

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
| `infected_horse.png` | 128 x 64 |
| `infected_donkey.png` | 128 x 64 |
| `infected_mule.png` | 128 x 64 |
| `infected_goat.png` | 128 x 64 |
| `infected_rabbit.png` | 64 x 64 |
| `infected_bee.png` | 64 x 64 |
| `infected_polar_bear.png` | 128 x 64 |
| `infected_panda.png` | 128 x 64 |
| `infected_cat.png` | 64 x 64 |
| `infected_ocelot.png` | 64 x 64 |
| `infected_armadillo.png` | 64 x 64 |
| `infected_camel.png` | 128 x 64 |
| `infected_parrot.png` | 64 x 64 |
| `infected_frog.png` | 64 x 64 |
| `infected_tadpole.png` | 64 x 64 |
| `infected_sniffer.png` | 128 x 64 |
| `infected_allay.png` | 64 x 64 |
| `infected_bat.png` | 64 x 64 |
| `infected_snow_golem.png` | 64 x 64 |
| `infected_skeleton_horse.png` | 128 x 64 |
| `larva_parasito.png` | 64 x 64 |

La observación PBR anterior quedó resuelta: `blood_skybox.png` y `blood_skybox_mers.tga` ahora miden 256 x 256.

## 4. Sonidos personalizados: aplazados

Por ahora no se preparó ninguna carpeta de sonidos ni se añadieron archivos `.ogg`. Se conserva `Parasitos_v155_RP/sounds.json` porque ya formaba parte del proyecto y actualmente usa sonidos vanilla con variaciones de pitch.

Cuando decidas trabajar en el audio, volveremos a crear una estructura para sonidos de criaturas, objetos y Luna Roja, y conectaremos los archivos mediante `sounds.json`.

## 5. Primera expansión del Overworld — implementada

Se añadieron los diez nuevos infectados del Overworld:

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

Cada uno tiene definición BP, loot table, regla de aparición, entidad cliente RP, modelo, textura PNG, mapa MERS, texture set y huevo de aparición. También se actualizaron `main.js`, `sounds.json`, `item_texture.json` y las traducciones.

Los mobs vanilla ahora pueden transformarse en su variante parasitaria mediante la infección. Además, todos los infectados existentes incluyen `cat` y `ocelot` entre sus objetivos, así que ya pueden atacarlos.

Después se añadió un segundo lote centrado exclusivamente en mobs pacíficos, neutrales o constructivos del Overworld:

```text
armadillo
camel
parrot
frog
tadpole
sniffer
allay
bat
snow_golem
skeleton_horse
```

No se añadieron variantes de Creeper, esqueletos, brujas ni otros mobs hostiles en este lote. Cada uno de los diez nuevos mobs pacíficos tiene la misma cobertura BP/RP, loot, spawn rule, geometría, textura, MERS, huevo generador, sonido vanilla y traducciones.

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
