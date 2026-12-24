# Functions Using Functions

### @explicitHints true

```python-template
# Your code goes here
```

## Build bigger programs @showdialog

Big programs are built from small functions. One function can **call** another, and a function can use a built-in library such as ``randint``. Each function does one job, which makes code easier to read and debug.

## Small helpers

``square`` does one job. ``sum_of_squares`` calls it twice.

```python
def square(n: number):
    return n * n

def sum_of_squares(a: number, b: number):
    return square(a) + square(b)

game.splash("Result: " + str(sum_of_squares(3, 4)))
```

~hint Show the answer

**Result: 25**. 9 + 16 = 25.

hint~

## A library function

``randint(low, high)`` returns a random whole number from ``low`` to ``high``, including both. Wrap it in your own function.

```python
def roll_die():
    return randint(1, 6)

first = roll_die()
second = roll_die()
game.splash("Rolls: " + str(first) + " and " + str(second))
```

~hint Show the answer

The numbers change each run. Each is between 1 and 6. Library functions are procedures someone else wrote for you to call.

hint~

## Function with a decision

Write ``grade_message(score)`` so it returns "Pass" for 70 or more and "Retry" otherwise. Then call it twice.

```python
def grade_message(score: number):
    if score >= 70:
        return "Pass"
    return "Retry"

game.splash(grade_message(85))
game.splash(grade_message(40))
```

~hint Show the answer

**Pass** then **Retry**. Because ``return`` stops the function, the second ``return`` only runs when the ``if`` is False.

hint~

## Now make it a game @showdialog

**Game: Coin Wave.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

def random_x():
    return randint(10, 150)

def spawn_coin():
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(random_x(), randint(20, 90))
```

## Add the rule

Helper functions: ``random_x`` **returns** a number, and ``spawn_coin`` **calls** ``random_x``.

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

def random_x():
    return randint(10, 150)

def spawn_coin():
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(random_x(), randint(20, 90))

spawn_coin()
spawn_coin()
spawn_coin()
```

~hint Show the answer

Three coins in random places. Each uses random_x.

hint~

## Win or lose

A third function, ``spawn_wave``, calls ``spawn_coin`` as many times as you ask. Collect the whole wave in 20 seconds.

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

def random_x():
    return randint(10, 150)

def spawn_coin():
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(random_x(), randint(20, 90))

def spawn_wave(count: number):
    for i in range(count):
        spawn_coin()

spawn_wave(6)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(20)
```

~hint Show the answer

Six coins appear. Collect them all to win.

hint~

## Your turn

- Call ``spawn_wave(10)`` and make the timer longer.
- Add a ``random_y`` helper and use it in ``spawn_coin``.
- Draw a diagram showing which function calls which.

## Done @showdialog

You used functions that call functions and a library function. Next is the checkpoint.
