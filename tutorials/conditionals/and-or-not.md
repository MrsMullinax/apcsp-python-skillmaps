# And, Or, Not

### @explicitHints true

```python-template
# Your code goes here
```

## Combine conditions @showdialog

Logical operators build a bigger Boolean expression from smaller ones:

- ``and``: both sides must be ``True``
- ``or``: at least one side must be ``True``
- ``not``: flips ``True`` and ``False``

## Use and

A ride needs a rider who is tall enough **and** old enough.

```python
height = game.ask_for_number("Height in inches?")
age = game.ask_for_number("Age?")
if height >= 48 and age >= 8:
    game.splash("You can ride!")
else:
    game.splash("Sorry, not today.")
```

~hint Show the answer

Height 50 and age 6 shows **Sorry, not today.** Both parts must be ``True`` for ``and``.

hint~

## Use or

You get a discount if you are a student **or** a senior.

```python
age = game.ask_for_number("Age?")
if age < 18 or age >= 65:
    game.splash("Discount!")
else:
    game.splash("Full price")
```

~hint Show the answer

Age 70 shows **Discount!**. Age 30 shows **Full price**. Only one side has to be ``True``.

hint~

## Use not

``not`` flips a Boolean. Complete the code so it shows "Open" when ``closed`` is ``False``.

```python
closed = False
if not closed:
    game.splash("Open")
```

~hint Show the answer

``not closed`` is ``True`` when ``closed`` is ``False``, so it shows **Open**.

hint~

## Now make it a game @showdialog

**Game: Treasure Room.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

## Set the scene

Same scene as before: a background picture and a red ``hero`` you move with the arrow keys. Run it and make sure it works.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(4):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(40 + i * 25, 60)
chest = sprites.create(image.create(16, 12), SpriteKind.enemy)
chest.image.fill(14)
chest.set_position(145, 92)
spike = sprites.create(image.create(8, 8), SpriteKind.projectile)
spike.image.fill(2)
spike.set_position(90, 92)
```

## Add the rule

Collect the gold coins and dodge the red spike. Touching the spike costs a life.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(4):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(40 + i * 25, 60)
chest = sprites.create(image.create(16, 12), SpriteKind.enemy)
chest.image.fill(14)
chest.set_position(145, 92)
spike = sprites.create(image.create(8, 8), SpriteKind.projectile)
spike.image.fill(2)
spike.set_position(90, 92)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

def on_spike(sprite, other_sprite):
    hero.set_position(20, 90)
    info.change_life_by(-1)
sprites.on_overlap(SpriteKind.player, SpriteKind.projectile, on_spike)
```

~hint Show the answer

You can collect coins and get hurt by the spike. The chest does nothing yet.

hint~

## Win or lose

The brown chest opens only if you have **3 or more coins AND 2 or more lives**. The ``elif not (...)`` branch tells you when you are short on coins.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(4):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(40 + i * 25, 60)
chest = sprites.create(image.create(16, 12), SpriteKind.enemy)
chest.image.fill(14)
chest.set_position(145, 92)
spike = sprites.create(image.create(8, 8), SpriteKind.projectile)
spike.image.fill(2)
spike.set_position(90, 92)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

def on_spike(sprite, other_sprite):
    hero.set_position(20, 90)
    info.change_life_by(-1)
sprites.on_overlap(SpriteKind.player, SpriteKind.projectile, on_spike)

info.set_life(3)

def on_chest(sprite, other_sprite):
    hero.set_position(20, 90)
    if info.score() >= 3 and info.life() >= 2:
        game.over(True, effects.confetti)
    elif not (info.score() >= 3):
        game.splash("Need at least 3 coins")
    else:
        game.splash("Too hurt to open it")
sprites.on_overlap(SpriteKind.player, SpriteKind.enemy, on_chest)
```

~hint Show the answer

With 3 coins and 2 lives or more the chest ends the game with a win. With fewer coins it says you need more.

hint~

## Your turn

- Change the rule to ``or`` and see how the game gets easier.
- Add a second spike.
- Require 4 coins instead of 3.

## Done @showdialog

You used ``and``, ``or`` and ``not``. These match AP Pseudocode ``AND``, ``OR`` and ``NOT``.
