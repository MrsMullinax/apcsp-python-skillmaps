# Loops and Lists

### @explicitHints true

```python-template
# Your code goes here
```

## Loop through data @showdialog

A loop can visit every item in a list. This is a **traversal**. You can loop over the items directly, or use ``range(len(...))`` to get each index.

## Visit every item

```python
names = ["Ava", "Ben", "Cy"]
for name in names:
    game.splash("Hi, " + name)
```

~hint Show the answer

**Hi, Ava**, **Hi, Ben**, **Hi, Cy**.

hint~

## Use the index

``range(len(scores))`` gives each index. Use it when you need the position.

```python
scores = [70, 85, 92]
for idx in range(len(scores)):
    game.splash("Item " + str(idx) + ": " + str(scores[idx]))
```

~hint Show the answer

**Item 0: 70**, **Item 1: 85**, **Item 2: 92**. Lists start at index 0.

hint~

## Find the biggest

Keep a variable that remembers the best value so far.

```python
nums = [12, 45, 7, 33]
biggest = nums[0]
for value in nums:
    if value > biggest:
        biggest = value
game.splash("Biggest: " + str(biggest))
```

~hint Show the answer

**Biggest: 45**. This is the same ``findMax`` idea you trace in AP Pseudocode.

hint~

## Build a list in a loop

``append`` adds an item to the end.

```python
squares = []
for k in range(1, 5):
    squares.append(k * k)
game.splash(squares.join(", "))
```

~hint Show the answer

**1, 4, 9, 16**. ``join`` puts the items into one string so the screen can show them.

hint~

## Now make it a game @showdialog

**Game: Sweep.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

spots = [30, 55, 80, 105, 130]
```

## Add the rule

A **list** of x positions, ``spots``, and a loop that visits each one to place a coin.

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

spots = [30, 55, 80, 105, 130]

for x in spots:
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, randint(30, 85))
```

~hint Show the answer

Five coins appear at the x positions in the list.

hint~

## Win or lose

Press **A** to sweep: the program **traverses** every coin and collects the ones **to the left** of the hero. Move right and sweep again until they are all gone.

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

spots = [30, 55, 80, 105, 130]

for x in spots:
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, randint(30, 85))

def on_a_pressed():
    for c in sprites.all_of_kind(SpriteKind.food):
        if c.x < hero.x:
            c.destroy()
            info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

info.start_countdown(20)
```

~hint Show the answer

Walk right, press A to sweep up coins behind you. Clear them all to win.

hint~

## Your turn

- Add more numbers to ``spots`` and see more coins appear without changing the loop.
- Make the sweep collect coins to the right instead.
- Make a second list for the y positions.

## Done @showdialog

You traversed lists with loops and built a list in a loop. Next is the checkpoint.
