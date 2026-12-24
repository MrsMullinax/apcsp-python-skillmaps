# Checkpoint: Manage Complexity

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Rewrite the program below so it uses a **list** and a **loop**. The output must stay the same.

## The messy program

```python
pet1 = "cat"
pet2 = "dog"
pet3 = "fish"
game.splash("I have a " + pet1)
game.splash("I have a " + pet2)
game.splash("I have a " + pet3)
```

## Your rewrite

Replace the code with one list and one loop. Then add a fourth pet by changing **only the list**.

~hint Show the answer

```python
pets = ["cat", "dog", "fish", "bird"]
for pet in pets:
    game.splash("I have a " + pet)
```

hint~

## Explain in a comment

Add a comment above your loop that explains how the list manages complexity (one sentence).

~hint Show the answer

Example: ``# The list lets one loop handle any number of pets``.

hint~

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
