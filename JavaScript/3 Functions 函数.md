# 3 Functions 函数

## 一、Function

### 1、（重点）What Is the Purpose of Functions, and How Do They Work?

Functions are reusable pieces of code that perform a specific task or calculate a value. Think of functions as a machine that takes some input, does some operations on it, and then produces an output. Here is an example of declaring a function:
**函数是可重用的代码片段，用于执行特定任务或计算一个值**。

把函数想象成一台机器，接收某个输入，对它做一些作，然后输出。以下是一个函数声明的示例：

```js
function greet() {
  console.log("Hello, Jessica!");
}
```

In this example, we have declared a function called greet. Inside that function, we have a console.log that logs the message Hello, Jessica!. If we tried to run this code, we would not see the message appear in the console. This is because we need to call the function.
在这个例子中，我们声明了一个叫做 greet 的函数。在该函数中，我们有一个 console.log 记录消息 “Hello， Jessica！”。如果我们尝试运行这个代码，控制台上不会显示该消息。这是因为我们需要调用函数。

```JS
function greet() {
  console.log("Hello, Jessica!");
}

greet(); // "Hello, Jessica!"
```

Now the message of Hello, Jessica! will be logged to the console. But what if we wanted the message to say Hello, Nick! or Hello, Anna!? We don't want to write a new function each time we greet a different user. Instead, we can create a reusable function that uses function parameters and arguments.
现在，“你好，杰西卡！” 的信息将被记录到控制台。但如果我们想让信息变成 “你好，尼克！” 或者“ 你好，安娜！” 呢？我们不想每次遇到不同的用户都写一个新函数。相反，我们可以创建一个可重复使用函数参数和参数的函数。

Parameters act as placeholders for the values that will be passed to the function when it is called. They allow functions to accept input and work with that input. Arguments are the actual values passed to the function when it is called. Here is an updated version of the greet function that uses parameters and arguments:
参数作为占位符，表示调用时将传递给函数的值。它们允许函数接受输入并与输入进行工作。参数是调用函数时传递给该函数的实际值。以下是使用参数和参数的更新版问候函数：

```JS
function greet(name) {
  console.log("Hello, " + name + "!");
}

greet("Alice"); // Hello, Alice!
greet("Nick"); // Hello, Nick!
```

The name serves as the parameter while the strings Alice and Nick serve as the arguments. Now we have a reusable function that can be used dozens of times throughout our code with different arguments.
名称作为参数，而字符串 Alice 和 Nick 作为参数。现在我们有一个可复用的函数，可以在代码中用不同参数多次使用。

When a function finishes its execution, it will always return a value. By default, the return value will be undefined. Here is an example:
**当函数完成执行时，它总是返回一个值。默认情况下，返回值将是未定义的。这里有一个例子**：

```JS
function doSomething() {
  console.log("Doing something...");
}

let result = doSomething();
console.log(result); // undefined
```

If you need your function to return a specific value, then you will need to use the return statement. Here is an example of using a return statement to return the sum of two values:
如果你需要函数返回特定值，那么你需要使用 return 语句。以下是使用返回语句返回两个值之和的示例：

```JS
function calculateSum(num1, num2) {
  return num1 + num2;
}

console.log(calculateSum(3, 4)); // 7
```

Often times you will be using the return statement, because you can use that value that was output from the function later on in your code.
**很多时候你会用 return 语句，因为你可以在代码后面用函数输出的这个值**。

So far, we've been working with named functions, but you can also create what's called an anonymous function. An anonymous function is a function without a name that can be assigned to a variable like this:
**到目前为止，我们一直在使用命名函数，但你也可以创建所谓的匿名函数**。

**匿名函数是指一个没有名称的函数，可以像这样分配给变量**：

```JS
const sum = function (num1, num2) {
  return num1 + num2;
};

console.log(sum(3, 4)); // 
```

In this example, we have a const variable called sum and we are assigning it an anonymous function that returns the sum of num1 and num2. We are then able to call sum and pass in the numbers 3 and 4 to get the result of 7.
在这个例子中，我们有一个名为 sum 的 const 变量，并为它分配了一个匿名函数，返回 num1 和 num2 的和。然后我们可以调用 sum 并输入数字 3 和 4，得到 7。

Functions support default parameters, allowing you to set default values for parameters. These default values are used if the function is called without an argument for that parameter. Here's an example:
**函数支持默认参数，允许你设置参数的默认值。如果函数被调用时没有参数，这些默认值就会被使用**。举个例子：

```JS
function greetings(name = "Guest") {
  console.log("Hello, " + name + "!");
}

greetings(); // Hello, Guest!
greetings("Anna"); // Hello, Anna!
```

In this example, if no argument is provided for name, it defaults to Guest.
在这个例子中，如果没有提供名称参数，则默认为 Guest。

In summary, functions allow you to write reusable and organized code. They can take inputs (parameters), perform actions, and return outputs.
总之，函数允许你编写可重复使用且有条理的代码。它们可以接收输入（参数）、执行作并返回输出。

### 2、（重点）Arrow Functions?

In the previous lesson, you learned how to work with functions, which are reusable pieces of code that help make your code more modular, easier to maintain, and more efficient. All previous examples used the regular function syntax, like this:
在上一课中，你学会了如何使用函数，**函数是可重复使用的代码，帮助你的代码更模块化、更易维护、更高效**。之前所有示例都使用了常规函数语法，如下：

```js
function greetings(name) {
  console.log("Hello, " + name + "!");
}
```

But another way to write functions in JavaScript is to create an arrow function expression. Here is how you can refactor the previous example to use arrow function syntax instead:
但用 JavaScript 写函数的另一种方法是创建一个箭头函数表达式。以下是你可以如何重构之前的例子，改用箭头函数语法：

```js
const greetings = (name) => {
  console.log("Hello, " + name + "!");
};
```

In this revised example, we are creating a const variable called greetings and assigning it an anonymous function. Most of the syntax will look familiar to you except for the missing function keyword and the addition of the arrow (=>) between the name parameter and the function body. If your parameter list only has one parameter in it, then you can remove the parentheses like this:
**在这个修订后的示例中，我们创建一个名为 greetings 的 const 变量，并为其分配一个匿名函数。大部分语法看起来都很熟悉，除了缺少函数关键词和名称参数与函数体之间加的箭头（=>）**。

如果你的参数列表只有一个参数，那么你可以像这样去除括号：

```js
const greetings = name => {
  console.log("Hello, " + name + "!");
};
```

If your arrow function has no parameters, then you must use the parentheses like this:
如果你的箭头函数没有参数，那么你必须使用如下括号：

```js
const greetings = () => {
  console.log("Hello");
};
```

When first learning about functions, you had to wrap the function body in curly braces. But if your function body only contains a single line of code, you can remove the curly braces like this:
**刚开始学习函数时，你必须用curly braces{}卷括号包裹功能体**。**但如果你的函数体只包含一行代码，你可以像这样去除卷括号**：

```js
const greetings = name => console.log("Hello, " + name + "!");
```

It is important to note that removing the parentheses and curly braces for regular function syntax will not work. You will get errors if you tried to do something like this:
需要注意的是，去除常规函数语法中的括号和大括号是行不通的。如果你尝试做类似的事情，会出现错误：

```js
// This will produce syntax errors 
function greetings name console.log("Hello, " + name + "!");
```

These types of one line functions only work if you are using the arrow function syntax. Another key concept is the return statement. Here is an example of using the arrow function syntax to calculate the area:
这类单行函数只有在使用箭头函数语法时才有效。另一个关键概念是 return statement。以下是使用箭头函数语法计算面积的示例：

```JS
const calculateArea = (width, height) => {
  const area = width * height;
  return area;
};

console.log(calculateArea(5, 3)); // 15
```

We are creating a variable inside the function called area and then returning that variable. But we could clean up our code a bit and return the calculation itself:
**我们在函数中创建一个叫 area 的变量，然后返回该变量。但我们可以稍微整理代码，返回计算结果**：

```JS
const calculateArea = (width, height) => {
  return width * height;
}; 

console.log(calculateArea(5, 3)); // 15
```

If you tried to remove the curly braces and place the calculation on the same line, then you would get an Uncaught SyntaxError: Unexpected token 'return' message:
如果你试图去除卷括并把计算放在同一行，你会收到一条 Uncaught SyntaxError: Unexpected token 'return' 消息：

```js
const calculateArea = (width, height) => return width * height;
```

The reason why you are getting this error, is because you need to remove the return statement. When you remove that return statement, the error will disappear and the function will still implicitly return the calculation.
**你出现这个错误的原因是你需要删除 return 语句。当你移除那个返回语句时，错误会消失，函数仍然会隐式返回计算结果**。

```js
const calculateArea = (width, height) => width * height;
```

So when should you use the arrow function syntax? Well, it depends. Many developers use it consistently in their personal projects. However, when working on a team, the choice usually depends on whether the existing codebase uses regular functions or arrow functions. In future lessons, we'll cover when to use arrow functions and when to avoid them.
那么，什么时候应该使用箭头功能语法呢？**这要看情况。许多开发者在个人项目中持续使用它。然而，在团队工作时，选择通常取决于现有代码库是否使用常规函数或箭头函数**。在未来的课程中，我们将讲解何时使用箭头函数，何时避免使用。

### 3、What Is Scope in Programming, and How Does Global, Local, and Block Scope Work?

Scope in programming refers to the visibility and accessibility of variables in different parts of your code. It determines where variables can be accessed or modified. In JavaScript, understanding scope is crucial for writing clean, efficient, and bug-free code. There are three main types of scope: global scope, local scope, and block scope.
**编程中的范围指的是代码不同部分变量的可见性和可访问性**。

**它决定变量可以在哪里被访问或修改。在 JavaScript 中，理解范围对于编写干净、高效且无错误的代码至关重要**。**作用域主要有三种类型：全局范围、局部范围和块范围**。global scope, local scope, and block scope.

Global scope is the outermost scope in a JavaScript program. Variables declared in the global scope are accessible from anywhere in your code, including within functions and blocks. These variables are often called global variables. While global variables can be convenient, they should be used sparingly as they can lead to naming conflicts and make your code harder to maintain. Here's an example of a global variable:
**全局范围是 JavaScript 程序中最外层的范围**。

**在全局作用域中声明的变量可以从代码中的任何地方访问，包括函数和模块内**。**这些变量通常被称为全局变量**。

**虽然全局变量很方便，但应谨慎使用，因为它们可能导致命名冲突，使代码更难维护**。这里有一个全局变量的例子：

```JS
let globalVar = "I'm a global variable";

function printGlobalVar() {
    console.log(globalVar);
}

printGlobalVar(); // "I'm a global variable"
```

In this example, globalVar is declared in the global scope and can be accessed inside the printGlobalVar function.
在此示例中，**globalVar 在全局作用域中声明，可以通过 printGlobalVar 函数访问**。

Local scope, on the other hand, refers to variables that are only accessible within a function. Here's an example of local scope:
**而Local scope局部作用域则指只能在函数内访问的变量**。这里是一个局部范围的例子：

```JS
function greet() {
    let message = "Hello, local scope!";
    console.log(message);
}

greet(); // "Hello, local scope!"
// console.log(message); // This will throw an error
```

In this code, message is a local variable within the greet function. It can be used inside the function, but trying to access it outside the function will result in an error.
**在该代码中，message 是问候函数中的一个局部变量。它可以在函数内部使用，但尝试在函数外访问它会导致错误**。

Block scope is a concept introduced with the let and const keywords in ES6. A block is any code section within curly braces, {}, such as in if statements, for loops, or while loops. The concept of loops will be taught in an upcoming lesson.
**块作用域Block scope是 ES6 中通过 let 和 const 关键字引入的一个概念**。

**块是指括号{} 内的任何代码段，如 if 语句、for 循环或 while 循环中。环形环的概念将在即将到来的课程中讲授**。

Variables declared with let or const inside a block are only accessible within that block. Here's an example of block scope:
**在块内声明用 let 或 const 的变量只能在该块内访问**。这里有一个区块范围的例子：

```js
if (true) {
    let blockVar = "I'm in a block";
    console.log(blockVar); // "I'm in a block"
}
console.log(blockVar); // This will throw an error
```

In this example, blockVar is only accessible within the if block. Trying to access it outside the block will result in an error. Understanding these different types of scope is essential for managing variable accessibility and avoiding unintended side effects in your code.
**在这个例子中，blockVar 只能在 if 块内访问。试图访问区块外的它会导致错误**。理解这些不同类型的作用域对于管理变量可访问性和避免代码中意外副作用至关重要。

Global variables should be used sparingly, as they can lead to naming conflicts and make your code harder to maintain. Local variables help to keep different parts of your code isolated, which is especially useful in larger programs. Block scoping with let and const provides even finer control over variable accessibility, helping to prevent errors and make your code more predictable. Mastering these basic concepts of global, local, and block scope will provide a solid foundation for understanding more advanced topics.
**全局变量应谨慎使用，因为它们可能导致命名冲突，使代码维护更难**。

**局部变量有助于将代码的不同部分隔离开来，这在大型程序中尤其有用**。

**用 let 和 const 进行块范围控制可以更细致地控制变量可访问性，帮助防止错误，使代码更可预测**。

掌握这些全局、局部和区块范围的基本概念，将为理解更高级的主题打下坚实基础。

## 二、实践

### 1、Calculator

If you look in the console, you will see the Infinity value. Infinity is a special value in JavaScript that represents a number that is greater than any other number.
如果你看控制台，你会看到无限值 。 无限是 JavaScript 中的一个特殊值，表示比任何其他数字都大的数字。

The division by zero is not a valid operation in mathematics.
除以零在数学中并不是有效的运算。

```JS
function calculateQuotient(num1, num2) {
  return num2 === 0 ? "Error: Division by zero" : num1 / num2;
}

function calculateSquare(num){
  return Math.pow(num,2);
};

let calculateSquareRoot = (num) => Math.sqrt(num);
```

#### （1）JS

```JS
function addTwoAndSeven() {
  return 2 + 7;
}

console.log(addTwoAndSeven());

function addThreeAndFour() {
  return 3 + 4;
}
//const addThreeAndFour = () => 3 + 4;
//const calculateSum = (num1,num2) =>{num1 + num2};
//let calculateProduct = (num1, num2) => num1*num2;
//console.log(calculateProduct(13,5));

console.log(addThreeAndFour());


function calculateSum(num1, num2) {
  return num1 + num2;
}

console.log(calculateSum(2, 5));
console.log(calculateSum(10, 10));
console.log(calculateSum(5, 5));

function calculateDifference(num1, num2) {
  return num1 - num2;
}

console.log(calculateDifference(22, 5));
console.log(calculateDifference(12, 1));
console.log(calculateDifference(17, 9));

function calculateProduct(num1, num2) {
  return num1 * num2;
}

console.log(calculateProduct(13, 5));


function calculateQuotient(num1, num2) {
  return num2 === 0 ? "Error: Division by zero" : num1 / num2;
}

console.log(calculateQuotient(7, 11));
console.log(calculateQuotient(3, 0));

function calculateSquare(num) {
  return num ** 2;
}

console.log(calculateSquare(2));
console.log(calculateSquare(9));

function calculateSquareRoot(num) {
  return Math.sqrt(num);
}

console.log(calculateSquareRoot(25));console.log(calculateSquareRoot(100));
```

### 2、Boolean Check Function

#### （1）JS

```JS
let booWho = (num1) => {
  return num1 === true|| num1 === false ? true : false;
}

function booWho(num1){
  if(num1 === true || num1 === false)
  {
    return true;
  } else {
    return false;
  }
}
```

### 3、（难点）Email Masker 

```JS
let str = "*"
str.repeat(n);/*repeat 方法的使用*/

let str3 = str2.replace("pattern","replacement")

(n ,email.indexOf("@") -1 )
```



#### （1）JS

```JS
let maskEmail = email =>{
  let email2;
  let str = "*";
  return email2 = email.replace(email.slice(1,email.indexOf("@")-1),str.repeat(email.indexOf("@")-2));
}
let email = "apple.pie@example.com";
console.log(maskEmail(email));

email = "freecodecamp@example.com";
console.log(maskEmail(email));

email = "info@test.dev";
console.log(maskEmail(email));

email = "user@domain.org";
console.log(maskEmail(email));

```

### 4、Loan Qualification Checker贷款资格检查

```JS
function getLoanMessage(annualIncome, creditScore) {
  return annualIncome >= minIncomeForDuplex && creditScore >= minCreditScoreForDuplex ? 
      "You qualify for a duplex, condo, and car loan." : undefined
}
```



#### （1）JS

```JS
const minIncomeForDuplex = 60000;
const minCreditScoreForDuplex = 700;

const minIncomeForCondo = 45000;
const minCreditScoreForCondo = 680;

const minIncomeForCar = 30000;
const minCreditScoreForCar = 650;

function getLoanMessage(annualIncome, creditScore) {
  if(creditScore >= minCreditScoreForDuplex && annualIncome >= minIncomeForDuplex) {
    return "You qualify for a duplex, condo, and car loan."
  } else if (annualIncome >= minIncomeForCondo && creditScore >= minCreditScoreForCondo) {
    return "You qualify for a condo and car loan."
  } else if (annualIncome >= minIncomeForCar && creditScore >= minCreditScoreForCar) {
    return "You qualify for a car loan."
  } else {
    return "You don't qualify for any loans."
  }
}

let duplexLoanMsg = getLoanMessage(85000, 850);
console.log(duplexLoanMsg);
let condoLoanMsg = getLoanMessage(65000, 690);
console.log(condoLoanMsg);
let carLoanMsg = getLoanMessage(45000, 660);
console.log(carLoanMsg);
let noLoanMsg = getLoanMessage(25000, 550);
console.log(noLoanMsg);
```

### 5、Celsius to Fahrenheit Converter摄氏度转华氏度

#### （1）JS



```JS
let convertCtoF = (celsius) => {
  //return fahrenheit = celsius * (9 / 5) + 32;/*你在 return 语句中同时进行了赋值和返回，这是不规范的。虽然能运行，但会导致：创建了一个全局变量 fahrenheit（严格模式下会报错）代码可读性差*/
  return celsius * (9 / 5) + 32;
}

let convertCtoF = (celsius) => {
  let fahrenheit = celsius * (9 / 5) + 32;
  return fahrenheit;
}
console.log(convertCtoF(0));
```

### 6、Card Counting Assistant

#### （1）JS

```JS

// 1. 声明全局变量 count 并设为 0
let count = 0;

// 2. 定义 cardCounter 函数
function cardCounter(card) {
    // 根据卡片值更新 count
    if (card >= 2 && card <= 6) {
        count++;  // 2-6: 增加1
    } else if(card >= 7 && card <= 9){

    }
    else {
        count--;  // 10, J, Q, K, A: 减少1
    }
    // 7, 8, 9: count 保持不变
    
    // 根据 count 值返回相应的字符串
    if (count > 0) {
        return count + " Bet";
    } else {
        return count + " Hold";
    }
}
```

### 7、Leap Year Calculator

#### （1）JS

```JS
let year = 2031;
function isLeapYear(year){
  return (year % 100 === 0 && year % 400 === 0) || (year % 4 === 0 && year % 100 !== 0) ? `${year} is a leap year.` : `${year} is not a leap year.`;
};
console.log(isLeapYear(year));

let year = 2000;
let result = isLeapYear(year);
function isLeapYear(year){
  return (year % 100 === 0 && year % 400 === 0) || (year % 4 === 0 && year % 100 !== 0) ? `${year} is a leap year.` : `${year} is not a leap year.`;
};
console.log(result);
```

### 8、Implement the Truncate a String Algorithm

#### （1）JS

```JS
let truncateString = (str,num) =>{
  let str2;
  if(str.length > num){
    str2 = str.slice(0 , num) + "...";
    return str2;
  } else if(str.length <= num){
    return str;
  }
}
console.log(truncateString("A-tisket a-tasket A green and yellow basket", 8));

```

### 9、Confirm the Ending Tool

#### （1）JS

```JS
let str1 = "sagasdason";
let str2 = "on";
console.log(str2.length);
console.log(str1.slice(-str2.length))

function confirmEnding(str1,str2){
  return str1.slice(-str2.length) === str2 ? true : false;
}
```

