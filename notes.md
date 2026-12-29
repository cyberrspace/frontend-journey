const = can't reassign. let = can reassign. Only console.log prints.
### Prediction: example.js
| Line | What it does | Prints |
|---|---|---|
| 1 | creates const `city` = "Lagos" | nothing |
| 2 | creates let `count` = 1 | nothing |
| 3 | logs `city` | Lagos |
| 4 | changes count to 2 | nothing |
| 5 | logs `count` | 2 |

**Final output (exactly):**
Lagos
2 


12/15/2026
EXERCISE ONE
check the code line by line
const name = "Adewale";
let year = 2026; 
console.log("Hello, " + name);
console.log(`Next year is ${year + 1}`);
year = year + 1;
console.log(year);
name = "Ola";

Result expected;
Hello, Adewale.
Next year is 2027.
2027
What: TypeError: Assignment to constant variable.
Where: phase-0/hello.js, line 7, column 6, at name = "Ola";
Why: name was declared with const on line 1, and const variables can't be reassigned. Line 7 tries to reassign it, so JavaScript throws at runtime and stops.
Fix: on line 1 const is changed to let in order to allow variable been assigned to another value, then on line 7 the code changed to  name = "Ola"
Prevent: alway use let when you want to reassign another value to a variable. const will not allow you to reuse it. 


EXAMPLE 2 
const fruit = "mango";
let price = 500;
console.log(fruit);
price = price * 2;
console.log("Price: " + price);
let fruit2 = fruit + "es";
console.log(fruit2);
price = "free";
console.log(price);

LINE 3 WILL PRINT: mango;
LINE 5 WILL PRINT: Price: 1000;
LINE 7 WILL PRINT: mangoes;
LINE 9 WILL PRINT: free; 

The code will run without any error because on line 1 const is used for variable fruit and it is not resued in the other part of the code, also, let is assigned to variable price and it is recalled in other part of the code which is right to reassign another value to a variable own by let. 

EXAMPLE 3
const birthYear = 1995;
const currentYear = 2026;
const age = currentYear - birthYear;
console.log(`I am ${age} years old`); 

Lesson 2
DATA TYPES
1. STRING 
2. NUMBERS
3. BOOLEAN = true or false
4. BIGINT
5. UNDEFINED = no value has been given yet 
6. SYMBOLS = id
7. null = empty on purpose
8. git add will add the new file
9. git commit will stage the newly added files