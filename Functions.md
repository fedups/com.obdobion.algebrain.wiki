The syntax of a function is a function name followed by parameters in parentheses.  The result is then made available at that point in the equation.  For example: the square root of 16 is 4, it is written like this `4 = sqrt(16)`.  This results in the value true because the [[Operators#equal]] causes 4 to be compared to the result of the function.

Multiple parameters in a function are separated by commas.  `max(1, 2, 3)` would evaluate to 3.

A function can be used anywhere a number or literal can be used.  'sqrt (abs(-16))` shows that a function can be embedded within another function.

<h2>List of all Functions by Type</h2>
*  [Numeric](#numericFunctions)
  *   [abs](#abs)
  *   [acos](#acos)
  *   [acotan](#acotan)
  *   [alpha](#alpha)
  *   [asin](#asin)
  *   [atan](#atan)
  *   [cbrt](#cbrt)
  *   [cos](#cos)
  *   [deg](#deg)
  *   [log10](#log10)
  *   [log](#log)
  *   [max](#max)
  *   [min](#min)
  *   [rad](#rad)
  *   [root](#root)
  *   [round](#round)
  *   [sin](#sin)
  *   [sqrt](#sqrt)
  *   [tan](#tan)
  *   [trunc](#trunc)
  *   [toString](#toString)
*  [Boolean](#booleanFunctions)
  *   [if](#if)
  *   [not](#not)
*  [String](#stringFunctions)
  *   [cat](#cat)
  *   [empty](#empty)
  *   [indexof](#indexof)
  *   [isEmpty](#isEmpty)
  *   [lcase](#lcase)
  *   [length](#length)
  *   [ltrim](#ltrim)
  *   [match | matches](#matches)
  *   [metaphone](#metaphone)
  *   [rtrim](#rtrim)
  *   [replace](#replace)
  *   [substr](#substr)
  *   [toHex](#toHex)
  *   [toInt](#toInt)
  *   [toFloat](#toFloat)
  *   [trim](#trim)
  *   [ucase](#ucase)
*  [Date / Time](#dateTimeFunctions)
  *   [date](#date)
  *   [time](#time)
  *   [dateTime](#dateTime)
  *   [dateFmt](#dateFmt)
  *   [timeFmt](#timeFmt)
  *   [dateTimeFmt](#dateTimeFmt)
*  [Rate](#rateFunctions)
  *   [bandedRate](#bandedRate)
  *   [rate](#rate)
  *   [tieredRate](#tieredRate)

<h2 name="numericFunctions">Numeric</h2>

<h3 name="abs">abs</h3>

`number = abs(number)`

Returns the absolute value of a double value. If the argument is not negative, the argument is returned. If the argument is negative, the negation of the argument is returned.

<h3 name="aco">acos</h3>

`number = acos(number)`

Returns the arc cosine of a value; the returned angle is in the range 0.0 through pi.

<h3 name="acotan">acotan</h3>

`number = acotan(number)`

PI / 2 - atan(rads)

<h3 name="alpha">alpha</h3>

`string = alpha(number)`

number.toString()

<h3 name="asin">asin</h3>

`number = asin(number)`

Returns the arc sine of a value * 180 / PI.

<h3 name="atan">atan</h3>

`number = atan(number)`

Returns the arc tangent of a value * 180 / PI. 

<h3 name="cbrt">cbrt</h3>

`number = cbrt(number)`

Returns the cube root of a double value. For positive finite x, cbrt(-x) == -cbrt(x); that is, the cube root of a negative value is the negative of the cube root of that value's magnitude. 

<h3 name="cos">cos</h3>

`number = cos(radians)`

Returns the trigonometric cosine of an angle in radians. 

<h3 name="deg">deg</h3>

`degrees = deg(radians)`

rads * (180 / PI)

<h3 name="log10">log10</h3>

`number = log(number)`

Returns the natural logarithm (base e) of a double value.

<h3 name="log">log</h3>

`number = log(number)`

Returns the natural logarithm (base e) of a double value.

<h3 name="max">max</h3>

`number = max(number...)`

Returns the greater of several double values. That is, the result is the argument closer to positive infinity. If the arguments have the same value, the result is that same value.  Unlike the numerical comparison operators, this method considers negative zero to be strictly smaller than positive zero. If one argument is positive zero and the other negative zero, the result is positive zero.

<h3 name="min">min</h3>

`number = min(number...)`

Returns the smaller of several double values. That is, the result is the value closer to negative infinity. If the arguments have the same value, the result is that same value. Unlike the numerical comparison operators, this method considers negative zero to be strictly smaller than positive zero. If one argument is positive zero and the other is negative zero, the result is negative zero.

<h3 name="rad">rad</h3>

`radians = rad(degrees)`

degrees * (PI / 180)

<h3 name="root">root</h3>

`number = root(numberValue, power)`

10 ^ (log10(numberValue) / power)

<h3 name="round">round</h3>

`number = round(number)`

Returns the closest long to the argument, with ties rounding to positive infinity. 

<h3 name="sin">sin</h3>

`number = sin(degrees)`

Returns the trigonometric sine of an angle.

<h3 name="sqrt">sqrt</h3>

`number = sqrt(number)`

Returns the correctly rounded positive square root of a double value.

<h3 name="tan">tan</h3>

`number = tan(degrees)`

Returns the trigonometric tangent of an angle in radians. 

<h3 name="trunc">trunc</h3>

`number = trunc(number)`

Returns the largest (closest to positive infinity) double value that is less than or equal to the argument and is equal to a mathematical integer. 

<h3 name="toString">toString</h3>

`string = tostring(number, format*)`

`format`, if provided, must conform to the [Java Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html).

<h2 name="booleanFunctions">Boolean</h2>

<h3 name="if">if</h3>

`result= if (boolean, trueValue, falseValue)`

`boolean` is evaluated and if true then the `result` will be the `trueValue` otherwise the result will be the `falseValue`.

<h3 name="not">not</h3>

`booleanResult = not(boolean)`

Returns the opposite of boolean.

<h2 name="stringFunctions">String</h2>

<h3 name="cat">cat</h3>

`stringResult = strcat(string...)`

Any number of `string` values can be provided and all will be placed in order into `stringResult`.

<h3 name="empty">empty</h3>

`boolean = isEmpty(string)`

a.k.a.: `empty(string)`

<h3 name="indexof">indexof</h3>

`number = indexOf(string, character)`

Returns the index within this string of the first occurrence of the specified character.

<h3 name="isEmpty">isEmpty</h3>

`boolean = isEmpty(string)`

a.k.a.: `empty(string)`

<h3 name="lcase">lcase</h3>

`stringResult = lcase(string)`

Converts all of the characters in this String to lower case

<h3 name="length">length</h3>

`number = length(string)`

Returns the length of this string.

<h3 name="ltrim">ltrim</h3>

`stringResult = ltrim(string)`

Returns a string whose value is this string, with any leading whitespace removed.

<h3 name="match | matches">matches</h3>

`matchedPartString = match(string, pattern, case)`

`string` is what is searched over.

`pattern` is a [regex expression](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html). 

`case` is a boolean, if true then case does not matter while applying the pattern to the string (a.k.a.: `CASE_INSENSITIVE`).

<h3 name="metaphone">metaphone</h3>

`metaphoneString = metaphone(string)`

<h3 name="rtrim">rtrim</h3>

`stringResult = rtrim(string)`

Returns a string whose value is this string, with any trailing whitespace removed.

<h3 name="replace">replace</h3>

<h3 name="substr">substr</h3>

`stringResult = substr(string, beginIndex, endIndex)`

Returns a string that is a substring of this string. The substring begins at the specified beginIndex and extends to the character at index endIndex - 1. 

<h3 name="toHex">toHex</h3>

<h3 name="toInt">toInt</h3>

<h3 name="toFloat">toFloat</h3>

<h3 name="trim">trim</h3>

`stringResult = trim(string)`

Returns a string whose value is this string, with any leading and trailing whitespace removed.

<h3 name="ucase">ucase</h3>

`stringResult = ucase(string)`

Converts all of the characters in this String to upper case.

<h2 name="dateTimeFunctions">Date / Time</h2>

<h3 name="date">date</h3>

`calendar = date(date, adjustments*, format*)`

#### `date` can be one of several things that all represent a date / time.

* `"today"`: today's date without a time part.

* `"now"`: today's date with the current time.

* A string date that will be parsed with the `format' to convert it to an internal calendar.

* A calendar from a previous `date` funtion.

* A number that represents the milliseconds from 1/1/1970.

#### `adjustments`

[See calendar](https://github.com/fedup41/algebrain/wiki)

This is an optional parameter.  If provided it will be processed against `date` to compute a new calendar.

#### `format`

Optional and is used to parse a provided "string" version of the date parameter.


<h3 name="time">time</h3>
`calendar = date(date, adjustments*, format*)`

#### `date` can be one of several things that all represent a date / time.

* `"today"`: today's date without a time part.

* `"now"`: today's date with the current time.

* A string date that will be parsed with the `format' to convert it to an internal calendar.

* A calendar from a previous `date` funtion.

* A number that represents the milliseconds from 1/1/1970.

#### `adjustments`

[See calendar](https://github.com/fedup41/algebrain/wiki)

This is an optional parameter.  If provided it will be processed against `date` to compute a new calendar.

#### `format`

Optional and is used to parse a provided "string" version of the date parameter.



<h3 name="dateTime">dateTime</h3>
`calendar = date(date, adjustments*, format*)`

#### `date` can be one of several things that all represent a date / time.

* `"today"`: today's date without a time part.

* `"now"`: today's date with the current time.

* A string date that will be parsed with the `format' to convert it to an internal calendar.

* A calendar from a previous `date` funtion.

* A number that represents the milliseconds from 1/1/1970.

#### `adjustments`

[See calendar](https://github.com/fedup41/algebrain/wiki)

This is an optional parameter.  If provided it will be processed against `date` to compute a new calendar.

#### `format`

Optional and is used to parse a provided "string" version of the date parameter.



<h3 name="dateFmt">dateFmt</h3>
`calendar = date(date, adjustments*, format*)`

#### `date` can be one of several things that all represent a date / time.

* `"today"`: today's date without a time part.

* `"now"`: today's date with the current time.

* A string date that will be parsed with the `format' to convert it to an internal calendar.

* A calendar from a previous `date` funtion.

* A number that represents the milliseconds from 1/1/1970.

#### `adjustments`

[See calendar](https://github.com/fedup41/algebrain/wiki)

This is an optional parameter.  If provided it will be processed against `date` to compute a new calendar.

#### `format`

Optional and is used to parse a provided "string" version of the date parameter.



<h3 name="timeFmt">timeFmt</h3>
`calendar = date(date, adjustments*, format*)`

#### `date` can be one of several things that all represent a date / time.

* `"today"`: today's date without a time part.

* `"now"`: today's date with the current time.

* A string date that will be parsed with the `format' to convert it to an internal calendar.

* A calendar from a previous `date` funtion.

* A number that represents the milliseconds from 1/1/1970.

#### `adjustments`

[See calendar](https://github.com/fedup41/algebrain/wiki)

This is an optional parameter.  If provided it will be processed against `date` to compute a new calendar.

#### `format`

Optional and is used to parse a provided "string" version of the date parameter.



<h3 name="dateTimeFmt">dateTimeFmt</h3>
`calendar = date(date, adjustments*, format*)`

#### `date` can be one of several things that all represent a date / time.

* `"today"`: today's date without a time part.

* `"now"`: today's date with the current time.

* A string date that will be parsed with the `format' to convert it to an internal calendar.

* A calendar from a previous `date` funtion.

* A number that represents the milliseconds from 1/1/1970.

#### `adjustments`

[See calendar](https://github.com/fedup41/algebrain/wiki)

This is an optional parameter.  If provided it will be processed against `date` to compute a new calendar.

#### `format`

Optional and is used to parse a provided "string" version of the date parameter.



<h2 name="rateFunctions">Rate Functions</h2>

<h3 name="bandedRate">bandedRate</h3>

`number = bandedrate(tableName, baseAmount)`

<h3 name="rate">rate</h3>

`rate = flatrate(tableName, key...)`

`key` can be up to 5 string values used to look up the value in the "tableName".

<h3 name="tieredRate">tieredRate</h3>

`number = tieredRate(baseAmount, tableName)`