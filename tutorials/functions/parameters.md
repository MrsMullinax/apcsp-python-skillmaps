# Parameters

### @explicitHints true

```python-template
# Your code goes here
```

## Give a function input @showdialog

A **parameter** is a variable in the ``def`` line. It lets the same function work with different values. The value you pass when you call it is the **argument**.

## One parameter

``name`` is the parameter. ``"Ava"`` and ``"Sam"`` are arguments.

```python
def greet(name: str):
    game.splash("Hello, " + name + "!")

greet("Ava")
greet("Sam")
```

~hint Show the answer

It shows **Hello, Ava!** then **Hello, Sam!**. Same function, different argument.

hint~

## Two parameters

Arguments are matched to parameters in order.

```python
def show_total(price: number, quantity: number):
    game.splash("Total: " + str(price * quantity))

show_total(3, 4)
show_total(10, 2)
```

~hint Show the answer

**Total: 12** then **Total: 20**. ``price`` gets the first argument and ``quantity`` gets the second.

hint~

## Parameters and conditionals

Put an ``if`` inside a function. Predict what each call shows.

```python
def check_age(age: number):
    if age >= 18:
        game.splash("Adult")
    else:
        game.splash("Minor")

check_age(17)
check_age(30)
```

~hint Show the answer

**Minor**, then **Adult**.

hint~

## Now make it a game @showdialog

**Game: Coin Arch.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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

def spawn_coin(x: number, y: number):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, y)
```

## Add the rule

This ``spawn_coin`` has two **parameters**, ``x`` and ``y``. The **arguments** you pass decide where each coin goes.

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

def spawn_coin(x: number, y: number):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, y)

spawn_coin(60, 70)
spawn_coin(110, 50)
```

~hint Show the answer

Two coins appear in the exact spots you gave.

hint~

## Win or lose

Place five coins in an arch with five calls, then add the collect-and-win rule and a 20 second timer.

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

def spawn_coin(x: number, y: number):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(x, y)

spawn_coin(30, 70)
spawn_coin(55, 50)
spawn_coin(80, 30)
spawn_coin(105, 50)
spawn_coin(130, 70)

def on_coin(sprite, other_sprite):
    other_sprite.destroy()
    info.change_score_by(1)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_coin)

info.start_countdown(20)
```

~hint Show the answer

The five coins make an arch. Collect them all to win.

hint~

## Your turn

- Add a third parameter ``color`` and pass a different color to each call.
- Make your own shape out of coins (a line, a V, a smile).
- Which numbers did you change to move a coin?

## Done @showdialog

You wrote functions with one and two parameters. A parameter is required in the Create task, so practice this one.
