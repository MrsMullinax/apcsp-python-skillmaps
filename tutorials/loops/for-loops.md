# For Loops

### @explicitHints true

```python-template
# Your code goes here
```

## Repeat code @showdialog

**Iteration** means repeating code. A ``for`` loop repeats a set number of times. ``range(5)`` gives 0, 1, 2, 3, 4.

## Repeat 3 times

```python
for i in range(3):
    game.splash("Hello!")
```

~hint Show the answer

**Hello!** shows three times. ``i`` counts 0, 1, 2.

hint~

## Use the loop variable

```python
for count in range(1, 4):
    game.splash("Count: " + str(count))
```

~hint Show the answer

**Count: 1**, **Count: 2**, **Count: 3**. ``range(1, 4)`` starts at 1 and stops **before** 4.

hint~

## Add things up

Keep a running total in a variable outside the loop.

```python
total = 0
for num in range(1, 6):
    total = total + num
game.splash("Sum: " + str(total))
```

~hint Show the answer

**Sum: 15**. 1 + 2 + 3 + 4 + 5 = 15.

hint~

## Now make it a game @showdialog

**Game: Coin Trail.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

A ``for`` loop makes the coins for you. ``i`` counts 0 to 7, and ``20 + i * 16`` puts each coin 16 pixels farther right.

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

for i in range(8):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(20 + i * 16, 70)
```

~hint Show the answer

A row of 8 coins appears across the screen.

hint~

## Win or lose

Add the collect-and-win rule and a 15 second timer. Can you collect the whole trail in time?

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

for i in range(8):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(20 + i * 16, 70)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(15)
```

~hint Show the answer

Collect all eight in 15 seconds to win.

hint~

## Your turn

- Change ``range(8)`` to ``range(12)`` and the spacing so they still fit.
- Make the trail climb by changing the ``y`` too (for example ``90 - i * 8``).
- Predict where coin number 3 will be before you run it.

## Done @showdialog

You used ``range`` and kept a running total. Next: ``while`` loops.
