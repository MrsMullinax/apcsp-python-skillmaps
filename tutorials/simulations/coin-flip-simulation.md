# Coin Flip Simulation

### @explicitHints true

```python-template
# Your code goes here
```

## Run it many times @showdialog

One flip tells you little. A simulation repeats an experiment many times and counts the results. This is the same idea as the coin flip lab in your textbook.

## Flip 10 times

```python
heads = 0
for i in range(10):
    flip = randint(1, 2)
    if flip == 1:
        heads = heads + 1
game.splash("Heads: " + str(heads) + " of 10")
```

~hint Show the answer

It will usually be near 5, but not always exactly 5. Random does not mean even.

hint~

## Save the results in a list

Store each flip, then count.

```python
results = []
for i in range(10):
    results.append(randint(1, 2))

heads = 0
for r in results:
    if r == 1:
        heads = heads + 1
game.splash("Heads: " + str(heads))
game.splash("Tails: " + str(len(results) - heads))
```

~hint Show the answer

Heads and tails always add up to 10. Tails is the list length minus the heads.

hint~

## Try more flips

Change ``range(10)`` to ``range(100)``. Predict: will heads be closer to half, or farther?

~hint Show the answer

With more flips, the **fraction** of heads gets closer to one half, even though the exact count still varies.

hint~

## Now make it a game @showdialog

**Game: Heads or Tails.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

## Set the scene

Same scene as before: a background picture and a red ``hero`` you move with the arrow keys. Run it and make sure it works.

```python
bg = image.create(160, 120)
bg.fill(8)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
coin_sprite = sprites.create(image.create(24, 24), SpriteKind.player)
coin_sprite.image.fill(5)
coin_sprite.set_position(80, 60)
```

## Add the rule

A yellow coin sprite is **heads** and a tan one is **tails**. Press **A** to guess heads and **B** to guess tails. ``randint(1, 2)`` flips the coin.

```python
bg = image.create(160, 120)
bg.fill(8)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
coin_sprite = sprites.create(image.create(24, 24), SpriteKind.player)
coin_sprite.image.fill(5)
coin_sprite.set_position(80, 60)

def flip(guess: number):
    result = randint(1, 2)
    if result == 1:
        coin_sprite.image.fill(5)
    else:
        coin_sprite.image.fill(13)
    if result == guess:
        info.change_score_by(1)

def on_a_pressed():
    flip(1)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

def on_b_pressed():
    flip(2)
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)
```

~hint Show the answer

Each press flips the coin, and the color changes.

hint~

## Win or lose

Right guess: +1 point. Wrong guess: -1 life. Get 5 points before you lose all 3 lives.

```python
bg = image.create(160, 120)
bg.fill(8)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
coin_sprite = sprites.create(image.create(24, 24), SpriteKind.player)
coin_sprite.image.fill(5)
coin_sprite.set_position(80, 60)

info.set_life(3)

def flip(guess: number):
    result = randint(1, 2)
    if result == 1:
        coin_sprite.image.fill(5)
    else:
        coin_sprite.image.fill(13)
    if result == guess:
        info.change_score_by(1)
    else:
        info.change_life_by(-1)
    if info.score() >= 5:
        game.over(True, effects.confetti)

def on_a_pressed():
    flip(1)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

def on_b_pressed():
    flip(2)
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)
```

~hint Show the answer

Win with 5 right guesses. With 3 wrong guesses you lose.

hint~

## Your turn

- Make the coin land heads more often (for example heads on 1 to 3 out of 4).
- Play 5 rounds. Did you win about half the time?
- Add a counter for how many heads you saw.

## Done @showdialog

You simulated an experiment with a loop, a list, and a conditional. Next is the checkpoint.
