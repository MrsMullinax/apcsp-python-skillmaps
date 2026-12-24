# If and Else

### @explicitHints true

```python-template
# Your code goes here
```

## Make a decision @showdialog

A **conditional** lets a program choose. It runs a block of code only when a condition is ``True``. A condition is a **Boolean expression**: it is either ``True`` or ``False``.

## Compare two numbers

Ask for a score and check it with ``>=``. Notice the ``:`` and the indent.

```python
score = game.ask_for_number("Your quiz score?")
if score >= 70:
    game.splash("You passed!")
```

~hint Show the answer

Type 85 and you see **You passed!**. Type 50 and nothing is shown, because the condition is ``False``.

hint~

## Add an else

``else`` runs when the condition is ``False``.

```python
score = game.ask_for_number("Your quiz score?")
if score >= 70:
    game.splash("You passed!")
else:
    game.splash("Try again!")
```

~hint Show the answer

Exactly one of the two messages always shows. In AP Pseudocode this is ``IF (score ≥ 70) { ... } ELSE { ... }``.

hint~

## Equal or not equal

``=`` stores a value. ``==`` **asks** if two values are equal. ``!=`` asks if they are different.

```python
answer = game.ask_for_number("What is 6 x 7?")
if answer == 42:
    game.splash("Correct!")
else:
    game.splash("Not quite.")
```

~hint Show the answer

Writing ``if answer = 42:`` is an error. A single ``=`` is assignment. In AP Pseudocode, equal is ``=`` and not equal is ``≠``.

hint~

## Now make it a game @showdialog

**Game: Password Door.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

door = sprites.create(image.create(14, 24), SpriteKind.enemy)
door.image.fill(4)
door.set_position(140, 88)
```

## Add the rule

Walk into the orange door. The program **decides** with ``if`` and ``else``: right code opens it, wrong code does not.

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

door = sprites.create(image.create(14, 24), SpriteKind.enemy)
door.image.fill(4)
door.set_position(140, 88)

def on_door(sprite, other_sprite):
    hero.set_position(20, 90)
    code = game.ask_for_number("Door code? (6 x 7)")
    if code == 42:
        game.splash("The door opens!")
    else:
        game.splash("Wrong code!")
sprites.on_overlap(SpriteKind.player, SpriteKind.enemy, on_door)
```

~hint Show the answer

The first time you touch the door you are asked for a code. Type 42 to see the open message, or anything else to see the wrong message.

hint~

## Win or lose

Give the player 3 lives. A wrong code costs a life, and a right code **wins** the game. With 0 lives the game ends by itself.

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

door = sprites.create(image.create(14, 24), SpriteKind.enemy)
door.image.fill(4)
door.set_position(140, 88)

info.set_life(3)

def on_door(sprite, other_sprite):
    hero.set_position(20, 90)
    code = game.ask_for_number("Door code? (6 x 7)")
    if code == 42:
        game.over(True, effects.confetti)
    else:
        info.change_life_by(-1)
        game.splash("Wrong code!")
sprites.on_overlap(SpriteKind.player, SpriteKind.enemy, on_door)
```

~hint Show the answer

Three wrong codes end the game. Type **42** to win with confetti.

hint~

## Your turn

- Change the secret code and the question.
- Add a second door that needs a different code.
- Make a wrong code move the hero farther back.

## Done @showdialog

You used ``if``, ``else``, and the relational operators ``==``, ``!=``, ``<``, ``>``, ``<=``, ``>=``.

**Optional challenge:** change the passing score to 60, or ask for a number and say whether it is even (hint: ``% 2 == 0``).
