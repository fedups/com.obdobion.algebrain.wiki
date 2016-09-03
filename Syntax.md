Algebrain takes on the syntax of basic algebra with all of its fundamental formatting rules.  Parts of this syntax are [[Operators]] and [[Functions]], [[Constants]] and variables, and parentheses to control precedence where needed.

# Precedence
Precedence is the order in which operators are evaluated.  Algebrain conforms to the normal expectations for math.  For instance, the expectation is that multiplication is evaluated before addition.  `2 * 4 + 2 = 10` is true.  And so is `2 * (4 + 2) = 12`.  The parenthese cause the addition to be evaluated before the multiplication.  Any level of matching parentheses are allowed in Algebrain.

# Variables
A variable is the result of an assignment operator ([[Operators#assignment]]).  A variable can be used anywhere in an equation that a number or literal is allowed.  See the topic [[Operators#chaining]] to understand what the semi-colon is doing here.  This is creating a variable and then using it.  `denominator:=4; 40 / denominator = 10` results in `true`.