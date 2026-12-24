# Random Numbers

### @explicitHints true

```python-template
# Your code goes here
```

## Chance in code @showdialog

A **simulation** uses random values to model something real. ``randint(low, high)`` returns a random whole number from ``low`` to ``high``, including both.

## Roll one die

Run it several times. The answer should change.

```python
roll = randint(1, 6)
game.splash("You rolled " + str(roll))
```

~hint Show the answer

You get a whole number from 1 to 6. In AP Pseudocode this is ``RANDOM(1, 6)``.

hint~

## Random choice

Use a random number to pick a list item.

```python
colors = ["red", "green", "blue"]
pick = randint(0, len(colors) - 1)
game.splash("Pick: " + colors[pick])
```

~hint Show the answer

The last valid index is ``len(colors) - 1`` because lists start at 0. Using ``randint(0, len(colors))`` would sometimes crash.

hint~

## A chance event

There is a 30 percent chance of rain. Roll 1 to 10 and treat 1 to 3 as rain.

```python
chance = randint(1, 10)
if chance <= 3:
    game.splash("Rain")
else:
    game.splash("Sunny")
```

~hint Show the answer

Three of the ten numbers mean rain, so the chance is 30 percent. Results vary each run.

hint~

## Now make it a game @showdialog

**Game: Random Coins.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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
```

## Add the rule

``randint`` picks a new x and y for each coin, so no two games look the same.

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

for i in range(6):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(20, 90))
```

~hint Show the answer

Six coins at random places. Restart and they move.

hint~

## Win or lose

Add the collect-and-win rule and a 15 second timer.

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

for i in range(6):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(20, 90))

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(15)
```

~hint Show the answer

Collect them all in 15 seconds to win.

hint~

## Your turn

- Change the ranges so coins appear only in the top half.
- Add one more coin that is blue and worth more points.
- Run it three times. Do the coins ever appear in the same spot?

## Done @showdialog

You used random values to make results that change each run.
