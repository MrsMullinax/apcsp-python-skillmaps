# Explain It

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Create task Written Response 2 asks how your list **manages complexity** in your program. Practice with the average program.

## A weak answer

"The list stores the scores."

Why is this a weak answer?

~hint Show the answer

It only says what a list is. It does not explain how the list makes the program **simpler** or what would happen **without** it.

hint~

## A strong answer

"The list ``scores`` lets the program store any number of scores under one name. Without the list I would need a separate variable for every score, and I would have to rewrite the total and the average each time a score was added. With the list, one loop works for all scores."

Which two things does this answer do that the weak answer does not?

~hint Show the answer

It says what the program would look like **without** the list, and it says what the list makes **easier**.

hint~

## Your turn

Write 2 to 3 sentences for this list:

```python
names = ["Ava", "Ben", "Cy"]
for n in names:
    game.splash("Hi " + n)
```

~hint Show the answer

Example: The list ``names`` holds all the names under one name. Without it I would need one ``game.splash`` for every person. With the list, one loop greets everyone, and adding a name changes only the list.

hint~

## Done @showdialog

Next is the checkpoint.

