The following are general rules of thumb that will help you write concise, good looking, and well organized guides.

# Listing blocks (code snippets, output, etc.)

If a piece of code can be removed from your class/file/whatever without breaking anything, then it can be separated into its own listing block. Otherwise, put all of your code into a single listing block and follow it with explanations.

Must be in a single listing block:
- classes where methods depend on each other
- small class

Can be separated into multiple listing blocks:
- JUnit class (separate each test case)
- build files (Maven, Gradle, etc)

## Things you should not list

Never list any utility classes/files/etc. These are meant to help with the main implementation, so there is no need to cover them in detail. Instead, mention that they exist, briefly state what they are used for, and tell the user where they can find them. Add detailed comments into these files so if a user does become curious about them, then they can read these comments for good reference.

# Explaining code

- If your listing block is small and does only one function (ex. Maven dependency), then just explain what it does underneath.
- If your listing block is large and cannot be separated into smaller bits, then refer to pieces of code via method names, class names, annotations, etc. If a piece of code cannot be referred to by some general name, then it can be listed again for clarity. However, try to not list pieces of code that are more than 3 lines long.

Example of small listing block:
![](https://imgur.com/a/TYDLl)

Example of large listing block:
![](https://imgur.com/a/9mRgL)