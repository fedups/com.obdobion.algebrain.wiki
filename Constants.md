*   [Constants](#constants)
    *   [PI](#pi)
    *   [E](#e)
    *   [true](#true)
    *   [false](#false)
    *   [today](#today)
    *   [now](#now)

<h1 name="constants"></h1>
<h2 name="pi">PI</h2>
PI = 3.14159265358979323846

<h2 name="e">E</h2>
E = 2.7182818284590452354

<h2 name="true">true</h2>
`TRUE = true`

example: `match('SomethingHere', '[a-z]*', true)`

<h2 name="false">false</h2>
FALSE = false

example: match('SomethingHere', '[a-z]*', false)

<h2 name="today">today</h2>

today = "today"

This allows for using a variable instead of a string in date functions. Either will work. 

`date(today)` vs `date("today")`

<h2 name="now">now</h2>

now= "now"

This allows for using a variable instead of a string in time functions. Either will work. 

`time(now)` vs `time("now")`
