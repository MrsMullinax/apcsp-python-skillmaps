# What Is an Event Handler?

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

An **event handler** is code that MakeCode runs **when something happens**, such as a button press. You do not call it yourself. The game calls it for you.

## Press a button

```python
def on_a_pressed():
    game.splash("You pressed A!")
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

Run it, then click the simulator and press **A** (the Z key on a keyboard).

~hint Show the answer

The splash shows only when you press A. The last line **connects** the function to the event.

hint~

## Count presses

```python
presses = 0

def on_a_pressed():
    global presses
    presses += 1
    game.splash("Presses: " + str(presses))
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

The number goes up by 1 each press. ``global`` lets the function change the variable outside it.

hint~

## Other events

```python
def on_b_pressed():
    info.change_score_by(5)
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)

def on_up_pressed():
    game.splash("Score: " + str(info.score()))
controller.up.on_event(ControllerButtonEvent.PRESSED, on_up_pressed)
```

Press **B** a few times, then **up**.

~hint Show the answer

Each press of B adds 5. Up shows the score. Both functions are event handlers.

hint~

## Now make it a game @showdialog

**Game: Climb to the Flag.** Use what you just learned to finish a small game. Each step adds to the same program, so replace your code each time.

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
hero.set_stay_in_screen(True)

flag = sprites.create(image.create(8, 8), SpriteKind.food)
flag.image.fill(5)
flag.set_position(80, 12)
hero.set_position(80, 95)
```

## Add the rule

This hero has **no arrow-key movement**. The only way to move is the event handler ``on_a_pressed``, which runs every time you press **A**.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
hero.set_stay_in_screen(True)

flag = sprites.create(image.create(8, 8), SpriteKind.food)
flag.image.fill(5)
flag.set_position(80, 12)
hero.set_position(80, 95)

def on_a_pressed():
    hero.set_position(hero.x, hero.y - 12)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

Each press of A moves the hero up a little.

hint~

## Win or lose

Another event handler runs when the hero **overlaps** the yellow flag: it wins the game. You have 15 seconds.

```python
bg = image.create(160, 120)
bg.fill(9)
bg.fill_rect(0, 100, 160, 20, 7)
scene.set_background_image(bg)
hero = sprites.create(image.create(10, 10), SpriteKind.player)
hero.image.fill(2)
hero.set_position(20, 90)
hero.set_stay_in_screen(True)

flag = sprites.create(image.create(8, 8), SpriteKind.food)
flag.image.fill(5)
flag.set_position(80, 12)
hero.set_position(80, 95)

def on_a_pressed():
    hero.set_position(hero.x, hero.y - 12)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

def on_flag(sprite, other_sprite):
    game.over(True, effects.confetti)
sprites.on_overlap(SpriteKind.player, SpriteKind.food, on_flag)

info.start_countdown(15)
```

~hint Show the answer

Press A about eight times to reach the flag before time runs out.

hint~

## Your turn

- Make each press move the hero farther.
- Add a **B** button handler that moves the hero back down.
- Find all the event handlers in your program. Which line connects each one to its event?

## Done @showdialog

You can spot an event handler: it is connected to an event, and the game decides when it runs.

