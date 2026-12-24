# Linear Search

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **linear (sequential) search** checks each item in order. It works on **any** list, sorted or not.

## Find a value

```python
def find(items: List[number], target: number):
    for item in items:
        if item == target:
            return True
    return False

game.splash(str(find([8, 3, 9, 4], 9)))
game.splash(str(find([8, 3, 9, 4], 5)))
```

~hint Show the answer

**true** then **false**. (Standard Python writes them with a capital letter.) A ``return`` inside the loop ends the search as soon as it finds the target.

hint~

## Find the position

```python
def position(items: List[number], target: number):
    for i in range(len(items)):
        if items[i] == target:
            return i
    return -1

game.splash(str(position([8, 3, 9, 4], 9)))
game.splash(str(position([8, 3, 9, 4], 5)))
```

~hint Show the answer

**2** then **-1**. ``-1`` is a common way to say "not found".

hint~

## Count the steps

How many items does ``find`` check for target 9 in ``[8, 3, 9, 4]``? For target 5?

~hint Show the answer

For 9: **3** items (8, 3, 9). For 5: all **4**.

hint~

## Now make it a game @showdialog

**Game: Find the Gold.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

boxes = ["rock", "rock", "gem", "rock", "gold", "rock"]
for i in range(len(boxes)):
    chest = sprites.create(image.create(14, 12), SpriteKind.food)
    chest.image.fill(14)
    chest.set_position(20 + i * 24, 70)
opened = 0
```

## Add the rule

Six chests sit in a row, and the list ``boxes`` says what is inside each one. Press **A** to open them **in order**, one at a time. That is a **linear search**.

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

boxes = ["rock", "rock", "gem", "rock", "gold", "rock"]
for i in range(len(boxes)):
    chest = sprites.create(image.create(14, 12), SpriteKind.food)
    chest.image.fill(14)
    chest.set_position(20 + i * 24, 70)
opened = 0

def on_a_pressed():
    global opened
    game.splash("Box " + str(opened) + ": " + boxes[opened])
    info.change_score_by(1)
    opened += 1
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

Each press opens the next box and shows what is inside.

hint~

## Win or lose

Stop when you find ``"gold"``. The score counts how many boxes you opened, which is the number of steps the search took.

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

boxes = ["rock", "rock", "gem", "rock", "gold", "rock"]
for i in range(len(boxes)):
    chest = sprites.create(image.create(14, 12), SpriteKind.food)
    chest.image.fill(14)
    chest.set_position(20 + i * 24, 70)
opened = 0

def on_a_pressed():
    global opened
    if opened < len(boxes):
        game.splash("Box " + str(opened) + ": " + boxes[opened])
        info.change_score_by(1)
        if boxes[opened] == "gold":
            game.splash("Found it in " + str(info.score()) + " steps!")
            game.over(True, effects.confetti)
        opened += 1
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

You win when you open the gold box. The score is the number of steps.

hint~

## Your turn

- Move the gold to the first box. How many steps now? To the last box?
- Change ``"gold"`` to a prize that is **not** in the list. What happens?
- Make the search start from the right end instead.

## Done @showdialog

Next, a faster way for sorted lists.

