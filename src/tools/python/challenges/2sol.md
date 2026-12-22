# Solution

- Create a program that allows the user to enter a word/phrase, and outputs the first letter of that word/phrase
```py
word = input()
print(word[0])
```
- Create a list with one string of your choice in it
- Then prompt the user to enter a number, and add that number to the list. Then add the result of multiplying your number by 2 to the list. Then print the list
	- Ex. `[“Apple”, 10, 20]`    
	- `[“Mousepad”, 13, 26]`

```py
items = ["Cargo"]
number = int(input()) # change this

items.append(number)
items.append(2 * number)
print(items)
```

{{#authors lmaxwell24,Slendrum465}}