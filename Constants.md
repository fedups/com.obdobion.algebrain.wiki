*   [Constants](#constants)
    *   [PI](#pi)
    *   [E](#e)
    *   [true](#true)
    *   [false](#false)
    *   [today](#today)
    *   [now](#now)

<h1 id="constants"></h1>
<h2 id="pi">PI</h2>
PI = 3.14159265358979323846

<h2 id="e">E</h2>
E = 2.7182818284590452354

<h2 id="true">true</h2>
`TRUE = true`

example: `match('SomethingHere', '[a-z]*', true)`

<h2 id="false">false</h2>
FALSE = false

example: match('SomethingHere', '[a-z]*', false)

<h2 id="today">today</h2>

today = "today"

This allows for using a variable instead of a string in date functions. Either will work. 

`date(today)` vs `date("today")`

<h2 id="now">now</h2>

now= "now"

This allows for using a variable instead of a string in time functions. Either will work. 

`time(now)` vs `time("now")`
