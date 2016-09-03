The syntax of an operator is `<left part> <operator> <right part>` as in `4 / 2`.  There is one exception to this in the factorial operator where there is no right part.

Multiplication is assumed when no operator is found but one is expected.  These seems natural when you have something like this `2(4 / 8)` and expect 4.  This is the same as `2 * (4 / 8)`, the `*` is assumed.

There is usually no need add extra spaces.  `4 / 2` is the same as `4/2`.  However, care needs to be taken so that Algebrain understands if you are meaning subtraction or using a negative number.  The rule is that a minus sign immediately followed by a number is considered to be a negative sign.  `4 - 2` is 2.  But `4-2` is -8.  The reason that the value is -8 is that the the minus sign is considered to make it a negative 2 (-2).  And because then there is no operator it is assumed that you want `4 * -2`.  The lesson here is that you need spaces after a minus sign if you want subtraction.

<h2>List of all Operators by Type</h2>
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
 *   [> Greaterthan](#greaterThan)
 *   [<= Less than or Equal](#notGreaterThan)
 *   [< Less than](#lessThan)
 *   [>= Greater than or Equal](#notLessThan)
*   [Assignment](#assOps)
 *   [:= Assignment](#assignment)
 *   [; Chaining](#chaining)
*   [Boolean](#booleanOperators)
 *   [&& And](#and)
 *   [|| Or](#or)
 *   [!& Nand](#nand)
 *   [!| Nor](#nor)
 *   [~| Xor](#xor)
 *   [!~| XNor](#xnor)

<h2 id="numericOperators">Numeric Operators</h2>

<h3 id="power">Power</h3>
`number := number ^ power`

<h3 id="multiply">Multiply</h3>
`number := number * number`

<h3 id="divide">Divide</h3>
`number := number / number`

<h3 id="add">Add</h3>
`number := number + number`

<h3 id="subtract">Subtract</h3>
`number := number - number`

<h3 id="mod">Remainder division</h3>
`remainder := numerator % divisor`

<h3 id="factorial">Factorial</h3>
`factorial := number!`

<h2 id="comparisonOperators">Comparison</h2>
Whenever two things are compared the result is a boolean.

<h3 id="equal">Equal</h3>
`boolean := anything = anything`

<h3 id="notEqual">Not Equal</h3>
`boolean := anything != anything`

<h3 id="greaterThan">Greater than</h3>
`boolean := number > number`

<h3 id="notGreaterThan">Less than or Equal</h3>
This is also known as "not greater than".

`boolean := number <= number`

<h3 id="lessThan">Less than</h3>
`boolean := number < number`

<h3 id="notLessThan">Greater than or Equal</h3>
This is also known as "not less than".

`boolean := number >= number`

<h2 id="assOps">Assignment</h2>
The assignment operator is sometimes confused with the equals comparison operator.  Remember that there is a : when you are assigning a result to a variable.

<h3 id="assignment">Assignment</h3>
Assigning the result of some equation to a variable.  This variable can then be used in other parts of the equation.  See the topic on chaining for ideas on how and why to use the assignment operator.

`result := anything`

<h3 id="chaining">Chaining</h3>
Multiple equations can be chained together with e semi-colon.  They will be executed in order from left to right.  In this example the variable is assigned to a value and then it is used in the second equation.

`myVariable := 4; myVariable * 2`

<h2 id="booleanOperators">Boolean</h2>

<h3 id="and">And</h3>
`boolean := boolean && boolean`

<h3 id="or">Or</h3>
`boolean := boolean || boolean`

<h3 id="nand">Nand</h3>
`boolean := boolean !& boolean`

<h3 id="nor">Nor</h3>
`boolean := boolean ~| boolean`

<h3 id="xor">Xor</h3>
`boolean := boolean >~| boolean`

<h3 id="xnor">XNor</h3>
`boolean := boolean !~| boolean`

