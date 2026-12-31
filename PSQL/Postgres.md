
```postgresql
CREATE DATABASE dbname;
```

# Connect to database

```
\c dbname
```

```postgresql
psql -h hostname(localhost) -p 5432 -U username 
```


## Create tables

```sql
CREATE TABLE table_name (
    Column name + data type + constraints if any
)
```

```sql
CREATE TABLE person (
    id int,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    gender VARCHAR(6),
    date_of_birth TIMESTAMP,
)
```

Multiline commands are allowed:

```
test=# CREATE TABLE person (
test(#   id INT,
test(#   first_name VARCHAR(50),
test(#   last_name VARCHAR(50),
test(#   gender VARCHAR(7),
test(#   date_of_birth DATE );
CREATE TABLE
```


**`\d`** -> Lists all tables, views, sequences, and materialized views in the current schema (by default, `public`):

```
test=# \d
         List of relations
 Schema |  Name  | Type  |   Owner    
--------+--------+-------+------------
 public | person | table | amigoscode
(1 row)
```


**`\d table_name`**: Shows the schema definition for that specific table: its columns, data types, collation, nullability, default values, indexes, and constraints:

```

test=# \d person
                           Table "public.person"
    Column     |          Type          | Collation | Nullable | Default 
---------------+------------------------+-----------+----------+---------
 id            | integer                |           |          | 
 first_name    | character varying(50)  |           |          | 
 last_name     | character varying(50)  |           |          | 
 gender        | character varying(7)   |           |          | 
 date_of_birth | date                   |           |          | 

test=# 
```


Modified `person` table:
```sql
CREATE TABLE person (
    id BIGSERIAL NOT NULL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    gender VARCHAR(5) NOT NULL,
    date_of_birth DATE NOT NULL,
)
```
`BIGSERIAL` increments itself. It starts from `1`.


```
test=# \d
             List of relations
 Schema |     Name      |   Type   |   Owner    
--------+---------------+----------+------------
 public | person        | table    | amigoscode
 public | person_id_seq | sequence | amigoscode
(2 rows)
```

whats `person_id_seq`? - Its due to bigserial, its not a table, its a sequence


## How to insert into your table

![Pasted image 20260604214131](../assets/Pasted%20image%2020260604214131.png)

```sql
INSERT INTO person (first_name,last_name, gender, date_of_birth) VALUES ('Anne', 'Smith', 'FEMALE', DATE '1988-01-09');
```

Add another: 
```sql
INSERT INTO person (
    first_name,
    last_name,
    gender,
    date_of_birth,
    email)
VALUES ('Jake', 'Jones', 'MALE', DATE '1990-01-10', 'jake@gmail.com');
```

![Pasted image 20260604214222](../assets/Pasted%20image%2020260604214222.png)


Run from file:

![Pasted image 20260604224405](../assets/Pasted%20image%2020260604224405.png)


## Select tuples

```
test=# SELECT * FROM person;

 id | first_name | last_name | gender | date_of_birth |     email      
----+------------+-----------+--------+---------------+----------------
  1 | Anne       | Smith     | FEMALE | 1988-01-09    | 
  2 | Jake       | Jones     | MALE   | 1990-12-31    | jake@gmail.com
(2 rows)

```

```
test=# SELECT first_name, last_name FROM person;
 first_name | last_name 
------------+-----------
 Anne       | Smith
 Jake       | Jones
(2 rows)
```


#### Using `ORDER BY`

```
SELECT * FROM person ORDER BY country_of_birth;
SELECT * FROM person ORDER BY country_of_birth ASC;
SELECT * FROM person ORDER BY country_of_birth DESC;
SELECT * FROM person ORDER BY id DESC;
SELECT * FROM person ORDER BY id;
SELECT * FROM person ORDER BY ;
```

**`ORDER BY`**
`ORDER BY` sorts the result set of a query based on one or more columns (or expressions).

* **Default direction:** Ascending (`ASC`). Writing `ORDER BY id` is equivalent to `ORDER BY id ASC`.
* **Descending:** Use `DESC` to reverse the sort order (highest to lowest, Z to A, newest to oldest).
* **Multiple columns:** You can pass a comma-separated list (e.g., `ORDER BY country_of_birth ASC, id DESC`) to break ties using subsequent columns.
* **`NULL` placement:** In PostgreSQL, `NULL` values sort last by default in `ASC` order and first in `DESC` order. You can override this with `NULLS FIRST` or `NULLS LAST`.

 ![Pasted image 20260604224756](../assets/Pasted%20image%2020260604224756.png)
 
 (id decreasing)


#### Using `DISTINCT`

Get distinct rows:

```sql
SELECT DISTINCT country_of_birth FROM person ORDER BY country_of_birth;
```


![Pasted image 20260604225013](../assets/Pasted%20image%2020260604225013.png)


#### Using `WHERE`

```sql
SELECT * FROM person WHERE gender = 'Female'
```

![Pasted image 20260604230310](../assets/Pasted%20image%2020260604230310.png)

Other examples:

```sql
SELECT * FROM person WHERE gender = 'Female';
SELECT * FROM person WHERE gender = 'Male';

SELECT * FROM person WHERE gender = 'Male' AND country_of_birth = 'Poland';
SELECT * FROM person WHERE country_of_birth = 'Poland' OR country_of_birth = 'China';
SELECT * FROM person WHERE NOT gender = 'Male';

-- Combining AND, OR, and parentheses for precedence (AND binds tighter than OR)
SELECT * FROM person WHERE gender = 'Male' AND (country_of_birth = 'Poland' OR country_of_birth = 'China');

-- IN: Shorthand for multiple OR conditions on the same column
SELECT * FROM person WHERE country_of_birth IN ('Poland', 'China', 'Brazil');

-- Inequality (<> or !=)
SELECT * FROM person WHERE gender <> 'Female';
```


![Pasted image 20260604230538](../assets/Pasted%20image%2020260604230538.png)

t means true

![Pasted image 20260604230651](../assets/Pasted%20image%2020260604230651.png)

<> means !=


- Use `LIMIT`:

`LIMIT 10` means first 10 rows

![Pasted image 20260604230824](../assets/Pasted%20image%2020260604230824.png)

- `OFFSET`:

`OFFSET 5` starts taking from 6

![Pasted image 20260604230922](../assets/Pasted%20image%2020260604230922.png)


- `FETCH:`

`FETCH` works same as `LIMIT`, infact you should use this

![Pasted image 20260604231059](../assets/Pasted%20image%2020260604231059.png)


- `BETWEEN`:

```sql
SELECT * FROM person
WHERE date_of_birth
BETWEEN DATE '2000-01-01' AND '2015-01-01';
```

- `LIKE`:

```sql
SELECT * FROM person;
SELECT * FROM person;
SELECT * FROM person WHERE email LIKE '%.com';
```

![Pasted image 20260605153642](../assets/Pasted%20image%2020260605153642.png)

`%` - any number of chars
`_` - single char


- `ILIKE`:

ILIKE ignores case



#### Using `GROUP BY`

```sql
SELECT country_of_birth FROM person GROUP BY country_of_birth;
```

![Pasted image 20260605154054](../assets/Pasted%20image%2020260605154054.png)

(doesnt work lol)


```sql
SELECT country_of_birth, COUNT(*) FROM person GROUP BY country_of_birth;
```

![Pasted image 20260605154159](../assets/Pasted%20image%2020260605154159.png)

![Pasted image 20260605154220](../assets/Pasted%20image%2020260605154220.png)
![Pasted image 20260605154231](../assets/Pasted%20image%2020260605154231.png)


![Pasted image 20260605154500](../assets/Pasted%20image%2020260605154500.png)
Having should come after groupby

![Pasted image 20260605154516](../assets/Pasted%20image%2020260605154516.png)

![Pasted image 20260605154552](../assets/Pasted%20image%2020260605154552.png)
You can use <=, >=, < 

Aggregrates

![Pasted image 20260605154950](../assets/Pasted%20image%2020260605154950.png)

![Pasted image 20260605155023](../assets/Pasted%20image%2020260605155023.png)


![Pasted image 20260605155702](../assets/Pasted%20image%2020260605155702.png)
![Pasted image 20260605155716](../assets/Pasted%20image%2020260605155716.png)

Adding `GROUP BY make, model` completely changes how `MIN(price)` behaves. Instead of finding the minimum price for the **whole table**, SQL finds the minimum price for **each unique combination of make and model**.

SQL syntax forces you to write `SELECT` first, but the database actually executes `GROUP BY` _before_ it calculates `MIN(price)`.

### Step 1: `FROM car`

The database grabs the raw car dataset.

### Step 2: `GROUP BY make, model`

Instead of one big list, SQL sorts the cars into "buckets" based on **both** the manufacturer and the car model.

|Make|Model|Price|
|---|---|---|
|**Toyota**|**Corolla**|$22,000|
|**Toyota**|**Corolla**|$19,500|
|_Toyota_|_Camry_|$26,000|
|_Toyota_|_Camry_|$28,500|
|**Ford**|**Mustang**|$35,000|
|**Ford**|**Mustang**|$42,000|

Behind the scenes, SQL groups them into 3 distinct buckets:

1. **[Toyota, Corolla]** bucket (contains 2 cars)
    
2. **[Toyota, Camry]** bucket (contains 2 cars)
    
3. **[Ford, Mustang]** bucket (contains 2 cars)
    

### Step 3: `SELECT make, model, MIN(price)`

Now, SQL looks inside **each individual bucket** one by one. It looks at the prices inside that specific bucket, picks the lowest one (`MIN`), and outputs exactly **one row per bucket**.

- From the **[Toyota, Corolla]** bucket, the lowest price is **$19,500**.
    
- From the **[Toyota, Camry]** bucket, the lowest price is **$26,000**.
    
- From the **[Ford, Mustang]** bucket, the lowest price is **$35,000**.


![Pasted image 20260605160134](../assets/Pasted%20image%2020260605160134.png)
![Pasted image 20260605160157](../assets/Pasted%20image%2020260605160157.png)

## Arithmetic operations

![Pasted image 20260605160334](../assets/Pasted%20image%2020260605160334.png)

![Pasted image 20260605160556](../assets/Pasted%20image%2020260605160556.png)
(get 10% discounted price column)
![Pasted image 20260605160627](../assets/Pasted%20image%2020260605160627.png)

![Pasted image 20260605160723](../assets/Pasted%20image%2020260605160723.png)
![Pasted image 20260605160739](../assets/Pasted%20image%2020260605160739.png)

Notice that the col names are 'round'

![Pasted image 20260605161056](../assets/Pasted%20image%2020260605161056.png)

![Pasted image 20260605161124](../assets/Pasted%20image%2020260605161124.png)


How to handle nulls
![Pasted image 20260605161236](../assets/Pasted%20image%2020260605161236.png)

tries the first one, skip if null
tries 2nd, skip if null,
if not null then it takes that value

![Pasted image 20260605161341](../assets/Pasted%20image%2020260605161341.png)

Notice that some emails are empty

![Pasted image 20260605161439](../assets/Pasted%20image%2020260605161439.png)

![Pasted image 20260605161427](../assets/Pasted%20image%2020260605161427.png)


NULLIF

![Pasted image 20260605161705](../assets/Pasted%20image%2020260605161705.png)

if 1st arg == 2nd arg -> null
else 1st arg

How to handle div by 0:
![Pasted image 20260605161835](../assets/Pasted%20image%2020260605161835.png)


![Pasted image 20260605162003](../assets/Pasted%20image%2020260605162003.png)

(provide alt values)

## Dates

![Pasted image 20260605162045](../assets/Pasted%20image%2020260605162045.png)

![Pasted image 20260605162108](../assets/Pasted%20image%2020260605162108.png)
convert to date by casting (::)

![Pasted image 20260605162129](../assets/Pasted%20image%2020260605162129.png)

### Adding and subtracting dates

![Pasted image 20260605162325](../assets/Pasted%20image%2020260605162325.png)
![Pasted image 20260605162542](../assets/Pasted%20image%2020260605162542.png)

All these return Timestamp

![Pasted image 20260605162621](../assets/Pasted%20image%2020260605162621.png)

Cast is to Date again

### Extract things

![Pasted image 20260605162713](../assets/Pasted%20image%2020260605162713.png)



## Age()

![Pasted image 20260605162839](../assets/Pasted%20image%2020260605162839.png)

![Pasted image 20260605162849](../assets/Pasted%20image%2020260605162849.png)




## Primary keys

![Pasted image 20260605163135](../assets/Pasted%20image%2020260605163135.png)

![Pasted image 20260605163304](../assets/Pasted%20image%2020260605163304.png)

Entering a tuple with same primary key is not allowed 

You can drop the pkey constraint

![Pasted image 20260605163437](../assets/Pasted%20image%2020260605163437.png)

![Pasted image 20260605163505](../assets/Pasted%20image%2020260605163505.png)
Now it works (bad)

### How to add primary Key?

![Pasted image 20260605163843](../assets/Pasted%20image%2020260605163843.png)

You see that (id) is passed (single element array). We may also require multiple cols

### How to add unique constraint?

Unique constraint means all entries are distinct

![Pasted image 20260605164219](../assets/Pasted%20image%2020260605164219.png)

unique_email_address is the name of the constraint 

![Pasted image 20260605164255](../assets/Pasted%20image%2020260605164255.png)

![Pasted image 20260605164450](../assets/Pasted%20image%2020260605164450.png)
(Drop the constraint because why not)

#### Method2 to add a unique constraint
![Pasted image 20260605164602](../assets/Pasted%20image%2020260605164602.png)
Now psql will decide the name

![Pasted image 20260605164624](../assets/Pasted%20image%2020260605164624.png)

See?


## Check constraint

Maybe you're a fucking transphobe and you don't want to allow genders other than Male and Female. How would u do that?

![Pasted image 20260605165040](../assets/Pasted%20image%2020260605165040.png)

Check() takes in a condition to check

![Pasted image 20260605165143](../assets/Pasted%20image%2020260605165143.png)

No faggots allowed in our database. 


## How to delete tuples?

![Pasted image 20260605165717](../assets/Pasted%20image%2020260605165717.png)
 You should basically want to delete using the PK

DON'T FUCKING DO THIS:
![Pasted image 20260605165845](../assets/Pasted%20image%2020260605165845.png)
All your data gone


## Update Columns

![Pasted image 20260607022110](../assets/Pasted%20image%2020260607022110.png)

What it do- makes the whole column have the same email. Don't do this dumbo.

![Pasted image 20260607022159](../assets/Pasted%20image%2020260607022159.png)
![Pasted image 20260607022209](../assets/Pasted%20image%2020260607022209.png)

![Pasted image 20260607022312](../assets/Pasted%20image%2020260607022312.png)


## On conflict Do nothing

![Pasted image 20260607022536](../assets/Pasted%20image%2020260607022536.png)

There should be a unique/exclusion constraint on the column you give as input

## Do something (upsert- update + insert)

![Pasted image 20260607022935](../assets/Pasted%20image%2020260607022935.png)

email- refers to email in table
EXCLUDED.email- refers to email in INSERT statement

![Pasted image 20260607023041](../assets/Pasted%20image%2020260607023041.png)

![Pasted image 20260607023155](../assets/Pasted%20image%2020260607023155.png)
(Update multiple)


## Foreign keys

![Pasted image 20260607023358](../assets/Pasted%20image%2020260607023358.png)

FK- column that refers the PK of another column

## Adding relationships

![Pasted image 20260607024212](../assets/Pasted%20image%2020260607024212.png)

How to add FK ^^^

UNIQUE(car_id) adds unique constraint on car_id

## How to update FK columns?

![Pasted image 20260607030420](../assets/Pasted%20image%2020260607030420.png)


Can I insert car_ids which don't exist? - Fuck No
![Pasted image 20260607030534](../assets/Pasted%20image%2020260607030534.png)



## Inner Joins

![Pasted image 20260607030707](../assets/Pasted%20image%2020260607030707.png)

we want to combine tables A and B

![Pasted image 20260607030735](../assets/Pasted%20image%2020260607030735.png)

![Pasted image 20260607030857](../assets/Pasted%20image%2020260607030857.png)

ON takes in a column which will be used for the join. 
Here we join using the FK, person.car_id = car.id

![Pasted image 20260607031047](../assets/Pasted%20image%2020260607031047.png)

You can see id, make, model, price from Car has been added

![Pasted image 20260607031159](../assets/Pasted%20image%2020260607031159.png)

Adriana doesn't have a car (broke bitch), so she's not added

![Pasted image 20260607031311](../assets/Pasted%20image%2020260607031311.png)
(select only cols u want and join)

![Pasted image 20260607031344](../assets/Pasted%20image%2020260607031344.png)
(same shit)

## Left joins

![Pasted image 20260607031436](../assets/Pasted%20image%2020260607031436.png)

Full A but common from B

![Pasted image 20260607031649](../assets/Pasted%20image%2020260607031649.png)

Adriana is here even tho she doesn't have a car. So all tuples from A are taken, but only tuples from B which are referred by some tuple in A are taken.

Get all people who don't have a Car:

![Pasted image 20260607031924](../assets/Pasted%20image%2020260607031924.png)


## Deleting records with FKs

![Pasted image 20260607032155](../assets/Pasted%20image%2020260607032155.png)

You just can't delete a referenced tuple.

Solution: Delete referencing (dependent) tuple first, then do the indepenedent one
OR make car_id of the entry NULL

![Pasted image 20260607032449](../assets/Pasted%20image%2020260607032449.png)

You can also use cascade (prolly don't tho)

## Export to csv

![Pasted image 20260607032717](../assets/Pasted%20image%2020260607032717.png)


## Serial and sequences

![Pasted image 20260607032821](../assets/Pasted%20image%2020260607032821.png)

the id cols are managed by a sequence, while having types bigint

![Pasted image 20260607033037](../assets/Pasted%20image%2020260607033037.png)

![Pasted image 20260607033752](../assets/Pasted%20image%2020260607033752.png)

As it is incremented, John gets the incremented id

How to restart:

![Pasted image 20260607033905](../assets/Pasted%20image%2020260607033905.png)

Restart with value 10. next value is 11


## Extensions

### UUID (Universally unique identifier)

![Pasted image 20260607034156](../assets/Pasted%20image%2020260607034156.png)
Install it

![Pasted image 20260607034250](../assets/Pasted%20image%2020260607034250.png)

### UUID as PK

![Pasted image 20260607034511](../assets/Pasted%20image%2020260607034511.png)

**Note- while inserting we have to specify the uuid to generate it.

![Pasted image 20260607034643](../assets/Pasted%20image%2020260607034643.png)


![Pasted image 20260607034814](../assets/Pasted%20image%2020260607034814.png)


**Trick**

![Pasted image 20260607035009](../assets/Pasted%20image%2020260607035009.png)

We can use this statement to join if the foreign key and primary key have same name


~~And we're done!~~

Now go code!!


### More stuff

![Pasted image 20260624130636](../assets/Pasted%20image%2020260624130636.png)

