Concepts use by Transphporm;

## Identifiers
An identifier is a ...

## literals

booleans, strings, numbers, selectors, null

## values
Values, also known as constants, cannot be reduced any further in the grammar and are considered terminal. They are: boolean, string, number, and selector.

## Expressions
An expression consists of one or more operators, functions, operands, variables, and constants, that when evaluated, will produce a value. Expressions in Transphporm do not produce side effects. Transphporm categorises its expressions into several types: constant, relational, logical, and arithmetic.

There are two types of operators: unary and binary.
There are two types of operands: constants and functions.

Examples include: 

```!data(result)```
```data(result)==true```
```class|='awesome'```
```'e' in 'hello'```
```10 + 5```


This is the grammar used by Transphporm which has been defined in [Augmented Backus-Naur Form]().

```abnf
sheet = [whitespace] *directive rule-list [whitespace]

whitespace = SP / HTAB / newline
newline = LF / CR / CRLF
identifier = ALPHA *(ALPHA / DIGIT / "-" / "_")

; literals
string = (DQUOTE *( escaped-character / escaped-dquote / %x20-21 / %x23-7E / %xA1-FFFFFFFF ) DQUOTE)
    / ("'" *( escaped-character / escaped-squote / %x20-26 / %x28-7E / %xA1-FFFFFFFF ) "'")

escaped-character = "\n" / "\r" / "\t" / "\\"
escaped-dquote = "\" DQUOTE
escaped-squote = "\'"

directive = "@" identifier WSP string ";"

function = identifier "(" [arguments] ")"
function-call = identifier call-operator
arguments = expression *("," expression)

expression = equality
equality = match *(equality-operator match)
match = comparison *( ("^=" / "$=" / "|=") comparison )
comparison = term *(comparison-operator term)
term = factor *(("-" / "+") factor)
factor = unary *(("/" / "*") unary)
unary = "!" value / value

value = "null" / boolean / number / string / grouping / selector / identifier / function-call
boolean = "true" / "false"
number = ["-" / "+"] 1*DIGIT ["." 1*DIGIT]
grouping = "(" expression ")"
equality-operator = "!=" / "==" / "="
comparison-operator = ">=" / "<=" / ">" / "<"
match-operator = "^=" / "$=" / "|="
relational-operator = "in"

unary-operator = "!" | "(" [arguments] ")"
prefix-operator = "!"
postfix-operator = call-operator
call-operator = "(" [arguments] ")"

rule-list = [whitespace] 1*rule
rule = selector [whitespace] "{" property-list [whitespace] "}"
property-list = 1*([whitespace] identifier ":" [whitespace] expression ";")

selector = simple-selector / compound-selector / complex-selector / selector-list
simple-selector = type-selector / subclass-selector
type-selector = identifier / "*"
subclass-selector = id-selector / class-selector / attribute-selector / pseudo-class-selector / pseudo-function-selector
id-selector = "#" identifier
class-selector = "." identifier
attribute-selector = "[" expression "]"
pseudo-class-selector = ":" identifier
pseudo-function-selector = ":" function
pseudo-element-selector = ":" pseudo-class-selector
compound-selector = 1*(0*1type-selector *subclass-selector [pseudo-element-selector *(pseudo-class-selector / pseudo-function-selector)])
```