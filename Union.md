# Keyword `UNION`

Syntax:
```sql
    SELECT ... UNION SELECT ... [ORDER BY ...]
```

You can use `ORDER BY` clause to sort the result of the UNION.

```sql
    SELECT * FROM table1 UNION SELECT * FROM table2 ORDER BY column1
```

See also: [UNION ALL](Union All), [INTERSECT](Intersect), [EXCEPT](Except), [CORRESPONDING](Corresponding)

