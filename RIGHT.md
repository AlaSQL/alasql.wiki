# Keyword `RIGHT`

`RIGHT` can be used as a string function or in a join clause.

### String Function

Returns the right part of a character string with the specified number of characters.

Syntax:
```sql
    RIGHT(character_expression, integer_expression)
```

Example:
```sql
    SELECT RIGHT('abcdefg', 2); -- Returns 'fg'
```

### RIGHT JOIN

Syntax:
```sql
    SELECT ... FROM table1 RIGHT JOIN table2
```

See also: [JOIN](Join), [LEFT](Left)