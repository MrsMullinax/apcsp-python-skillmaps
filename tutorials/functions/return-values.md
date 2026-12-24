# Return Values

### @explicitHints true

```python-template
# Your code goes here
```

## Send a value back @showdialog

A function can **return** a value to the code that called it. Then you can store it in a variable or show it. After ``return`` runs, the function stops.

## Return a result

```python
def double(n: number):
    return n * 2

result = double(8)
game.splash("Double is " + str(result))
```

~hint Show the answer

**Double is 16**. The call ``double(8)`` is replaced by the returned value, 16.

hint~

## Return with an if

A function can return different values.

```python
def bigger(a: number, b: number):
    if a > b:
        return a
    else:
        return b

game.splash("Bigger: " + str(bigger(4, 9)))
game.splash("Bigger: " + str(bigger(20, 3)))
```

~hint Show the answer

**Bigger: 9** then **Bigger: 20**. Only one ``return`` runs each time.

hint~

## Show vs return

Does this function return anything? What does ``result`` hold?

```python
def show_double(n: number):
    game.splash(str(n * 2))

show_double(5)
```

~hint Show the answer

It shows 10 on screen, but it returns nothing. If you wrote ``result = show_double(5)``, ``result`` would hold no useful value. To use a value later, use ``return``.

hint~

## Now make it a game @showdialog

**Game: Grab Range.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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
    coin.set_position(40 + i * 28, randint(30, 80))
```

## Add the rule

``is_close`` **returns** ``True`` or ``False``. Press **A** near the first coin to see what it says.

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
    coin.set_position(40 + i * 28, randint(30, 80))

def is_close(a: Sprite, b: Sprite):
    return abs(a.x - b.x) < 20 and abs(a.y - b.y) < 20

def on_a_pressed():
    if is_close(hero, sprites.all_of_kind(SpriteKind.food)[0]):
        game.splash("Close!")
    else:
        game.splash("Too far")
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

Stand near a coin and press A to see Close, or far away to see Too far.

hint~

## Win or lose

Now use it for real: pressing **A** checks every coin, and ``is_close`` decides which ones you grab. Collect all four before the 25 seconds end.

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
    coin.set_position(40 + i * 28, randint(30, 80))

def is_close(a: Sprite, b: Sprite):
    return abs(a.x - b.x) < 20 and abs(a.y - b.y) < 20

def on_a_pressed():
    for c in sprites.all_of_kind(SpriteKind.food):
        if is_close(hero, c):
            c.destroy()
            info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

info.start_countdown(25)
```

~hint Show the answer

Press A next to coins to grab them. Grab all four to win.

hint~

## Your turn

- Change ``20`` to ``40`` and see how the game changes.
- Make a second function ``far_away`` that returns the opposite.
- Show a message when you grab a coin.

## Done @showdialog

You used ``return`` to send a value back. Next is the checkpoint.

**Warning for the Create task:** event handlers like ``on_button_pressed`` are not your own procedures. Your procedure must be a ``def`` you write.
