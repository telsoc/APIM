# Contribution guidelines
Contributions to the book are always appreciated. Make sure to read this thoroughly before doing so.

## Assumed knowledge
The reader is assumed to have experience in the programming language(s) - introducing programming concepts is outside of the scope of the book.

The reader is also assumed to have achieved at least a lower GCSE in maths. Telsoc is an international-friendly community, but we were founded in the UK, so we are using the UK's education system as a frame of reference.

## Contribution process 
Contributions can be made in any format - but will ultimately become [typst](https://github.com/typst/typst).

### Process of adding a section
When adding a section - follow this structure

1. Concept introduction
Using natural language, try to introduce your problem with as little mathematical terminology as possible (programming terminology is okay, try to keep it language-agnostic where possible). Also try, where possible, to avoid using common math phrases. Ideally this section will give the reader a *vague*, *incomplete* and potentially *incorrect* understanding of the concept, but will provide them with an understanding of how it is useful and where they might've seen it in code before..

2. Code example
Introduce the concept in code. Give a code example (or multiple examples). 

Imagine this section being cross-referenced with section 3 - use colours where possible to highlight similarities.

Yellow-bold should be used for language keywords.

You can write in [any language that we support](#Languages) - eventually this section will be populated with multiple different languages.

3. Notation equivalent 
This is where you will introduce what it looks like in mathematical notation.

4. Explaination
Here is where you explain what the code is doing, how it relates to the notation, and introduce more formal mathematical terminology.

5. Further notes
Here is where you make clear any further reading for a more complete understanding. And introduce

It's better to split a hard to approach concept into multiple sections and chain them together in the further reading section.

6. Exercises
This is where (someone else) will write a few problems. Not every section will have an exercises sub-section.

#### Unrefined Minimalist Example
1. Multiplication is used to denote multiple additions. This is called a product.
2. <span style="color: yellow">let</span> product = 5 <span style="color: red">\*</span> 5;
3. product = 5 <span style="color: red">x</span> 5
4. The code stores 5 + 5 + 5 + 5 + 5 in the variable *product* using this shorthand. In the notation this is denoted with an "x".
5. Sometimes you may see the notation written as a "⋅". Read **Section 1.2.0 - Advanced Nuclear Physics** for more details on this alternative notation.
6. Compute 2x5

#### Further styling guides
Outside of sections 2 and 3 - refer to variables with *italics*.

When referring to other sections, use **bold**.

When emphasising important statements, use **bold**.

**Do not overuse bold, doing so suggests that your explaination probably isn't simplified enough and you should consider splitting your section into multiple sections. If you want a more concrete example: bold should never highlight an entire paragraph. Thank you.**

#### Languages
Supported languages so far:
- C
- Python 3
- Scheme (Guile)
- Haskell

Where possible, don't use uncommon abstract data types (to use an example from JavaScript - don't use `Date`).

Always write your code to be as backwards compatible as possible (if you wanted to include typing in Python, do it separately, as typing breaks older versions). 

### Process of editing a section 
If you want to make an addition or change to an existing section - make an issue. 

Explain what your change is, and people can discuss.

### Process of adding a chapter
When adding a chapter - make a pull request. 

Create a folder `/chapter-name` and write out a brief introduction and a list of section titles in a file titled `introduction`. Then write your sections in separate files (refer to [test](#Process%20of%20adding%20a%20section). 

In the pull request message you should clearly state if there is knowledge from previous chapters that you depend on - this will influence where in the book your chapter will be placed.

Do **not** incorporate your section into the main book, that will be done when the final merge is ready.

### Process of "meta contributions"
Issues serve as a catch all for other contributions - such as debating the order of chapters/sections and requesting additions to "meta" files such as `README.md` or `CONTRIBUTING.md`.

## Being credited
Please make it clear how you wish to be credited. We include names alongside the sections that they helped contribute to along with their roles.

You can choose the name, or you can choose to be Anonymous (which will be denoted as "Anonymous").
