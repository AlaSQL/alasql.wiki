# Keyword `BREAK`

`BREAK` exits the current loop (WHILE, etc.).

Syntax:
```sql
    BREAK [label];
```

Example:
```sql
    WHILE @i < 10
    BEGIN
        SET @i = @i + 1;
        IF @i = 5 BREAK;
    END
```

See also: [CONTINUE](Continue), [WHILE](While), [LEAVE](Leave), [ITERATE](Iterate)