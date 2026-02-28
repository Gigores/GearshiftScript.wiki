Variables can be declared using the `let` keyword:
```
let variable = 10
```
You can also declare a variable without immediately assigning it:
```
let variable
```
In this case its value will be `null`.

## Constants

Constant variables are variables that cannot be reassigned. They can be declared using the `const` keyword:
```
const CONSTANT = 15
CONSTANT = 12  # ERROR
```
They can also be declared without immediate assignment and assigned a proper value in the future:
```
const CONSTANT
CONSTANT = 12  # This is fine
CONSTANT = 15  # Not anymore, ERROR
```
