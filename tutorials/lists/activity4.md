# Mini-game: Coin Sweep

### @explicitHints true

```python-template
# Your code goes here
```

## Coin Sweep @showdialog

Build a game! Move your player around and press **A** to pull in every coin that is close by.
Clear all the coins before time runs out.

## Make the player

Create a player sprite, color it, and let the arrow keys move it.

```python
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(9)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)
```

## Scatter the coins

Use a loop to make 10 coins in random spots.

```python
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(9)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(10):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(10, 110))
```

## The magnet function

``magnet`` takes a **list** of coins. It traverses the list, and **if** a coin is close to the player, it collects it.

```python
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(9)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(10):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(10, 110))

def magnet(coin_list: List[Sprite], target: Sprite):
    for c in coin_list:
        if abs(c.x - target.x) < 25 and abs(c.y - target.y) < 25:
            c.destroy()
            info.change_score_by(1)
```

## Press A to use the magnet

``sprites.all_of_kind(SpriteKind.food)`` returns a **list** of every coin still on the screen. Pass that list to ``magnet``.
When the list is empty, you win.

```python
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(9)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(10):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(10, 110))

def magnet(coin_list: List[Sprite], target: Sprite):
    for c in coin_list:
        if abs(c.x - target.x) < 25 and abs(c.y - target.y) < 25:
            c.destroy()
            info.change_score_by(1)

def on_a_pressed():
    magnet(sprites.all_of_kind(SpriteKind.food), hero)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

## Add a timer

Give the player 20 seconds. When the countdown hits 0, the game ends.

```python
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(9)
controller.move_sprite(hero)
hero.set_stay_in_screen(True)

for i in range(10):
    coin = sprites.create(image.create(6, 6), SpriteKind.food)
    coin.image.fill(5)
    coin.set_position(randint(10, 150), randint(10, 110))

def magnet(coin_list: List[Sprite], target: Sprite):
    for c in coin_list:
        if abs(c.x - target.x) < 25 and abs(c.y - target.y) < 25:
            c.destroy()
            info.change_score_by(1)

def on_a_pressed():
    magnet(sprites.all_of_kind(SpriteKind.food), hero)
    if len(sprites.all_of_kind(SpriteKind.food)) == 0:
        game.over(True)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

info.start_countdown(20)
```

Play your game! Can you clear all 10 coins?

## Level up @showdialog

Challenge: change the magnet so it only collects a coin **if** your score is below 5 **or** the coin is very close (less than 10 pixels). Try it, then go to the last step to turn in your work.

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in on Google Classroom.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
