*   [Numeric](#numericOperators)
 *   [^ Power](#power)
 *   [* Multiply](#multiply)
 *   [/ Divide](#divide)
 *   [+ Add](#add)
 *   [- Subtract](#subtract)
 *   [% Remainder Division](#mod)
 *   [! Factorial](#factorial)
*   [Comparison](#comparisonOperators)
 *   [= Equal](#equal)
 *   [!= Not Equal](#notEqual)
 *   [> Greater than](#greaterThan)
 *   [<= Less than or Equal](#notGreaterThan)
 *   [< Less than](#lessThan)
 *   [>= Greater than or Equal](#notLessThan)
*   [Assignment](#assignmentOperators)
 *   [:= Assignment](#assignment)
 *   [; Chaining](#chaining)
*   [Boolean](#booleanOperators)
 *   [&& And](#and)
 *   [|| Or](#or)
 *   [!& Nand](#nand)
 *   [!| Nor](#nor)
 *   [~| Xor](#xor)
 *   [!~| XNor](#xnor)

<h1 id="numericOperators">Numeric Operators</h1>

<h2 id="power">Power</h2>
`number := number ^ power`

<h2 id="multiply">Multiply</h2>
`number := number * number`

<h2 id="divide">Divide</h2>
`number := number / number`

<h2 id="add">Add</h2>
`number := number + number`

<h2 id="subtract">Subtract</h2>
`number := number - number`

<h2 id="mod">Remainder division</h2>
`remainder := numerator % divisor`

<h2 id="factorial">Factorial</h2>
`remainder := numerator % divisor`

<h1 id="comparisonOperators">Comparison</h1>
Whenever two things are compared the result is a boolean.

<h2 id="equal">= Equal</h2>
`boolean := anything = anything`

<h2 id="notEqual">!= Not Equal</h2>
`boolean := anything != anything`

<h2 id="greaterThan">> Greater than</h2>
`boolean := number > number`

<h2 id="notGreaterThan"><= Less than or Equal</h2>
This is also known as "not greater than".

`boolean := number <= number`

<h2 id="lessThan">< Less than</h2>
`boolean := number < number`

<h2 id="notLessThan">>= Greater than or Equal</h2>
This is also known as "not less than".

`boolean := number >= number`

<h1 id="assignmentOperators">Assignment</h1>
The assignment operator is sometimes confused with the equals comparison operator.  Remember that there is a : when you are assigning a result to a variable.

<h2 id="assignment">:= Assignment</h2>
Assigning the result of some equation to a variable.  This variable can then be used in other parts of the equation.  See the topic on chaining for ideas on how and why to use the assignment operator.

`result := anything`

<h2 id="chaining">; Chaining</h2>
Multiple equations can be chained together with e semi-colon.  They will be executed in order from left to right.  In this example the variable is assigned to a value and then it is used in the second equation.

`myVariable := 4; myVariable * 2`

<h1 id="booleanOperators">Boolean</h1>

<h2 id="and">&& And</h2>
`boolean := boolean && boolean`

<h2 id="or">|| Or</h2>
`boolean := boolean || boolean`

<h2 id="nand">!& Nand</h2>
`boolean := boolean !& boolean`

<h2 id="nor">!| Nor</h2>
`boolean := boolean ~| boolean`

<h2 id="xor">~| Xor</h2>
`boolean := boolean >~| boolean`

<h2 id="xnor">!~| XNor</h2>
`boolean := boolean !~| boolean`

