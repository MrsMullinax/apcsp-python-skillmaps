# Loops with Conditionals

### @explicitHints true

```python-template
# Your code goes here
```

## Combine them @showdialog

Put an ``if`` inside a loop to check every value. This is a pattern you will use in the Create task.

## Count the evens

```python
evens = 0
for num in range(1, 11):
    if num % 2 == 0:
        evens = evens + 1
game.splash("Evens: " + str(evens))
```

~hint Show the answer

**Evens: 5** (2, 4, 6, 8, 10). ``%`` gives the remainder, so ``num % 2 == 0`` means even.

hint~

## Loop inside a function

Wrap it in a function with a parameter so you can reuse it.

```python
def count_multiples(step: number, limit: number):
    count = 0
    for num in range(1, limit + 1):
        if num % step == 0:
            count = count + 1
    return count

game.splash("Multiples of 3 up to 20: " + str(count_multiples(3, 20)))
```

~hint Show the answer

**6** (3, 6, 9, 12, 15, 18).

hint~

## Your turn

Change the last line to count multiples of 4 up to 30. Predict first.

~hint Show the answer

4, 8, 12, 16, 20, 24, 28 gives **7**. Use ``count_multiples(4, 30)``.

hint~

## Now make it a game @showdialog

**Game: Danger Row.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

A loop with an ``if`` inside: when ``i`` is even (``i % 2 == 0``), the loop places a gold coin. Otherwise it places a red spike.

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
    if i % 2 == 0:
        coin = sprites.create(image.create(6, 6), SpriteKind.food)
        coin.image.fill(5)
        coin.set_position(20 + i * 16, 70)
    else:
        spike = sprites.create(image.create(8, 8), SpriteKind.enemy)
        spike.image.fill(2)
        spike.set_position(20 + i * 16, 70)
```

~hint Show the answer

Gold coins and red spikes alternate in a row.

hint~

## Win or lose

Touching a spike costs a life, and you have 3 lives. Collect every coin to win.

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
    if i % 2 == 0:
        coin = sprites.create(image.create(6, 6), SpriteKind.food)
        coin.image.fill(5)
        coin.set_position(20 + i * 16, 70)
    else:
        spike = sprites.create(image.create(8, 8), SpriteKind.enemy)
        spike.image.fill(2)
        spike.set_position(20 + i * 16, 70)

info.set_life(3)

def on_spike(sprite, other_sprite):
    other_sprite.destroy()
    info.change_life_by(-1)
sprites.on_overlap(SpriteKind.player, SpriteKind.enemy, on_spike)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)
```

~hint Show the answer

Weave through the spikes. Touching one loses a life. Collect all four coins to win.

hint~

## Your turn

- Make every 3rd item a spike instead (``i % 3 == 0``).
- Change the number of lives.
- Count how many coins and spikes the loop makes before you run it.

## Done @showdialog

You combined a loop, a conditional, and a function with a parameter. Next is the checkpoint.
