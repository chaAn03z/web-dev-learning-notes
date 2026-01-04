# 测试3 Function

## 一、Review

### 1、JavaScript Functions JavaScript 函数

- Functions are reusable blocks of code that perform a specific task.
  函数是执行特定任务的可重用代码块。
- Functions can be defined using the function keyword followed by a name, a list of parameters, and a block of code that performs the task.
  函数可以通过函数关键词和名称、参数列表和执行任务的代码块来定义。

```js
function addNumbers(x, y, z) {
  return x + y + z;
}

console.log(addNumbers(5, 3, 8)); // Output: 16
```

- Arguments are values passed to a function when it is called.
  **参数是调用函数时传递给该函数的值**。

- A function call is the process of executing a function in a program by specifying the function's name followed by parentheses, optionally including arguments inside the parentheses.
  **函数调用是指在程序中通过指定函数名称和括号来执行函数的过程，括号内可选择包含参数**。

- When a function finishes its execution, it will always return a value.
  **当函数完成执行时，它总是返回一个值**。

- By default, the return value of a function is undefined.
  **默认情况下，函数的返回值是未定义的**。

- The return keyword is used to specify the value to be returned from the function and ends the function execution.
  **返回关键字用于指定函数要返回的值，并结束函数的执行**。

- Default parameters allow functions to have predefined values that will be used if an argument is not provided when the function is called. This makes functions more flexible and prevents errors in cases where certain arguments might be omitted.
  **默认参数允许函数拥有预定义的值，如果调用该函数时未提供参数，这些值将被使用**。

  这使得函数更灵活，并防止某些参数可能被省略时出现错误。

```js
const calculateTotal = (amount, taxRate = 0.05) => {
  return amount + (amount * taxRate);
};

console.log(calculateTotal(100)); // Output: 105
```

- Function Expressions are functions that you assign to variables. By doing this, you can use the function in any part of your code where the variable is accessible.
  函数表达式是你分配给变量的函数。通过这样做，你可以在代码中变量可访问的任何部分使用该函数。

```js
const multiplyNumbers = function(firstNumber, secondNumber) {
  return firstNumber * secondNumber;
};

console.log(multiplyNumbers(4, 5)); // Output: 20
```

### 2、Arrow Functions 箭头功能

- Arrow functions are a more concise way to write functions in JavaScript.
  箭头函数是 JavaScript 中更简洁的函数编写方式。

```js
const calculateArea = (length, width) => {
  const area = length * width;
  return The area of the rectangle is ${area} square units.;
};

console.log(calculateArea(5, 10)); // Output: "The area of the rectangle is 50 square units."
```

- When defining an arrow function, you do not need the function keyword.
  定义箭头函数时， 不需要函数关键词。
- If you are using a single parameter, you can omit the parentheses around the parameter list.
  如果你只用一个参数，可以省略参数列表周围的括号。

```js
const cube = x => {
  return x * x * x;
};

console.log(cube(3)); // Output: 27
```

- If the function body consists of a single expression, you can omit the curly braces and the return keyword.
  如果函数主体只有一个表达式，可以省略卷括和返回关键字。

```js
const square = number => number * number;

console.log(square(5)); // Output: 25
```

### 3、Scope in Programming 编程范围

- **Global scope**: This is the outermost scope in JavaScript. Variables declared in the global scope are accessible from anywhere in the code and are called global variables.
  **全局范围** ：这是 JavaScript 中最外层的范围。在全局作用域中声明的变量可以从代码中的任意位置访问，称为全局变量。
- **Local scope**: This refers to variables declared within a function. These variables are only accessible within the function where they are declared and are called local variables.
  **局部作用域** ：指函数内声明的变量。这些变量仅在声明的函数中被访问，称为局部变量。
- **Block scope**: A block is a set of statements enclosed in curly braces {} such as in if statements, or loops.
  **块作用域** ：块是一组用大括号 {} 包裹的语句，如 if 语句或循环。
- Block scoping with let and const provides even finer control over variable accessibility, helping to prevent errors and make your code more predictable.
  用 let 和 const 进行块范围控制可以更细致地控制变量可访问性，帮助防止错误，使代码更可预测。

## 二、Test



What are function parameters? → 函数定义中列出的值（形参）

What are function arguments? → 函数被调用时传递的实际值（实参）

13.

What will the following function return?
接下来的函数会返回什么？

function exampleFunction() {
  return "Hello";
  return "World!";
};
"Hello"
"World!"
undefined
"Hello World!"
是不是选择第二个"World!"
不，选择第一个 "Hello"。

原因：
函数在执行到第一个 return "Hello"; 时就会立即结束，并返回 "Hello"，第二个 return "World!"; 不会被执行。

16.

What happens if you try to remove the curly braces for a regular function?
如果你为了正常功能尝试摘掉卷曲牙套，会发生什么？

You will get a syntax error.
你会遇到语法错误。
An alert box will display on the page with an error.
页面上会显示一个带有错误的警报框。
The program will crash and not start again.
程序会崩溃，无法重新启动。
Nothing will happen.  什么都不会发生。
选择第一个：
You will get a syntax error.（你会遇到语法错误。）

解释：
在大多数编程语言（例如 JavaScript、C、Java 等）中，函数体必须用花括号 {} 包裹起来。
如果去掉花括号，代码在解析阶段就无法通过，会直接报告语法错误，而不会执行到运行阶段。

19.

What will be the result for the following code?
接下来的代码会有什么结果？

const sum = (num1, num2) => num1 + num2
console.log(sum(0, 0) + num2);
The number 0 will be displayed in the console.
数字 0 会显示在控制台上。
An error message saying num2 is not defined.
错误提示说 num2 未定义。
An error message saying num1 is not defined.
错误提示说 num1 未定义。
undefined will be displayed in the console.
未定义会显示在控制台中。
选择第二个还是第四个
选第二个：
An error message saying num2 is not defined.（错误提示说 num2 未定义。）

解释：
函数 sum 内部可以访问 num1 和 num2，因为它们是函数的参数（作用域在函数内）。
但在 console.log(sum(0, 0) + num2); 这一行中，

sum(0, 0) 返回 0。

然后试图加上外部的变量 num2，但在全局作用域中并没有定义 num2，所以会导致 ReferenceError（num2 is not defined）。


To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  Which of the following is the correct way to declare a function in JavaScript?
  以下哪种方式是 JavaScript 中正确声明函数的方法？

  

  `def greet() {  console.log("Hello there!"); } `

  

  `func greet() {  console.log("Hello there!"); } `

  

  `function greet() {  console.log("Hello there!"); } `

  Correct! 正确！

  

  `defineFunction greet() {  console.log("Hello there!"); } `

- 2.

  What happens when you call (or execute) a function?
  调用（或执行）一个函数时会发生什么？

  Nothing will happen when you call a function.
  调用函数时不会有任何反应。

  The code inside the function will run and a value will be returned.
  函数中的代码会运行并返回一个值。

  Correct! 正确！

  A `TypeError` will be thrown and the program will crash.
  会抛出`类型错误 `，程序会崩溃。

  The code inside the function will run and `null` will always be returned.
  函数内部的代码会`运行，空`字段总是返回。

- 3.

  Which of the following is the correct way to call a function?
  以下哪种方式是调用函数的正确方式？

  

  `exampleFunction>>; `

  

  `exampleFunction(); `

  Correct! 正确！

  

  `()exampleFunction(); `

  

  `exampleFunction; `

- 4.

  What is the role of the `return` keyword?
  `return` 关键词的作用是什么？

  The `return` keyword serves no purpose in functions.
  `返回`关键字在函数中没有任何作用。

  The `return` keyword will execute the function.
  `返回`关键字将执行该函数。

  The `return` keyword will throw a type error.
  `返回`关键字会触发类型错误。

  The `return` keyword returns a value from the function.
  `返回`关键字返回函数中的一个值。

  Correct! 正确！

- 5.

  Which of the following is a valid function expression?
  以下哪一个是有效的函数表达式？

  

  `const getSum = function(x, y) {    return x + y; }; `

  Correct! 正确！

  

  `expression function getSum(x, y) {    return x + y; }; `

  

  `function = getSum(x, y) {    return x + y; }; `

  

  `getSum: function(x, y) {    return x + y; }; `

- 6.

  What are function arguments?
  什么是函数参数？

  Placeholder values used inside of the function.
  函数内部使用的占位值。

  Values that represents the absence of a value.
  表示不存在某个值的值。

  Special values that act similar to anonymous functions.
  特殊值类似于匿名函数。

  Real values passed to a function when it is called.
  函数被调用时传递给实值。

  Correct! 正确！

- 7.

  What are function parameters?
  什么是函数参数？

  Values listed inside the function definition.
  函数定义中列出的值。

  Correct! 正确！

  Values passed to a function when it is called.
  调用函数时传递给的值。

  Incorrect. 不對。

  Values that represent the intentional absence of the value.
  这些数值代表了该数值的有意缺失。

  Floating point values used inside of the function.
  函数内部使用的浮点值。

- 8.

  What will be logged to the console?
  控制台会记录哪些内容？

  ```js
  const calculateTotal = (amount, taxRate = 0.05) => {
    return amount + (amount * taxRate);
  };
  
  console.log(calculateTotal(100));
  ```

  `10`

  `1`

  `undefined`

  `105`

  Correct! 正确！

- 9.

  Which of the following is the correct syntax for an arrow function?
  以下哪一种是箭头函数的正确语法？

  

  `const sum === (num1, num2) === num1 + num2 `

  

  `const sum = (num1, num2) => num1 + num2 `

  Correct! 正确！

  

  `const sum >=> (num1, num2) => num1 + num2 `

  

  `const sum <<>> (num1, num2) => num1 + num2 `

- 10.

  What will be result for the following code?
  以下代码将会有什么结果？

  ```js
  function greet() {
    const developer = "Jessica";
    console.log("Hello there!");
  }
  
  console.log(developer);
  ```

  The string `"Hello there!"` will be logged to the console.
  字符串“`Hello there！”` 会被记录到控制台。

  You will get a reference error because `developer` is not defined globally.
  你会收到引用错误，因为`显影液`没有全局定义。

  Correct! 正确！

  The string `"Hello!"` will be logged to the console.
  字符串 `“Hello！”` 会被记录到控制台。

  Nothing will happen and the code will run normally.
  什么都不会发生，代码也会正常运行。

- 11.

  When can you omit a set of parentheses around a parameter list for an arrow function?
  什么时候可以省略箭头函数参数列表周围的括号？

  You should always omit the parentheses around a parameter list.
  参数列表周围应省略括号。

  You should only omit the parentheses when you only have one parameter.
  只有当你只有一个参数时，才应该省略括号。

  Correct! 正确！

  You should only omit the parentheses when you are working with multiple parameters.
  只有在处理多个参数时才应该省略括号。

  You are never supposed to omit the parentheses for an arrow function.
  箭头函数绝不应该省略括号。

- 12.

  When can you omit the curly braces and `return` keyword for an arrow function?
  什么时候可以省略卷括号，用`返回`关键字来实现箭头功能？

  You should never omit the curly braces and `return` keyword.
  你绝不应该省略卷括和`返回`关键词。

  When the function body has multiple lines of code.
  当函数体有多行代码时。

  When the function body consists of a single expression.
  当函数体由单一表达式组成时。

  Correct! 正确！

  You should always omit the curly braces and `return` keyword.
  你应该总是省略卷括和`返回`关键词。

- 13.

  What will the following function return?
  接下来的函数会返回什么？

  ```js
  function exampleFunction() {
    return "Hello";
    return "World!";
  };
  ```

  `"Hello"`

  Correct! 正确！

  `"World!"`

  `undefined`

  `"Hello World!"`

- 14.

  Which of the following is the correct way to use default parameters?
  以下哪种方式是默认参数的正确使用方式？

  

  `function sum(num1, num2 <<>> 12) {  return num1 + num2 } `

  

  `function sum(num1, num2 = 12) {  return num1 + num2 } `

  Correct! 正确！

  

  `function sum(num1, num2 === 12) {  return num1 + num2 } `

  

  `function sum(num1, num2 >> 12) {  return num1 + num2 } `

- 15.

  What will be the result for the following code?
  接下来的代码会有什么结果？

  ```js
  const developer = "Jessica";
  
  function greet() {
    console.log("Hello, " + developer)
  }
  
  greet();
  ```

  Nothing will display in the console.
  控制台上什么都不会显示。

  An error message will display in the console.
  控制台会显示错误信息。

  The string `"Hello, developer"` will be logged to the console.
  字符串 `“Hello， developer”` 会被记录到控制台。

  The string `"Hello, Jessica"` will be logged to the console.
  字符串“`Hello， Jessica”` 会被记录到控制台。

  Correct! 正确！

- 16.

  What happens if you try to remove the curly braces for a regular function?
  如果你为了正常功能尝试摘掉卷曲牙套，会发生什么？

  You will get a syntax error.
  你会遇到语法错误。

  Correct! 正确！

  An alert box will display on the page with an error.
  页面上会显示一个带有错误的警报框。

  The program will crash and not start again.
  程序会崩溃，无法重新启动。

  Nothing will happen. 什么都不会发生。

- 17.

  What will be the result for the following code?
  接下来的代码会有什么结果？

  ```js
  const sum = (num1, num2) => num1 + num2
  console.log(sum(0, 0) + 10);
  ```

  An error message will display in the console.
  控制台会显示错误信息。

  The number `0` will be logged to the console.
  数字 `0 会`被记录到控制台。

  The number `10` will be logged to the console.
  数字 `10` 会被记录到控制台。

  Correct! 正确！

  Nothing will be logged to the console.
  控制台上不会有任何记录。

- 18.

  What will be the output for the following code?
  接下来的代码输出会是什么？

  ```js
  const exampleFunction = (param1, param2) => param1 + param2;
  console.log(exampleFunction(3, "Something"));
  ```

  `"3Something"`

  Correct! 正确！

  `undefined`

  `null`

  `3 + "Something"`

- 19.

  What will be the result for the following code?
  接下来的代码会有什么结果？

  ```js
  const sum = (num1, num2) => num1 + num2
  console.log(sum(0, 0) + num2);
  ```

  The number `0` will be displayed in the console.
  数字 `0 会`显示在控制台上。

  An error message saying `num2` is not defined.
  错误提示说 `num2` 未定义。

  Correct! 正确！

  An error message saying `num1` is not defined.
  错误提示说 `num1` 未定义。

  `undefined` will be displayed in the console.
  `未定义`会显示在控制台中。

- 20.

  What will be the output for the following code?
  接下来的代码输出会是什么？

  ```js
  const divideTwoNumbers = (num1, num2) => num1 / num2;
  console.log(divideTwoNumbers(3, 0));
  ```

  `0`

  `Error`

  `Infinity`

  Correct! 正确！

  `null`

You have 19 out of 20 questions correct.
你20题中有19题答对了。