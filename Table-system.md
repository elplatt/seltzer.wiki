## Defining a table
To define a table named "foo", create a function called foo_table which takes an array called $opts as a parameter and returns a [[Table System : Data Structure]].

## Rendering HTML for a table
There are two options to render HTML for a table.

**Option 1.** (preferred) To render a table called "foo", call theme('table', 'foo', $opts), where $opts is an optional array of options.

**Option 2.** (deprecated) To render a table called "foo", call theme('table', foo_table($opts)).