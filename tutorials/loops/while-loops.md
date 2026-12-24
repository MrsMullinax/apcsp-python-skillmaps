# While Loops

### @explicitHints true

```python-template
# Your code goes here
```

## Repeat until @showdialog

A ``while`` loop repeats **as long as** its condition is ``True``. Use it when you don't know how many times to repeat. You must change something inside the loop so the condition can become ``False``.

## Count up

```python
n = 1
while n <= 3:
    game.splash("n is " + str(n))
    n = n + 1
```

~hint Show the answer

**n is 1**, **n is 2**, **n is 3**. When ``n`` becomes 4, ``n <= 3`` is ``False`` and the loop stops.

hint~

## Keep asking

Loop until the player gives the right answer.

```python
answer = game.ask_for_number("What is 5 + 4?")
while answer != 9:
    answer = game.ask_for_number("Try again: 5 + 4?")
game.splash("Correct!")
```

~hint Show the answer

It keeps asking until you type 9. The first line asks once, then the loop repeats only if the answer is wrong.

hint~

## Beware the infinite loop

What is wrong with this loop? **Do not run it.** Read it first.

```python
x = 1
while x < 5:
    game.splash("x is " + str(x))
```

~hint Show the answer

``x`` never changes, so ``x < 5`` is always ``True`` and the loop never ends. Fix: add ``x = x + 1`` inside the loop. If you ever get stuck, close the simulator or reload the page.

hint~

## Now make it a game @showdialog

**Game: Coin Staircase.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

The ``while`` loop keeps placing coins **as long as** ``x < 150``. Each time, ``x`` goes up by 20 and ``y`` goes **down** by 8, so the stairs climb. Without ``x = x + 20`` the loop would never stop.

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

x = 20
y = 85
while x < 150:
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, y)
    x = x + 20
    y = y - 8
```

~hint Show the answer

A staircase of coins climbs up the screen.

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

x = 20
y = 85
while x < 150:
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, y)
    x = x + 20
    y = y - 8

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(20)
```

~hint Show the answer

Collect every coin before time runs out.

hint~

## Your turn

- Change the loop to stop at ``x < 100``.
- Change the step from 20 to 10. What happens to the number of coins?
- Predict how many coins appear before you run it.

## Done @showdialog

You used ``while`` and know how to stop one. Next: loops with conditionals.
