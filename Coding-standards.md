## TL;DR

A quick summary of our code style for the impatient

 * All languages

   - 4-space, soft-tab indents
   - 80-character line lengths where practical
   - naming:
     * variables
       - prefer words to abbreviations to single letters
       - exceptions for "throw-aways" (e.g. i,j loops)
     * only begin with lowercase letters or _, except for class names

How to handle acronyms like HTML, PDF, URL ?

 * Python

   - PEP8
   - naming
     * snake_case variables, functions, and methods
     * PascalCase classes
     * avoid name-mangled dunder privates. In general, use dunders only for conventional and language-specific cases (__init__, __pycache__, etc.)

 * Javascript

   - 1TBS brace styling (`{` goes on end of block def line) with no skimping on braces for single-line statements
   - naming
     * camelCase functions and variables
     * PascalCase functions (?) and classes (um?) # TODO: this needs attention

# KnightLab Coding Standards

 * [Python](https://github.com/NUKnightLab/tools-and-techniques/wiki/Coding-standards:-Python)
 * [Javascript](https://github.com/NUKnightLab/tools-and-techniques/wiki/Coding-standards:-Javascript)

## General principles

 * Defer to community coding standards when possible
 * use [EditorConfig](http://editorconfig.org/) where possible
 * practice a general code review process


## Resources/References

### Multi-language/language independent

 * (MOZ) [Mozilla Code conventions](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Coding_Style)
Not definitive, but can be used as a broader reference if needed. They get some things wrong. The brace style they define is not K&R as stated. It is 1TBS, which is what we will be using

### Javascript

 * (Crockford) Douglas Crockford's [Code Conventions for the JavaScript Programming Language] (http://javascript.crockford.com/code.html)
 * (GJS) [Google Javascript Style Guide](https://google.github.io/styleguide/javascriptguide.xml)
Comment docs. JS Docs: http://usejsdoc.org/
 * (JSDOC) [http://usejsdoc.org/]

### Python

 * (PEP8) [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
 * (PEP20) [PEP 20 -- the Zen of Python](https://www.python.org/dev/peps/pep-0020/)
 * (Goodger) [David Goodger's Code like a Pythonista: Idiomatic Python](http://python.net/~goodger/projects/pycon/2007/idiomatic/handout.html)
 * (Reitz) [Kenneth Reitz's The Hitchhiker's Guide to Python](http://docs.python-guide.org/en/latest/)

### CSS/Sass (We need to pick one)

 * (OOCSS) [Object-Oriented CSS](https://github.com/stubbornella/oocss/wiki)
 * (BEM) [BEM](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)
 * (SMACSS) [SMACSS](https://smacss.com/) 


## Categories of concern (source: Wikipedia)

 * Indent style conventions
 * spaces or tabs. Use soft tabs
 * brace placement
 * Line length conventions
 * Naming conventions

## Commenting code

If your code needs a lot of comments, step back and consider if you've chosen suitable variable and function names. Also, if you feel the need to comment about what a big block of code does, that's a good hint that you should pull it out into a function with a meaningful name with a function-level document
Consider writing comments for modules, classes and functions before you write the code, to make sure your intentions are clear

Keep comments accurate. Outdated comments are crazy-making

JS Doc for javascript documentation 

## Programming practices

Git - when to branch, commit, pull request
commit messages - utilize # and @
Rebase vs Merging. Do we want merge commits? 
Squashing commits and making sure commits are tied to features, bugs etc

## Programming principles

avoid premature optimization
maintain clarity about separation of concerns. 


## Programming rules of thumb

if your function is longer than about  20 lines, it should probably be more than one function

## Programming style conventions

clarity before cleverness






