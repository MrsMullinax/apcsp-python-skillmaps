# Call a Function

### @explicitHints true

```python-template
# Your code goes here
```

## Why functions @showdialog

A **function** (also called a **procedure**) is a named block of code you can run again and again. You **define** it once with ``def``, then **call** it by name.

## Define and call

The code inside ``def`` does not run until you call it. Notice the indent.

```python
def say_hello():
    game.splash("Hello!")

say_hello()
```

~hint Show the answer

The screen shows **Hello!** once. The ``def`` line only defines the function. The last line calls it.

hint~

## Call it twice

Calling a function again reuses the same code. This is **procedural abstraction**.

```python
def say_hello():
    game.splash("Hello!")
    game.splash("Welcome to AP CSP.")

say_hello()
say_hello()
```

~hint Show the answer

Both messages show, then both show again: four splashes in total. You wrote the code once and ran it twice.

hint~

## Order matters

Define a function **before** you call it. Try moving the call above the ``def`` and run it.

```python
def say_hello():
    game.splash("Hello!")

say_hello()
```

~hint Show the answer

If the call comes before the ``def``, the program does not know the name yet and you get an error. Define first, then call.

hint~

## Now make it a game @showdialog

**Game: Coin Spawner.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

## Set the scene

**Background:** ``bg = image.create(160, 120)`` makes a blank picture the size of the screen. ``bg.fill(9)`` paints it light blue, and ``bg.fill_rect(0, 100, 160, 20, 7)`` paints a green strip of ground. ``scene.set_background_image(bg)`` puts it behind everything. Colors are numbers: 1 white, 2 red, 5 yellow, 7 green, 8 blue, 9 light blue, 10 purple, 15 black.

**Sprite:** a sprite is a picture that can move. ``sprites.create(image.create(10, 10), SpriteKind.player)`` makes a 10 by 10 square, and ``hero.image.fill(2)`` paints it red. The **kind** (``player``, ``food``, ``enemy``) tells the game what the sprite is, so it can react when two kinds touch. ``controller.move_sprite(hero)`` lets the arrow keys move it.

Run it and move your red hero around.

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

def spawn_coin():
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(20, 90))
```

## Add the rule

``spawn_coin`` is a function that makes one coin in a random place. Calling it twice makes two coins.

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

def spawn_coin():
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(20, 90))

spawn_coin()
spawn_coin()
```

~hint Show the answer

Two coins appear in random places. The function was written once and used twice.

hint~

## Win or lose

Make five coins, then add the rule: collect them all before the 20 second timer ends to win. (The ``for`` loop just calls the function five times. You will learn loops soon.)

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

def spawn_coin():
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(20, 90))

for i in range(5):
    spawn_coin()

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(20)
```

~hint Show the answer

Collect all five coins to win. If the timer ends first you lose.

hint~

## Your turn

- Change how many coins appear.
- Change the coin color **inside the function** and see every coin change at once.
- Why is that easier than five copies of the same code?

## Done @showdialog

You defined a function with ``def`` and called it more than once. Next: parameters.
