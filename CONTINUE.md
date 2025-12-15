# Keyword `CONTINUE`

`CONTINUE` starts the next iteration of the current loop (WHILE, etc.).

Syntax:
```sql
    CONTINUE [label];
```

Example:
```sql
    WHILE @i < 10
    BEGIN
        SET @i = @i + 1;
        IF @i = 5 CONTINUE;
        PRINT @i;
    END
```

See also: [BREAK](Break), [WHILE](While), [LEAVE](Leave), [ITERATE](Iterate)