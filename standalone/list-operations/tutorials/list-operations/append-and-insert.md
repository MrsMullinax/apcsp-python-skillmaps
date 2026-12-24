# Append and Insert

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

``append`` adds to the **end**. ``insert_at(index, value)`` adds at a **position** and pushes the rest over.

MakeCode names this ``insert_at``. In standard Python the same tool is named ``insert``.

To show a whole list, use ``fruits.join(", ")``. It joins the items into one string with a comma between them.

## Append

```python
fruits = ["apple", "banana"]
fruits.append("cherry")
game.splash(fruits.join(", "))
```

~hint Show the answer

**apple, banana, cherry**. In AP Pseudocode this is ``APPEND(fruits, "cherry")``.

hint~

## Insert

```python
fruits = ["apple", "banana"]
fruits.insert_at(0, "kiwi")
game.splash(fruits.join(", "))
```

~hint Show the answer

**kiwi, apple, banana**. Index 0 is the front. The old items slide right.

hint~

## Insert in the middle

```python
nums = [10, 20, 40]
nums.insert_at(2, 30)
game.splash(nums.join(", "))
```

~hint Show the answer

**10, 20, 30, 40**. ``30`` goes into index 2.

hint~

## Now make it a game @showdialog

**Game: Fill the Bag.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

for i in range(6):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(30 + i * 20, randint(30, 85))
bag: List[str] = []
```

## Add the rule

Your ``bag`` starts as an **empty list**. ``List[str]`` tells MakeCode that it will hold strings. Every coin you touch is **appended** to it, and the score shows ``len(bag)``.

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
    coin.set_position(30 + i * 20, randint(30, 85))
bag: List[str] = []

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    bag.append("coin")
    info.set_score(len(bag))
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)
```

~hint Show the answer

Coins disappear when you touch them and the score goes up.

hint~

## Win or lose

A check runs every half second and ends the game when the bag has 6 items. You have 20 seconds.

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
    coin.set_position(30 + i * 20, randint(30, 85))
bag: List[str] = []

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    bag.append("coin")
    info.set_score(len(bag))
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

def check_bag():
    if len(bag) >= 6:
        game.over(True, effects.confetti)

game.on_update_interval(500, check_bag)

info.start_countdown(20)
```

~hint Show the answer

Collect all six coins in time to win.

hint~

## Your turn

- Insert a ``"gem"`` at the **front** of the bag when the game starts (``bag.insert_at(0, "gem")``). What is ``len(bag)`` now?
- Make a purple sprite that appends ``"gem"`` and counts as 2 points.
- AP Pseudocode check: write ``APPEND(bag, "coin")`` and ``INSERT(bag, 1, "gem")`` in your own words.

## Done @showdialog

You added items with append and insert.

