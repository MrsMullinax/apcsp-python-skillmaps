# Checkpoint: Mixed Trace

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

These programs mix everything. Trace carefully. Type your four answers as comments in the editor.

## Trace 1

Predict what the screen shows, then run it.

```python
def count_big(nums: List[number], limit: number):
    c = 0
    for n in nums:
        if n > limit:
            c += 1
    return c

game.splash(str(count_big([5, 12, 7, 20], 6)))
```

~hint Show the answer

**3**.

hint~

## Trace 2

Predict what the screen shows, then run it.

```python
x = 10
while x > 0:
    x = x - 3
    if x == 4:
        x = 0
game.splash(str(x))
```

~hint Show the answer

x: 7, then 4 which resets to 0, loop ends. **0**.

hint~

## Trace 3

Predict what the screen shows, then run it.

```python
def label(n: number):
    if n % 15 == 0:
        return "both"
    elif n % 5 == 0:
        return "five"
    elif n % 3 == 0:
        return "three"
    return str(n)

result = ""
for i in range(3, 7):
    result = result + label(i) + " "
game.splash(result)
```

~hint Show the answer

i=3 three, i=4 4, i=5 five, i=6 three. **three 4 five three**.

hint~

## Trace 4

Predict what the screen shows, then run it.

```python
data = [2, 4, 6]
total = 0
for i in range(len(data)):
    total += data[i] * i
game.splash(str(total))
```

~hint Show the answer

0*2 + 1*4 + 2*6 = **16**.

hint~

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
