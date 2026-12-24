# Ask the Player

### @explicitHints true

```python-template
# Your code goes here
```

## Input @showdialog

Programs often get values from the user and store them in variables.

## Ask for a name

Use ``||game:ask for string||`` to ask the player for their name and store it.

```python
name = game.ask_for_string("What is your name?")
```

## Greet the player

Join (concatenate) strings with ``+`` to build a greeting.

```python
name = game.ask_for_string("What is your name?")
game.splash("Hello, " + name + "!")
```

## Ask for a number

``||game:ask for number||`` returns a number. Store it, do math with it, and show the result.

```python
name = game.ask_for_string("What is your name?")
game.splash("Hello, " + name + "!")
age = game.ask_for_number("How old are you?")
next_year = age + 1
game.splash(name + " will be " + str(next_year))
```

## Now make it a game @showdialog

**Game: Name Your Hero.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

Use input to **customize** your game. The name is stored in a variable and shown above the hero.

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

name = game.ask_for_string("What is your hero's name?")
hero.say_text(name)
```

~hint Show the answer

Your name appears over the hero.

hint~

## Win or lose

Also ask for a speed number, store it in ``speed``, and use it to set how fast the hero moves. Then reach the yellow flag in 20 seconds.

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

name = game.ask_for_string("What is your hero's name?")
speed = game.ask_for_number("Speed from 10 to 200?")
hero.say_text(name + " (speed " + str(speed) + ")")
controller.move_sprite(hero, speed, speed)
flag = sprites.create(image.create(8, 8), SpriteKind.food)
flag.image.fill(5)
flag.set_position(145, 30)

def on_flag(sprite, other_sprite):
    game.over(True, effects.confetti)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_flag)

info.start_countdown(20)
```

~hint Show the answer

A very slow hero loses. A fast one wins easily. The variable ``speed`` changes the whole game.

hint~

## Your turn

- Try speed 10 and speed 200. Which can you win with?
- Ask for a **third** value (for example the hero's color number) and store it in a variable.
- Show all three values in the speech bubble.

## Done @showdialog

You used input, string concatenation, and a variable computed from another variable.
Next is the checkpoint.
