# Remove and Read

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Use an **index** to read an item: ``items[0]`` is the first. You can take items out of a list too.

## Read by index

```python
colors = ["red", "green", "blue"]
game.splash(colors[0])
game.splash(colors[2])
game.splash(str(len(colors)))
```

~hint Show the answer

**red**, **blue**, **3**. The last index is ``len(colors) - 1``.

hint~

## Remove the last item

```python
colors = ["red", "green", "blue"]
colors.pop()
game.splash(colors.join(", "))
```

~hint Show the answer

**red, green**. ``pop()`` removes the last item.

hint~

## Remove by position

Remove the item at index 1 with ``remove_at``.

```python
colors = ["red", "green", "blue"]
colors.remove_at(1)
game.splash(colors.join(", "))
```

~hint Show the answer

**red, blue**. In AP Pseudocode this is ``REMOVE(colors, 2)`` because AP lists start at **1**.

hint~

## Now make it a game @showdialog

**Game: Drop the Load.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

bag = ["coin", "coin", "coin", "coin", "coin"]
info.set_score(len(bag))
trap = sprites.create(image.create(8, 8), SpriteKind.enemy)
trap.image.fill(15)
trap.set_position(140, 92)
```

## Add the rule

You start with 5 coins in your ``bag``. Pressing **B** **removes** the last one with ``pop()``. Check the score: it follows ``len(bag)``.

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

bag = ["coin", "coin", "coin", "coin", "coin"]
info.set_score(len(bag))
trap = sprites.create(image.create(8, 8), SpriteKind.enemy)
trap.image.fill(15)
trap.set_position(140, 92)

def on_b_pressed():
    if len(bag) > 0:
        bag.pop()
        info.set_score(len(bag))
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)
```

~hint Show the answer

B removes one coin and the score drops.

hint~

## Win or lose

The black box wants at least 3 coins. Walk to it to try. Press B to drop coins you don't need.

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

bag = ["coin", "coin", "coin", "coin", "coin"]
info.set_score(len(bag))
trap = sprites.create(image.create(8, 8), SpriteKind.enemy)
trap.image.fill(15)
trap.set_position(140, 92)

def on_b_pressed():
    if len(bag) > 0:
        bag.pop()
        info.set_score(len(bag))
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)

def on_trap(sprite, other_sprite):
    hero.set_position(20, 90)
    if len(bag) >= 3:
        game.over(True, effects.confetti)
    else:
        game.splash("Bring 3 or more coins")
sprites.on_overlap(SpriteKind.player, SpriteKind.enemy, on_trap)
```

~hint Show the answer

Walk to the black box. If you have 3 or more coins the game is won.

hint~

## Your turn

- Change the rule so you need exactly 3 coins (use ``==``).
- Read the first item with ``bag[0]``. Show it with ``game.splash``.
- What happens if you press B when the bag is empty? Why does the ``if`` protect you?

## Done @showdialog

You read items and removed them.

