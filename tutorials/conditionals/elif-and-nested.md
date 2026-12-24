# Elif and Nested Conditionals

### @explicitHints true

```python-template
# Your code goes here
```

## More than two choices @showdialog

Use ``elif`` (else if) to check several conditions in order. Python stops at the first one that is ``True``.

## Letter grades

```python
score = game.ask_for_number("Your score?")
if score >= 90:
    game.splash("A")
elif score >= 80:
    game.splash("B")
elif score >= 70:
    game.splash("C")
else:
    game.splash("Not yet")
```

~hint Show the answer

Score 85 shows **B**. It is not >= 90, but it is >= 80, so Python stops there and never checks the rest.

hint~

## Nested conditionals

A conditional **inside** another conditional is **nested**. The inner one only runs if the outer one is ``True``.

```python
age = game.ask_for_number("Age?")
if age >= 16:
    has_permit = game.ask_for_string("Do you have a permit? (yes/no)")
    if has_permit == "yes":
        game.splash("You can practice driving!")
    else:
        game.splash("Get a permit first.")
else:
    game.splash("Too young to drive.")
```

~hint Show the answer

Age 15 shows **Too young to drive.** without ever asking about a permit. The inner question only runs when ``age >= 16`` is ``True``.

hint~

## Now make it a game @showdialog

**Game: Coin Rush.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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
```

## Add the rule

Eight coins appear in random places. Move over them to collect them.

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
    coin.set_position(randint(10, 150), randint(20, 90))

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)
```

~hint Show the answer

Collect coins and watch the score at the top of the screen.

hint~

## Win or lose

You have 15 seconds. When time is up, a chain of ``if`` and ``elif`` picks your medal. The **first** true test wins, so the highest score is checked first.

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
    coin.set_position(randint(10, 150), randint(20, 90))

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(15)

def on_countdown_end():
    got = info.score()
    if got >= 8:
        game.splash("Gold medal!")
    elif got >= 5:
        game.splash("Silver medal")
    elif got >= 3:
        game.splash("Bronze medal")
    else:
        game.splash("Keep practicing")
    game.over(True)
info.on_countdown_end(on_countdown_end)
```

~hint Show the answer

When the timer hits 0 you see a medal. Try collecting 8, 5, 3, and fewer to see each branch.

hint~

## Your turn

- Change the medal cutoffs.
- Add a nested ``if``: inside the Gold branch, show a bonus message if you also have all 3 lives.
- Change the countdown to 10 seconds.

## Done @showdialog

You used ``elif`` and nested conditionals. Next is the checkpoint.
