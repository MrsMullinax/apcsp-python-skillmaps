# Boolean Expressions

### @explicitHints true

```python-template
# Your code goes here
```

## True or False? @showdialog

A **Boolean expression** evaluates to ``True`` or ``False``. You can show one on screen with ``str()``. Predict each answer before you run it.

## Relational operators

```python
game.splash("5 > 3 is " + str(5 > 3))
game.splash("4 == 5 is " + str(4 == 5))
game.splash("7 != 7 is " + str(7 != 7))
game.splash("2 <= 2 is " + str(2 <= 2))
```

~hint Show the answer

**true**, **false**, **false**, **true**. (MakeCode shows Booleans in lowercase. Standard Python writes ``True`` and ``False``.)

hint~

## Logical operators

```python
a = True
b = False
game.splash("a and b: " + str(a and b))
game.splash("a or b: " + str(a or b))
game.splash("not a: " + str(not a))
```

~hint Show the answer

**false**, **true**, **false**. ``and`` needs both True. ``or`` needs only one. ``not`` flips.

hint~

## Mixed expression

Work out the value by hand, then run it. Evaluate the parts inside first.

```python
x = 6
y = 10
result = (x > 5 and y < 8) or not (x == 6)
game.splash("result: " + str(result))
```

~hint Show the answer

``x > 5`` is True, ``y < 8`` is False, so the ``and`` part is False. ``x == 6`` is True, so ``not`` makes it False. False or False is **false** on the screen.

hint~

## Remainders and divisibility

``%`` gives the remainder. A Boolean expression can test divisibility.

```python
n = 12
game.splash("Divisible by 4? " + str(n % 4 == 0))
game.splash("Divisible by 5? " + str(n % 5 == 0))
```

~hint Show the answer

**true** then **false**. 12 % 4 is 0, and 12 % 5 is 2.

hint~

## Now make it a game @showdialog

**Game: Safe Zone.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

## Set the scene

Same scene as before: a background picture and a red ``hero`` you move with the arrow keys. Run it and make sure it works.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
bg.fill_rect(60, 100, 40, 20, 5)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)
```

## Add the rule

The yellow strip is the safe zone. Press **A** while your hero is inside it. The Boolean expression ``hero.x > 60 and hero.x < 100`` is ``True`` only inside the zone.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
bg.fill_rect(60, 100, 40, 20, 5)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

def on_a_pressed():
    if hero.x > 60 and hero.x < 100:
        info.change_score_by(1)
    else:
        info.change_score_by(-1)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

Press A inside the yellow strip to gain a point and outside to lose one.

hint~

## Win or lose

Each correct press scores a point, and each wrong press costs a life. Get 5 points to win. Lose all 3 lives and you lose.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
bg.fill_rect(60, 100, 40, 20, 5)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

info.set_life(3)

def on_a_pressed():
    if hero.x > 60 and hero.x < 100:
        info.change_score_by(1)
    else:
        info.change_life_by(-1)
    if info.score() >= 5:
        game.over(True, effects.confetti)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

Five good presses win. Three bad ones lose.

hint~

## Your turn

- Move the zone and change the numbers to match.
- Write a Boolean expression that is True **outside** the zone (use ``or``, or ``not``).
- Make the player need 8 points.

## Done @showdialog

You evaluated relational and logical expressions. Next is the checkpoint, with more tracing.
