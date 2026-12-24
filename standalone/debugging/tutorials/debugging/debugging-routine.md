# A Debugging Routine

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Follow the same steps each time: **1. Read** the error. **2. Predict** what the code should do. **3. Check** values with ``game.splash``. **4. Fix one thing.** **5. Run again.**

## Check a value

Add a ``game.splash`` inside the loop to watch ``total`` change.

```python
total = 0
for i in range(1, 4):
    total += i
    game.splash("i=" + str(i) + " total=" + str(total))
game.splash("Final: " + str(total))
```

~hint Show the answer

**i=1 total=1**, **i=2 total=3**, **i=3 total=6**, **Final: 6**.

hint~

## Make a trace table

Fill in a trace table for this code.

```python
x = 2
for k in range(3):
    x = x * 2
game.splash(str(x))
```

| k | x after |
|---|---|
| 0 | ? |
| 1 | ? |
| 2 | ? |

~hint Show the answer

4, 8, 16. It shows **16**.

hint~

## Your turn: Trace your own

Write a loop of 3 lines. Make a trace table for it by hand, then add ``game.splash`` lines to check your table.

~hint Show the answer

Each splash should match one row of the table.

hint~

## Done @showdialog

Next is the checkpoint, where you fix five buggy programs.

