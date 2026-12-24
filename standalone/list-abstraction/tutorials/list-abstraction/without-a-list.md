# Without a List

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Imagine you track five quiz scores with five variables. Let's see how it feels.

## Five variables

```python
score1 = 80
score2 = 92
score3 = 75
score4 = 88
score5 = 64
total = score1 + score2 + score3 + score4 + score5
game.splash("Average: " + str(total / 5))
```

~hint Show the answer

**Average: 79.8**.

hint~

## Add a sixth score

What would you have to change to add a sixth score? Count the lines.

~hint Show the answer

You add a new variable, add it to ``total``, and change ``/ 5`` to ``/ 6``. That is three changes, and it is easy to forget one.

hint~

## Add 100 scores

Would this design work for 100 scores? Why or why not?

~hint Show the answer

No. You would need 100 variables and a very long ``total`` line. The code does not **manage complexity**.

hint~

## Your turn: Count the changes

Write down every line you would have to change to add a 6th score to the five-variable program. Then write how many lines change in the list version.

~hint Show the answer

Five-variable: add a variable, change the total line, and change the divisor (3 changes). List version: add one number to the list (1 change).

hint~

## Done @showdialog

Many separate variables make code long and hard to change.

