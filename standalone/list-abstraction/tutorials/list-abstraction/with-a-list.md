# With a List

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **list** is a **data abstraction**: one name for a whole collection. A loop can then work on any amount of data.

## One list

```python
scores = [80, 92, 75, 88, 64]
total = 0
for s in scores:
    total += s
game.splash("Average: " + str(total / len(scores)))
```

~hint Show the answer

**Average: 79.8**. Same answer as before.

hint~

## Add a sixth score

Add ``95`` to the list. How many other lines had to change?

~hint Show the answer

**None.** The loop and ``len(scores)`` adjust on their own.

hint~

## Add many scores

```python
scores = [80, 92, 75, 88, 64]
for extra in range(10):
    scores.append(randint(50, 100))
total = 0
for s in scores:
    total += s
game.splash("Scores: " + str(len(scores)) + ", Avg: " + str(total / len(scores)))
```

~hint Show the answer

The program now handles 15 scores with the same code. That is the power of a list.

hint~

## Now make it a game @showdialog

**Game: Rainbow Trail.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

colors = [2, 4, 5, 7, 8, 10]
```

## Add the rule

One list, ``colors``, holds every color. One loop makes a coin for each color. Without a list you would need a variable and a block of code for each coin.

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

colors = [2, 4, 5, 7, 8, 10]

x = 25
for c in colors:
    coin = sprites.create(image.create(8, 8), SpriteKind.food)
    coin.image.fill(c)
    coin.set_position(x, 70)
    x = x + 22
```

~hint Show the answer

A row of six colored coins appears.

hint~

## Win or lose

Add the collect-and-win rule and a 20 second timer.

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

colors = [2, 4, 5, 7, 8, 10]

x = 25
for c in colors:
    coin = sprites.create(image.create(8, 8), SpriteKind.food)
    coin.image.fill(c)
    coin.set_position(x, 70)
    x = x + 22

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True, effects.confetti)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(20)
```

~hint Show the answer

Collect all six to win.

hint~

## Your turn

- Add three more colors to the list **without changing the loop**. How many coins appear now?
- Remove a color. What changed in the loop? (Nothing!)
- Write one sentence explaining how the list manages complexity.

## Done @showdialog

A list plus a loop manages complexity.

