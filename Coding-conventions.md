# TL;DR

A quick summary of our code style for the impatient

 * All languages

   - 4-space, soft-tab indents

 * Python

   - PEP8

 * Javascript

   - 1TBS brace styling (`{` goes on end of block def line) with no skimping on braces for single-line statements

# KnightLab Coding Conventions

 * Python [Python](https://github.com/NUKnightLab/tools-and-techniques/wiki/Coding-conventions:-Python)
 * [Javascript](https://github.com/NUKnightLab/tools-and-techniques/wiki/Coding-conventions:-Javascript)

# Old notes from Box

As more people are involved in creating and maintaining code for Knight Lab, coding conventions will improve our ability to move between projects and tasks. 

This is a DRAFT document documenting our coding standards.

First, as a general principle, we should defer to community coding standards. Where not otherwise specified, we adhere to these as baselines. (Note that while this is in draft, there are probably candidate references below which we'll omit.) (Also, it's ok to disagree with things in these. But we should collectively discuss cases where we want to go against a recommendation, and only do it if we have consensus. We should also make clear in our own style guides cases where we are deliberately going counter to one of our reference guides.)

Multi-language/language independent
Mozilla Code conventions
Not definitive, but can be used as a broader reference if needed. They get some things wrong. The brace style they define is not K&R as stated. It is 1TBS, which is what we will be using

Javascript
Douglas Crockford's Code Conventions for the JavaScript Programming Language
Google Javascript Style Guide
Comment docs. JS Docs: http://usejsdoc.org/

Python
PEP 8 -- Style Guide for Python Code
PEP 20 -- the Zen of Python
David Goodger's Code like a Pythonista: Idiomatic Python
Kenneth Reitz's The Hitchhiker's Guide to Python

CSS/Sass (We need to pick one)
Objective Oriented CSS (OOCSS)
BEM 
SMACSS

Where possible, we should use EditorConfig to facilitate adherence to these standards. We should also hold regular code reviews and consider using git pull requests to force code through "outside eyes" to improve compliance with these standards.

Core conventions and principles

To help us consider what areas we might want to articulate our practices for, here's a list of subcategories of coding conventions from Wikipedia

Indent style conventions
spaces or tabs. Use soft tabs. 4-space indents for both Python and Javascript (and likely others)
how many
brace placement
1TBS: { goes at the end of the block opening line
use braces even if not needed, e.g. for single-line control statements

Line length conventions
Is this necessary anymore? Many editors softwrap, and enforcing line lengths can lead edits into tedious re-wrapping. But...
Naming conventions
variables
prefer words to abbreviations to single letters, except when the variable is "throw-away" as in loops
snake_case for variables; CamelCase for class names. what about functions? we have a camel-case legacy
only begin with lowercase letters, except for class names. (I'm ok with leading _ but Crockford disses it)
How to handle acronyms like HTML, PDF, URL ?

Comment conventions
If your code needs a lot of comments, step back and consider if you've chosen suitable variable and function names. Also, if you feel the need to comment about what a big block of code does, that's a good hint that you should pull it out into a function with a meaningful name with a function-level document
Consider writing comments for modules, classes and functions before you write the code, to make sure your intentions are clear
Keep comments accurate. Outdated comments are crazy-making
JS Doc for javascript documentation 

Programming practices
Git - when to branch, commit, pull request
commit messages - utilize # and @
Rebase vs Merging. Do we want merge commits? 
Squashing commits and making sure commits are tied to features, bugs etc

Programming principles
avoid premature optimization
maintain clarity about separation of concerns. 


Programming rules of thumb
if your function is longer than about  20 lines, it should probably be more than one function

Programming style conventions
clarity before cleverness






