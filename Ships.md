# Inventory of current ships included in the game

This wiki page is liable to become out of date.  The authoritative data is contained in [ship_types.txt](https://github.com/smcameron/space-nerds-in-space/blob/master/share/snis/ship_types.txt)

| SHIP        | model-file                          | exhaustportsfile                 | toughness  | max-speed | warpchance  | crew-size | cargo-bays  | lasers  | torpedoes | missiles  | scaling | orientation |
|-------------|-------------------------------------|----------------------------------|------------|------     |----         |-----      |---          |---      |---        |---        |-----    |------------ |
| CRUISER     | _cruiser.stl_                         | -                                | 0.5        | 1000      | 50          | 15        | 3           | 1       | 0         | 1         | 1.0     |             |
| DESTROYER   | _destroyer.stl_                       | -                                | 0.7        | 1500      | 50          | 10        | 2           | 1       | 1         | 1         | 1.0     |             |
| FREIGHTER   | _freighter.stl_                       | -                                | 0.2        | 800       | 3           | 10        | 8           | 1       | 0         | 0         | 1.0     |             |
| TANKER      | tanker.stl                          | -                                | 0.2        | 750       | 5           | 10        | 1           | 1       | 0         | 0         | 1.0     |             |
| TRANSPORT   | transport.stl                       | -                                | 0.4        | 900       | 10          | 200       | 1           | 0       | 1         | 0         | 1.0     |             |
| BATTLESTAR  | _battlestar.stl_                      | -                                | 0.8        | 1100      | 25          | 75        | 3           | 1       | 1         | 1         | 1.0     |             |
| STARSHIP    | _spaceship.stl_                       | -                                | 0.5        | 800       | 40          | 10        | 3           | 1       | 1         | 1         | 1.0     |             |
| MINER       | asteroid-miner.stl                  | -                                | 0.1        | 2250      | 2           | 3         | 2           | 1       | 0         | 0         | 1.0     |             |
| SCIENCE     | _spaceship2.stl_                      | -                                | 0.9        | 750       | 5           | 7         | 2           | 0       | 0         | 0         | 1.0     |             |
| SPACEFARER  | spaceship3.stl                      | -                                | 0.6        | 900       | 35          | 5         | 1           | 0       | 1         | 1         | 1.0     |             |
| DRAGONHAWK  | dragonhawk.stl                      | -                                | 0.3        | 1200      | 20          | 5         | 1           | 1       | 1         | 1         | 1.0     |             |
| SKORPIO     | skorpio.stl                         | -                                | 0.3        | 1400      | 50          | 9         | 1           | 1       | 1         | 1         | 1.0     |             |
| DISRUPTOR   | disruptor/disruptor.obj             | ../disruptor.scad_params.h       | 0.9        | 1000      | 50          | 21        | 2           | 1       | 1         | 1         | 1.0     |             |
| RESEARCH    | research-vessel/research-vessel.obj | ../research-vessel.scad_params.h | 0.15       | 700       | 3           | 7         | 1           | 0       | 0         | 0         | 1.0     |             |
| CONQUEROR   | conqueror/conqueror.obj             | ../conqueror.scad_params.h       | 0.7        | 1000      | 25          | 17        | 1           | 1       | 1         | 1         | 1.0     |             |
| SCRAMBLER   | scrambler.stl                       | -                                | 0.3        | 1400      | 15          | 30        | 1           | 1       | 0         | 1         | 1.0     |             |
| SWORDFISH   | _swordfish.stl_                       | -                                | 0.2        | 1400      | 15          | 30        | 1           | 1       | 1         | 1         | 1.0     |             |
| WOMBAT      | wombat/snis3006.obj                 | ../wombat.scad_params.h          | 0.95       | 1400      | 50          | 30        | 8           | 1       | 1         | 1         | 1.0     | x -90.0 y 90.0 |
| DREADKNIGHT | dreadknight/dreadknight.obj         | dreadknight-exhaust-plumes.h     | 0.7        | 1300      | 30          | 25        | 2           | 1       | 1         | 1         | 3.0     |             |
| VANQUISHER  | vanquisher.stl                      | -                                | 0.3        | 1400      | 60          | 3         | 1           | 1       | 0         | 1         | 1.0     |             |
| ENFORCER    | enforcer/enforcer.obj               | ../enforcer.scad_params.h        | 0.98       | 2700      | 50          | 5         | 1           | 1       | 1         | 1         | 1.0     |             |
| ESCAPEPOD   | escapepod.stl                       | -                                | 0.1        | 200       | 0           | 3         | 0           | 0       | 0         | 0         | 1.0     |             |
| MANTIS      | mantis.stl                          | -                                | 0.9        | 1600      | 50          | 30        | 5           | 1       | 1         | 1         | 1.0     |             |

Special ships:
* MANTIS is the tow ship for starbases
* WOMBAT is the ship controlled by players
* ESCAPEPOD is, well, an escape pod
* SCIENCE and RESEARCH are unarmed
* TRANSPORT is lightly armed and is for transport of lots of people
* MINER is the mining bot

All ships with a .stl model are not textured

Models needing replacement: battlestar, cruiser, destroyer, freighter, spaceship2, spaceship, swordfish

Models we could use:
* https://v-ktor.itch.io/space-ships
  * carrier01: middle-size ship
  * cruiser01: Combat ship
  * frigate01: small-size ship
  * destroyer01: not sure
  * gunboat01: not sure
  * carrier03: big crew ship (battlestar?)
  * cruiser03: transport ship maybe?
  * frigate03: small transport ship, seems unarmed
  * corvette03: not convincing, some kind of escape pod maybe
  * destroyer03: gunship (looks good)
* pioneer models
  * https://pioneerwiki.com/wiki/Malabar -> convincing transport ship
  * https://pioneerwiki.com/wiki/Kanara_Interceptor -> Gun ship. Supposed to be a small ship (they say 1 to 2 people in crew). Maybe the vanquisher?

Models needing textures:
* mantis - quite specific so no chance to find a replacement
* escapepod - I guess
* miner