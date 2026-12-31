```
-- String concat
-- Postgres: 'a' || 'b'
-- MySQL:    CONCAT('a', 'b')

-- Auto-increment PK
-- Postgres: id SERIAL PRIMARY KEY
-- MySQL:    id INT AUTO_INCREMENT PRIMARY KEY

-- Upsert
-- Postgres: INSERT ... ON CONFLICT (col) DO UPDATE SET ...
-- MySQL:    INSERT ... ON DUPLICATE KEY UPDATE ...

-- Limit with offset shorthand
-- Postgres: LIMIT 10 OFFSET 20
-- MySQL:    LIMIT 20, 10   (also supports LIMIT 10 OFFSET 20)

-- Identifier quoting
-- Postgres: "column_name" (double quotes = identifiers only)
-- MySQL:    `column_name` (backticks; double quotes can be strings unless ANSI_QUOTES mode set)

-- Boolean
-- Postgres: true/false native type
-- MySQL:    TINYINT(1), no real boolean type

-- Date/time functions differ a bit (NOW() works in both, but interval syntax differs:
-- Postgres: date_col + INTERVAL '1 day'
-- MySQL:    DATE_ADD(date_col, INTERVAL 1 DAY)
```

