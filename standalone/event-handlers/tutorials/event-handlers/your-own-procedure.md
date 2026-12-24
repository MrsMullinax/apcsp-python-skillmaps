# Your Own Procedure

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **procedure you write** is a ``def`` that **you** call by name. For the Create task it needs a **name**, a **parameter**, and a body that does real work.

## Define and call

```python
def add_points(amount: number):
    info.change_score_by(amount)

info.set_score(0)
add_points(10)
add_points(5)
game.splash("Score: " + str(info.score()))
```

~hint Show the answer

**Score: 15**. You called ``add_points`` twice with different arguments.

hint~

## Procedure plus handler

Handlers can **call** your procedure. That is a good design.

```python
info.set_score(0)

def add_points(amount: number):
    if amount > 0:
        info.change_score_by(amount)

def on_a_pressed():
    add_points(3)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

``add_points`` is **your** procedure: it has a parameter and an ``if``. ``on_a_pressed`` only connects the button to it.

hint~

## Why it matters

The Create task asks for a student-developed procedure. College Board says event handlers do **not** count. Which one below would count, ``on_a_pressed`` or ``add_points``?

~hint Show the answer

``add_points``. You named it, gave it a parameter, and call it yourself. ``on_a_pressed`` is called by the game.

hint~

## Now make it a game @showdialog

**Game: Gem Score.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

for i in range(5):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(30 + i * 24, randint(30, 85))
gem = sprites.create(image.create(8, 8), SpriteKind.projectile)
gem.image.fill(10)
gem.set_position(140, 40)
```

## Add the rule

``add_points(amount)`` is **your** procedure. The two overlap handlers are event handlers that **call** it: coins pass 1, the purple gem passes 5.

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

for i in range(5):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(30 + i * 24, randint(30, 85))
gem = sprites.create(image.create(8, 8), SpriteKind.projectile)
gem.image.fill(10)
gem.set_position(140, 40)

def add_points(amount: number):
    info.change_score_by(amount)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    add_points(1)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

def on_gem(sprite, other_sprite):
    other_sprite.destroy()
    add_points(5)
sprites.on_overlap(SpriteKind.player, SpriteKind.projectile, on_gem)
```

~hint Show the answer

Coins add 1 and the gem adds 5. Both go through add_points.

hint~

## Win or lose

Put the win check **inside your procedure**, so every score change goes through one place. Reach 8 points before time runs out.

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

for i in range(5):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(30 + i * 24, randint(30, 85))
gem = sprites.create(image.create(8, 8), SpriteKind.projectile)
gem.image.fill(10)
gem.set_position(140, 40)

def add_points(amount: number):
    if amount > 0:
        info.change_score_by(amount)
    if info.score() >= 8:
        game.over(True, effects.confetti)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    add_points(1)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

def on_gem(sprite, other_sprite):
    other_sprite.destroy()
    add_points(5)
sprites.on_overlap(SpriteKind.player, SpriteKind.projectile, on_gem)

info.start_countdown(20)
```

~hint Show the answer

Reach 8 points in 20 seconds to win.

hint~

## Your turn

- Add a red sprite that takes points away (``add_points(-3)``). What does the ``if amount > 0`` do now?
- Add a second parameter for a message.
- Which parts are event handlers and which part is the procedure you wrote?

## Done @showdialog

You wrote and called your own procedure with a parameter.

