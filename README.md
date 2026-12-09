# Die & Delete Hazards

Destroy hazard object (except solid ones) that caused your death. 
On respawn destroyed objects remain gone.

Mod idea (and requested) by [DeCody](https://youtu.be/yva0W8t1wVg)
# Die & Delete Hazards (GD 2.209 / Geode v6 and 6.1.0)

A Geode mod for Geometry Dash: the object that kills you is destroyed, and after respawn it stays gone.

This is a port of the original mod by [lil2kki](https://github.com/lil2kki/Die-Delete-Hazards)
to Geometry Dash 2.209 (2.2091) and Geode v6. Mod idea by [DeCody](https://youtu.be/yva0W8t1wVg).

## Settings

- **Objects to destroy at one attempt** – how many hazards you can hit without dying (they are destroyed anyway).
  `0` – you die on the first hit (default), `-1` – you never die from hazards.
- **Show state label** – shows a counter next to the pause button.
- **Spawn Particle**, **Destroy SFX** – particle file and sound ID used on destruction.
- **Add Object Explosion**, **Explosion Sprites Lifetime**, **Explosion Sprites Count X/Y**,
  **Explosion Without Particles** – look of the explosion effect.

## Requirements

- Geometry Dash 2.209 (2.2091)
- Geode v6.0.0
- Windows, macOS, Android, iOS

The mod is tagged as a cheat and works offline, so don't use it for records.

## Build

Push to GitHub, open **Actions → Build Geode Mod**, and download the `.geode` file from the artifacts.
Or build locally with `geode build`.

## Credits

Original mod: lil2kki (LatterRarity70). MIT license, see LICENSE.txt.

---

# Описание по-русски

Мод Geode для Geometry Dash: объект, из-за которого вы умерли, уничтожается и после респавна не возвращается.

Это порт оригинального мода [lil2kki](https://github.com/lil2kki/Die-Delete-Hazards) на Geometry Dash 2.209 (2.2091) и Geode v6.

**Настройки:** «Objects to destroy at one attempt» – сколько препятствий можно задеть и не умереть
(`0` – смерть с первого раза, `-1` – от препятствий вы не умираете вообще); остальные настройки меняют метку
со счётчиком, звук, частицы и вид взрыва.
## Permission
This is an unofficial port of "Die & Delete Hazards" by lil2kki.  
Original mod: https://github.com/lil2kki/Die-Delete-Hazards

Permission confirmed by lil2kki in this comment: https://github.com/kirik160/Die-Delete-Hazards-2.209-unofficial-port/issues/1#issuecomment-7527955785
## How this port works

This is an unofficial port of Die & Delete Hazards by lil2kki to GD 2.2091.

What the mod does: when the player dies on a hazard, the mod destroys the
hazard object itself (with an explosion effect and sound) instead of killing
the player. There is a configurable limit of hazards destroyed per attempt,
with an on-screen counter.

How it works under the hood:
- `PlayLayer::destroyPlayer` is hooked. If the object is an anticheat spike
  or the destruction limit is reached, the original death happens as normal.
- Otherwise the object is given the ID of a destroyable object (143) so GD's
  built-in death animation plays, then the original ID is restored.
- `GameObject::resetObject` is hooked so that destroyed hazards do not
  reappear when the level restarts.
- The anticheat spike field differs between GD versions, so it is detected
  at compile time to keep the mod buildable on multiple versions.
