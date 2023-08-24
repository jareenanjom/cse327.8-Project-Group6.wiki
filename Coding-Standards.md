## Coding Standards (Python):
### Naming Conventions:

### Variable Name:
All variable names must be in lower case. If the variable is multi-worded, it must be named as such: "underscores_and_lowercase". For Boolean type variables, start with "is/has/have".

**Example:**

has_lastname

variable_one

set_price

### Constants Name:
Constants are typically written in all upper case letters with underscores separating words and are defined on the module level.

**Example:**

PI

GRAVITY

### Method Name:
Method names must be in lower case. Multiple word names must be separated with underscores.

**Example:**

def one_function():

....print("Hello World!")

### Package and Module Names:
Package or module name must be in lower case and as minimal as possible. Multi-worded variables must be separated with underscores.

### Class Name:
Pascal casing must be used for class names.

**Example:**

class OneClass:

....a=21

### Exception Names:
The same naming convention for class names can be used. The suffix "Error" must be used if the exception is an error.

### Indentation:
Per indentation level, 4 spaces must be used.

**Example:**

def one_function(

....a= 1

....b= 2)


## Coding Standards (HTML):

### Naming Conventions:

### Doctype:
Always use the minimal, version-less doctype.

**Example:**

`<!doctype html>`

### Validation:

All HTML pages should be checked against the W3C validator to ensure that the markup is correct. 

### Self-closing Elements:

All tags must be properly closed. For tags that are self-closing, the forward slash should have one space preceding it.

**Example:**

`<br />`

### Attributes and Tags:

All tags and attributes must be written in lowercase.

**Example:**

`<img src="image.jpg">`

### Quotes:

All attributes must have a value, and must use double or single quotes.

**Example:**

`<a href="https://www.google.com">Hello Google!</a>`

### Indentation:

Use tabs and not spaces. Closing blocks should match the same indentation level as the opening block.

**Example:**

'<div class="myDiv">'
'   <h2>Heading</h2>'
'   <p>Paragraph</p>'
'</div>'

### Comments

It may be more useful to add a comment to the closing tag.

**Example:**

`<div class="square"></div> <!--This is a class named square.-->`



