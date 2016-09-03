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

<h1 id="numericFunctions">Numeric</h1>

<h2 id="abs">abs</h2>

`number = abs(number)`

Returns the absolute value of a double value. If the argument is not negative, the argument is returned. If the argument is negative, the negation of the argument is returned.

<h2 id="aco">acos</h2>

`number = acos(number)`

Returns the arc cosine of a value; the returned angle is in the range 0.0 through pi.

<h2 id="acotan">acotan</h2>

`number = acotan(number)`

PI / 2 - atan(rads)

<h2 id="alpha">alpha</h2>

`string = alpha(number)`

number.toString()

<h2 id="asin">asin</h2>

`number = asin(number)`

Returns the arc sine of a value * 180 / PI.

<h2 id="atan">atan</h2>

`number = atan(number)`

Returns the arc tangent of a value * 180 / PI. 

<h2 id="cbrt">cbrt</h2>

`number = cbrt(number)`

Returns the cube root of a double value. For positive finite x, cbrt(-x) == -cbrt(x); that is, the cube root of a negative value is the negative of the cube root of that value's magnitude. 

<h2 id="cos">cos</h2>

`number = cos(radians)`

Returns the trigonometric cosine of an angle in radians. 

<h2 id="deg">deg</h2>

`degrees = deg(radians)`

rads * (180 / PI)

<h2 id="log10">log10</h2>

`number = log(number)`

Returns the natural logarithm (base e) of a double value.

<h2 id="log">log</h2>

`number = log(number)`

Returns the natural logarithm (base e) of a double value.

<h2 id="max">max</h2>

`number = max(number...)`

Returns the greater of several double values. That is, the result is the argument closer to positive infinity. If the arguments have the same value, the result is that same value.  Unlike the numerical comparison operators, this method considers negative zero to be strictly smaller than positive zero. If one argument is positive zero and the other negative zero, the result is positive zero.

<h2 id="min">min</h2>

`number = min(number...)`

Returns the smaller of several double values. That is, the result is the value closer to negative infinity. If the arguments have the same value, the result is that same value. Unlike the numerical comparison operators, this method considers negative zero to be strictly smaller than positive zero. If one argument is positive zero and the other is negative zero, the result is negative zero.

<h2 id="rad">rad</h2>

`radians = rad(degrees)`

degrees * (PI / 180)

<h2 id="root">root</h2>

`number = root(numberValue, power)`

10 ^ (log10(numberValue) / power)

<h2 id="round">round</h2>

`number = round(number)`

Returns the closest long to the argument, with ties rounding to positive infinity. 

<h2 id="sin">sin</h2>

`number = sin(degrees)`

Returns the trigonometric sine of an angle.

<h2 id="sqrt">sqrt</h2>

`number = sqrt(number)`

Returns the correctly rounded positive square root of a double value.

<h2 id="tan">tan</h2>

`number = tan(degrees)`

Returns the trigonometric tangent of an angle in radians. 

<h2 id="trunc">trunc</h2>

`number = trunc(number)`

Returns the largest (closest to positive infinity) double value that is less than or equal to the argument and is equal to a mathematical integer. 

<h2 id="toString">toString</h2>

`string = tostring(number, format*)`

`format`, if provided, must conform to the [Java Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html).

<h1 id="booleanFunctions">Boolean</h1>

<h2 id="if">if</h2>

`result= if (boolean, trueValue, falseValue)`

`boolean` is evaluated and if true then the `result` will be the `trueValue` otherwise the result will be the `falseValue`.

<h2 id="not">not</h2>

`booleanResult = not(boolean)`

Returns the opposite of boolean.

<h1 id="stringFunctions">String</h1>

<h2 id="cat">cat</h2>

`stringResult = strcat(string...)`

Any number of `string` values can be provided and all will be placed in order into `stringResult`.

<h2 id="empty">empty</h2>

`boolean = isEmpty(string)`

a.k.a.: `empty(string)`

<h2 id="indexof">indexof</h2>

`number = indexOf(string, character)`

Returns the index within this string of the first occurrence of the specified character.

<h2 id="isEmpty">isEmpty</h2>

`boolean = isEmpty(string)`

a.k.a.: `empty(string)`

<h2 id="lcase">lcase</h2>

`stringResult = lcase(string)`

Converts all of the characters in this String to lower case

<h2 id="length">length</h2>

`number = length(string)`

Returns the length of this string.

<h2 id="ltrim">ltrim</h2>

`stringResult = ltrim(string)`

Returns a string whose value is this string, with any leading whitespace removed.

<h2 id="match | matches">matches</h2>

`matchedPartString = match(string, pattern, case)`

`string` is what is searched over.

`pattern` is a [regex expression](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html). 

`case` is a boolean, if true then case does not matter while applying the pattern to the string (a.k.a.: `CASE_INSENSITIVE`).

<h2 id="metaphone">metaphone</h2>

`metaphoneString = metaphone(string)`

<h2 id="rtrim">rtrim</h2>

`stringResult = rtrim(string)`

Returns a string whose value is this string, with any trailing whitespace removed.

<h2 id="replace">replace</h2>

<h2 id="substr">substr</h2>

`stringResult = substr(string, beginIndex, endIndex)`

Returns a string that is a substring of this string. The substring begins at the specified beginIndex and extends to the character at index endIndex - 1. 

<h2 id="toHex">toHex</h2>

<h2 id="toInt">toInt</h2>

<h2 id="toFloat">toFloat</h2>

<h2 id="trim">trim</h2>

`stringResult = trim(string)`

Returns a string whose value is this string, with any leading and trailing whitespace removed.

<h2 id="ucase">ucase</h2>

`stringResult = ucase(string)`

Converts all of the characters in this String to upper case.

<h1 id="dateTimeFunctions">Date / Time</h1>

<h2 id="date">date</h2>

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


<h2 id="time">time</h2>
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



<h2 id="dateTime">dateTime</h2>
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



<h2 id="dateFmt">dateFmt</h2>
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



<h2 id="timeFmt">timeFmt</h2>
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



<h2 id="dateTimeFmt">dateTimeFmt</h2>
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



<h1 id="rateFunctions">Rate Functions</h1>

<h2 id="bandedRate">bandedRate</h2>

`number = bandedrate(tableName, baseAmount)`

<h2 id="rate">rate</h2>

`rate = flatrate(tableName, key...)`

`key` can be up to 5 string values used to look up the value in the "tableName".

<h2 id="tieredRate">tieredRate</h2>

`number = tieredRate(baseAmount, tableName)`