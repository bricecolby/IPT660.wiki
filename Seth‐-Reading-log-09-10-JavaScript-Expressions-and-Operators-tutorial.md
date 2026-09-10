Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators

**What I learned from the JavaScript Expressions and Operators tutorial**

The main thing I learned is that an expression is a piece of JavaScript code that produces a value. For example, 3 + 4 produces 7, while x = 7 both assigns a value to x and also evaluates to 7. Operators are the symbols that tell JavaScript what action to perform on values, such as assigning, comparing, adding, or making logical decisions

One important area was assignment operators. The basic assignment operator is =, which stores a value in a variable. JavaScript also has shorthand operators such as +=, -=, *=, and /=. For example, x += 5 means the same thing as x = x + 5. 
I also learned about comparison operators, which compare two values and return either true or false. These include operators such as >, <, >=, and <=. These comparisons are important because they allow a program to make decisions based on whether a condition is true or false. 
The tutorial explains arithmetic operators such as +, -, *, and /, as well as % for remainder, ++ for increasing a value by one, -- for decreasing a value, and ** for exponentiation. These operators allow programs to perform calculations and update numerical values. 

Another important concept was logical operators. The && operator represents AND, || represents OR, and ! represents NOT. These operators help combine or reverse conditions. For example, a program could check whether a student has completed an activity and earned a certain score before allowing the student to move forward. The tutorial also introduces ??, which can provide another value when the first value is null or undefined. 

I learned that the + operator can also be used with strings. Instead of adding numbers, it can join pieces of text together. This is called string concatenation. For example, combining "Hello " and "Seth" would produce "Hello Seth". 
Another useful concept is the conditional or ternary operator. It uses three parts: a condition, a value if the condition is true, and another value if it is false. Its basic structure is condition ? value1 : value2. I see this as a shorter way of making a simple decision within a program. 
One concept I especially want to remember is operator precedence. JavaScript does not simply calculate everything from left to right. Some operators have higher priority than others. For example, multiplication is evaluated before addition, but parentheses can be used to control the order of evaluation. 

**My main takeaway for class**
My biggest takeaway is that operators are what allow variables and values to actually do something in a program. Variables store information, but expressions and operators allow the program to calculate, compare, update, combine, and make decisions with that information.
This helped me connect programming to systems thinking. In an eLearning or robotics system, a variable might store a student's score or a sensor reading, while operators determine what happens next based on that value.

For example:
const score = 85;
const passed = score >= 70;
The variable stores the score, while the comparison operator helps the program decide whether the student has met the requirement.

**Question**

A question I still have is: What are the most important operators for beginners to master first, especially when designing interactive eLearning products?
