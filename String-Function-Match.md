`matchedPartString = match(string, pattern, case)`

`string` is what is searched over.

`pattern` is a [regex expression](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html). 

`case` is a boolean, if true then case does not matter while applying the pattern to the string (a.k.a.: `CASE_INSENSITIVE`).

This function is a.k.a.: `matches(string, pattern, case)`