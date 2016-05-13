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

