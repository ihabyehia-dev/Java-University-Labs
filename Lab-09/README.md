# Java Lab 9 - Stack and Balanced Brackets

[All Java labs](../README.md)

This Java exercise implements a simple **character stack using an array**. It checks whether parentheses, square brackets and curly braces match.

## Features
- `push`, `pop` and `peek`
- Detect whether the stack is empty or full
- Check matching pairs such as `( )`, `[ ]` and `{ }`
- Read an expression and report whether its brackets are balanced

## Files
- `Charstack.java` - custom array stack
- `main1.java` - takes input using `Scanner`

## Run
Create an Eclipse project, add both files to package `ihab_lab7`, then run `main1.java`.

## Try these inputs
- `(a+b) * [c]` - balanced
- `([{}])` - balanced
- `([)]` - unbalanced
- `((` - unbalanced

This is a classroom stack implementation, not Java's built-in Stack collection.
