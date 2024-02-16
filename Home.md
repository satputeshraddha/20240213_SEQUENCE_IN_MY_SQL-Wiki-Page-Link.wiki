****Welcome to the 20240213_SEQUENCE_IN_MY_SQL-Wiki-Page-Link wiki!

SQL sequences specifies the properties of a sequence object while creating it. 
An object bound to a user-defined schema called a sequence produces a series of numerical values in accordance with the specification used to create it. The series of numerical values can be configured to restart (cycle) when it runs out and is generated in either ascending or descending order at a predetermined interval.

** Different Features of Sequences**
1. A sequence is a database object that generates and produces integer values in sequential order.
2. It automatically generates the primary key and unique key values.
3. It may be in ascending or descending order.
4. It can be used for multiple tables.
5. Sequence numbers are stored and generated independently of tables.
6. It saves time by reducing application code.
7. It is used to generate unique integers.
8. It is used to create an auto number field.
9. Useful when you need to create a unique number to act as a primary key.
10. Oracle provides an object called a Sequence that can generate numeric values. The value generated can have maximum of 38 digits
11. Provide intervals between numbers.


Ex.
CREATE SEQUENCE sequence_1

start with 1

increment by 1

minvalue 0

maxvalue 100

cycle;


CREATE TABLE students

( 

ID number(10),

NAME char(20)

);


INSERT into students VALUES

(sequence_1.nextval,'Shubham');

INSERT into students VALUES

(sequence_1.nextval,'Aman');

output:

Id     Name

1      Shubham

2      Aman
