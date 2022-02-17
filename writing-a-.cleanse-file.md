for the application to work, you need to 

1. include a `.cleanse` file at the root of the project you wish to use the cleanser on. 
2. add `.cleanse` to your `.gitignore` (where applicable)

With this file, you can specify which extensions to search, any additional words that should be censored and any words that should be ignored. The file is typically structured like the following

```
# comments look like this

# you must include the . before the extension
!extensions
.cs
.js
.txt
.py

# additional words to block, you can omit this header entirely 
# if you do not wish to add extra words
!words
bad
word

# words to ignore despite being on some list. this list also 
# removes words that may have been added under the !words header
!suppress
australia
america
```

make sure to place this at the root of the project directory and add the `.cleanse` to the `.gitignore` if it exists.
