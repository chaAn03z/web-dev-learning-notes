# 2 Booleans and Numbers

## 一、Working with Numbers and Arithmetic Operators

### 1、JavaScript 中的数字类型 Number Type是什么？可用的数字类型有哪些？

The Number type is one of the most used data types in JavaScript and other programming languages. Numbers might seem simple, but there's a lot to explore when it comes to numbers in JavaScript. So, let's take a deeper look. In JavaScript, the Number data type represents a numeric value.
数字类型是 JavaScript 及其他编程语言中最常用的数据类型之一。数字看似简单，但在 JavaScript 中涉及数字时，有很多值得探索的内容。那么，让我们更深入地看看。在 JavaScript 中， 数字数据类型表示一个数值。

Unlike many other programming languages that separate integers and floating-point numbers into different types, **JavaScript uses one unified Number type to account for numbers**. This means you can work with whole numbers, decimals, and even special numeric values all under the same Number data type umbrella.
与许多将整数和浮点数分离为不同类型的编程语言不同，**JavaScript 使用统一的数字类型来处理数字**。

**这意味着你可以在同一个数字数据类型框架下处理整数、小数甚至特殊数值**。

Here's a basic example showing you integers, floating point numbers, and negative numbers are all of type number:
这里有一个基本的例子，展示了整数、浮点数和负数都是类型数：

```JS
const wholeNumber = 50;
const decimalNumber = 4.5;
const negativeNumber = -7;

console.log(typeof wholeNumber); // number
console.log(typeof decimalNumber); // number
console.log(typeof negativeNumber); // number
```

JavaScript's Number type includes various kinds of numeric values, ranging from simple integers and floating-point numbers to special cases like Infinity and NaN, or "Not a Number". Let's break down the main types you'll encounter. 

**Integers** are whole numbers without any fractional or decimal part. They can be positive, negative, or zero. Here are some examples:
**JavaScript 的数字类型包含多种数值，从简单的整数和浮点数到特殊情况如无穷大和 NaN**，**或“非数字”**。让我们来分析一下你会遇到的主要类型。整数是没有小数或小数部分的整数。它们可以是正的、负的，或者零。以下是一些例子：

```JS
const positiveInteger = 100;
const negativeInteger = -25;
const zero = 0;

console.log(typeof positiveInteger); // number
console.log(typeof negativeInteger); // number
console.log(typeof zero); // number
```

**Floating** point numbers are numbers with decimal points. They're often referred to as just "floats" by JavaScript developers. Floats are useful when you need more precision, such as when you're dealing with measurements or currencies. Here are some examples:
**浮点数是带有小数点的数字。**JavaScript 开发者通常称它们为“float”。浮点数在需要更精确时非常有用，比如处理度量或货币时。以下是一些例子：

```JS
const floatingPointNumber = 4.5;
const anotherFloat = 89.56;
const oneMoreFloat = 16.462;

console.log(typeof floatingPointNumber); // number
console.log(typeof anotherFloat); // number
console.log(typeof oneMoreFloat); // number
```

JavaScript can represent numbers that are beyond the maximum limit with Infinity. You'll encounter this when you try to divide a number by zero or on rare occasions, exceed the upper boundary of the Number type. Here's an example:
JavaScript 可以表示超出无限最大限制的数字。**当你试图除以零，或者极少数情况下超过数字类型的上限时，你会遇到这种情况**。举个例子：

```JS
const infiniteNumber = 1 / 0;
console.log(infiniteNumber); // Infinity
console.log(typeof infiniteNumber); // number
```

Sometimes in JavaScript, some mathematical operations don't result in a valid number. For instance, if you try to perform a mathematical operation on something that isn't a number, you'll get NaN, which stands for "Not a Number":
有时在 JavaScript 中，**某些数学运算得出的数值并不有效。例如，如果你试图对非数字的事物进行数学运算，你会得到 NaN，代表“非数字”**：

```JS
const notANumber = 'hello world' / 2;
console.log(notANumber); // NaN
```

Surprisingly, the type of NaN is also Number:
令人惊讶的是，NaN 的类型也是 Number：

```JS
const notANumber = 'hello world' / 2;
console.log(typeof notANumber); // number
```

Apart from the standard decimal system (base 10), JavaScript also supports numbers in different bases such as binary, octal, and hexadecimal. Binary is a base-2 system that uses only digits 1 and 0. Octal is a base-8 system that uses only digits 0 to 7. Hexadecimal is a base-16 system that uses digits 0 to 9 and letters a to f, like you see in CSS hex colors.
除了标准的十进制系统（10 进制）外，JavaScript 还支持不同进制数字，如二进制、八进制和十六进制。二进制是一种仅使用数字 1 和 0 的进制 2 进制系统。八进制是一种只使用数字 0 到 7 的 8 进制系统。十六进制是一种十六进制系统，使用数字 0 到 9 和字母 a 到 f，就像你在 CSS 十六进制颜色中看到的那样。

### 2、JavaScript 中有哪些不同的算术运算符？ Arithmetic Operators

JavaScript provides tools to perform basic arithmetic operations on numbers, such as addition, subtraction, multiplication, and division. JavaScript also includes operators for more complex arithmetic operations, such as remainder and exponentiation.
JavaScript 提供了对数字进行基本算术运算的工具，如加法、减法、乘法和除法。JavaScript 还包括用于更复杂算术运算的运算符，如余数和指数运算。

All these tools are called arithmetic operators. Let's look at these operators in detail, how to use them and how to combine them.
所有这些工具都被称为**算术算子arithmetic operators**。让我们详细看看这些算子，如何使用它们以及如何组合它们。

The addition operator is a plus sign (+). The addition operator allows you to find the total of two or more numbers. In addition operations, the order of the numbers doesn't matter:
加法算子是一个加号（+）。加法算子允许你找到两个或更多数字的总和。此外，作顺序无关紧要：

```JS
const num1 = 10;
const num2 = 5;
const num3 = 15;

const result1 = num1 + num2;
const result2 = num2 + num1;
const result3 = num2 + num1 + num3;

console.log(result1); // 15
console.log(result2); // 15
console.log(result3); // 30
```

The subtraction operator is a minus sign (-). It allows you to find the difference between two numbers. Use the minus sign when you want to subtract a number from another number, usually a smaller one from a bigger one:
减法算子为负号（-）。它允许你找出两个数字之间的差值。当你想用另一个数字减去一个数字时，使用负号，通常是用较小的数字减去一个较小的数字：

```JS
const difference = 10 - 5;
console.log(difference); // 5
```

If a smaller number comes first, you'll get a negative result:
如果先出现较小的数字，结果会为阴性：

```JS
const difference = 5 - 10;
console.log(difference); // -5
```

You can also assign the numbers to variables and do the subtraction with the variable names:
你也可以把数字分配到变量上，然后用变量名做减法：

```JS
const num1 = 10;
const num2 = 5;
const result = num1 - num2;

console.log(result); // 5
```

In JavaScript, the multiplication operator is represented by an asterisk (*) and is used to find the product of two or more numbers. The order of the numbers you're multiplying does not matter:
在 JavaScript 中，乘法算子用星号（※）表示，用于求两个或更多数字的乘积。你乘数的顺序无关紧要：

```JS
const num1 = 10;
const num2 = 5;
const num3 = 15;

const result1 = num1 * num2;
const result2 = num2 * num1;
const result3 = num2 * num1 * num3;

console.log(result1); // 50
console.log(result2); // 50
console.log(result3); // 750
```

In JavaScript, the division operator is a slash (/), which differs from the division symbol used in traditional math (÷). You perform division operations with the division operator. The order of the numbers you're dividing matters in this case:
在 JavaScript 中，除法算子是斜杠（/），这与传统数学中使用的除法符号（÷）不同。你用除法操作员进行除法作。你划分的数字顺序在这里很重要：

```JS
const num1 = 10;
const num2 = 5;
const num3 = 15;

const result1 = num1 / num2;
const result2 = num2 / num1;
const result3 = num2 / num1 / num3;

console.log(result1); // 2
console.log(result2); // 0.5
console.log(result3); // 0.03333333333333333
```

It's important to note that if you try to divide by zero, JavaScript will return Infinity:
需要注意的是，如果你尝试除以零，JavaScript 会返回无限 ：

```JS
const result = 10 / 0; 

console.log(result); // Infinity
```

Make sure to avoid those types of calculations so you don't end up with unexpected results in your code.
一定要避免用这类计算，避免代码出现意外结果。

The remainder operator, represented by a percentage sign (%), returns the remainder of a division. The remainder in math is the leftover value after performing division:
剩余算子用百分比符号（%） 表示，返回除法的剩余部分。数学中的剩余数是除法后的剩余值：

```JS
const num1 = 10;
const num2 = 3;
const remainder = num1 % num2;

console.log(remainder); // 1
```

The exponentiation operator, represented by a double asterisk (**), raises one number to the power of another:
幂运算符用双星号（**）表示，将一个数字提升为另一个数的幂次方：

```JS
const num1 = 2;
const num2 = 3;

const exponent = num1 ** num2;
console.log(exponent); // 8
```

It's possible to mix operators in a single operation or expression:
可以在单一作或表达式中混合运算符：

```JS
const result = 10 + 5 * 2 - 8 / 4;
console.log(result); // 18
```

When you mix different operators in a single expression, the JavaScript engine follows a system called operator precedence to determine the order of operations. Operator precedence determines the order in which operations are executed in expressions. You will learn more about operator precedence in future lessons.
当你在一个表达式中混合不同的运算符时，JavaScript 引擎会遵循一个称为运算符优先顺序的系统来确定作顺序。算符优先级决定了表达式中作执行的顺序。你将在未来的课程中学到更多关于操作员优先权的知识。

### 3、当你尝试用数字和字符串进行计算时会发生什么？ Numbers and Strings

JavaScript is a language where things sometimes work in surprising, or even weird, ways. One such surprise occurs when you mix numbers and strings in calculations. The first thing you'll probably try is to add a number and a string. In JavaScript, the + operator does double duty. It handles both addition and string concatenation, which is a way to join two strings together.
**JavaScript 是一种语言，有时事情会以令人惊讶甚至奇怪的方式运作**。当你在计算中混合数字和字符串时，其中一个惊喜就会出现。你可能首先会尝试添加一个数字和字符串。在 JavaScript 中，+ 作符具有双重功能。它既能处理加法，也支持字符串连接，后者是一种将两串连接在一起的方法。

When you use + with a number and a string, JavaScript decides to treat them both as strings and joins them together. If you check the type of the result with the typeof operator, you'd see it's indeed a string:
当你用 + 和数字和字符串时，JavaScript 会把它们都当作字符串来处理并将它们连接起来。如果你用 typeof 作 符检查结果类型，你会发现它确实是一个字符串：

```JS
const result = 5 + '10';

console.log(result); // 510
console.log(typeof result); // string
```

What do you think will happen if you switch the order of 5 and '10'?
你觉得如果把 5 和 10 的顺序调换会发生什么？

```JS
const result = '10' + 5;

console.log(result); // 105
console.log(typeof result); // string
```

You can see the same thing happened. JavaScript sees a string in '10' and a number in 5, so it converts the number to a string and concatenates them. This is known as type coercion. Type coercion is when a value from one data type is converted into another.
你可以看到同样的事情也发生了。JavaScript 看到字符串是 '10'， 数字是 5，所以它会把数字转换成字符串并将它们串联起来。这被称为类型强制。类型强制是指将一个数据类型的值转换为另一个数据类型。

Things get more interesting when you try to perform other arithmetic operations like subtraction, multiplication, or division with a string and number. In these cases, JavaScript tries to convert the string into a number before doing the math – another type coercion! Here's what happens:
**当你尝试用字符串和数字进行减法、乘法或除法等算术运算时，事情会变得更有趣**。在这种情况下，**JavaScript 会尝试将字符串转换为数字再进行计算——这又是一种强制类型！事情是这样的**：

another **type coercion!**

```JS
const subtractionResult = '10' - 5;
console.log(subtractionResult); // 5
console.log(typeof subtractionResult); // number

const multiplicationResult = '10' * 2;
console.log(multiplicationResult); // 20
console.log(typeof multiplicationResult); // number

const divisionResult = '20' / 2;
console.log(divisionResult); // 10
console.log(typeof divisionResult); // number
```

In the examples above, JavaScript successfully converts the string '10' or '20' to a number and then performs the calculation. As a result, '10' - 5 yields 5, '10' * 2 gives 20, and '20' / 2 results in 10.
在上述示例中，**JavaScript 成功将字符串 “10” 或 “20” 转换为数字，然后进行计算。因此，'10' - 5 得到 5，'10' * 2 得到 20，'20' / 2 得到 10。**

But what if the string doesn't look like a number? Let's see what happens in that case:
但如果字符串看起来不像数字呢？让我们看看这种情况下会发生什么：

```JS
const subtractionResult = 'abc' - 5;
console.log(subtractionResult); // NaN
console.log(typeof subtractionResult); // number

const multiplicationResult = 'abc' * 2;
console.log(multiplicationResult); // NaN
console.log(typeof multiplicationResult); // number

const divisionResult = 'abc' / 2;
console.log(divisionResult); // NaN
console.log(typeof divisionResult); // number
```

In the examples above, the string 'abc' does not represent a valid numeric value, so JavaScript cannot convert it into a meaningful number. When such conversion fails, JavaScript returns NaN, which stands for "Not a Number". NaN is a special value of the Number type that represents an invalid or unrepresentable number.
在上述示例中，**字符串 “abc” 并不表示有效的数值，因此 JavaScript 无法将其转换为有意义的数字。当转换失败时，JavaScript 返回 NaN，代表“Not a Number”（非数字）**。NaN 是数字类型的特殊值，代表无效或无法表示的数字。

What if you perform arithmetic operations with a boolean (true or false)? Let's see what happens. JavaScript treats booleans as numbers in mathematical operations: true becomes 1, and false becomes 0.
如果你用布尔值（ 真或假 ）做算术运算会怎样？ 让我们看看会发生什么。JavaScript 在数学运算中将布尔值视为数字：true 变为 1，false 变为 0。

```JS
const result1 = true + 1;
console.log(result1); // 2
console.log(typeof result1); // number

const result2 = false + 1;
console.log(result2); // 1
console.log(typeof result2); // number

const result3 = 'Hello' + true;
console.log(result3); // "Hellotrue"
console.log(typeof result3); // string
```

In the first two examples, true + 1 resulted in 2, and false + 1 resulted in 1. In the third example, 'Hello' + true, JavaScript converted true to a string and concatenates it with 'Hello', resulting in 'Hellotrue', which is a string.
**在前两个例子中， 真+1 得到 2， 假+1 得到 1。在第三个例子“Hello” + true 中，JavaScript 将 true 转换为字符串，并将其与 “Hello” 串接，生成 “Hellotrue”，即字符串。**

For null and undefined, JavaScript treats null as 0 and undefined as NaN in mathematical operations:
对于空和未定义 ，**JavaScript 在数学运算中将空null视为 0， undefined未定义视为 NaN**：

```JS
const result1 = null + 5;
console.log(result1); // 5
console.log(typeof result1); // number

const result2 = undefined + 5;
console.log(result2); // NaN
console.log(typeof result2); // number
```

JavaScript often performs type coercion, automatically converting data types such as numbers, strings, and booleans in sometimes unexpected ways. Understanding these conversions is crucial for avoiding bugs and writing robust code in your projects.
**JavaScript 经常执行类型强制，自动以有时意想不到的方式转换数字、字符串和布尔等数据类型**。

理解这些转换对于避免漏洞并在项目中编写稳健代码至关重要。

### ※、Debug Type Coercion Errors in a Buggy App

#### （1）JS

```JS
//const firstResult = 5 + "10";
console.log(5 + 10 = ${firstResult});

//const secondResult = "Eight" - 5;
console.log(8 - 5 = ${secondResult});

//const thirdResult = true + 5;
console.log(1 + 5 = ${thirdResult});

//const fourthResult = false + 8;
console.log(0 + 8 = ${fourthResult});

//const fifthResult = "10" * 2;
console.log(10 * 2 = ${fifthResult});

//const sixthResult = null + 22;
console.log(0 + 22 = ${sixthResult});
```

## 二、Operator Behavior

### 1、操作员优先权Operator Precedence是如何运作的？

If you write an expression with several operators in JavaScript, how does JavaScript decide which one to evaluate first? This is where operator precedence comes in. Let's explore operator precedence in detail with code examples, and also what happens when operators have the same precedence.
如果你用 JavaScript 写一个包含多个运算符的表达式，JavaScript 如何决定先评估哪个？这就是操作员优先权的作用。让我们通过代码示例详细探讨算子优先级，以及当运算符具有相同优先级时会发生什么。

Operator precedence determines the order in which operations are evaluated in an expression. **Operators with higher precedence are evaluated before those with lower precedence**. Think of operator precedence like in math, where **division and multiplication** happen before **addition and subtraction**.
算符优先级决定了表达式中运算的计算顺序。优先级较高的操作员会先于优先级较低的操作员进行评估。可以把算子优先级想象成数学中的除法和乘法，先于加减法。

Without following this rule, basic equations would give you the wrong answer. JavaScript works the same way. It has its own rules for which operators come first, second, and so on. For example, take a look at the expression below:
如果不遵循这个规则，基本方程会给出错误的答案。JavaScript 的工作原理也是一样的。它有自己的规则，决定哪些操作员先行、后行，依此类推。例如，请看下面的表达式：

```JS
const result = 2 + 3 * 4;

console.log(result); // 14
```

If JavaScript evaluated this expression from left to right, you'd expect 2 + 3 = 5, then 5 * 4 = 20. But because multiplication has a higher precedence than addition, JavaScript evaluates the 3 * 4 part first, resulting in 2 + 12 = 14.
如果 JavaScript 从左到右计算这个表达式，你会预期 2 + 3 = 5，然后 5 * 4 = 20。但由于乘法优先于加法，JavaScript 首先计算 3 * 4 部分，得到 2 + 12 = 14。

Sometimes, you may want certain parts of your expression to run first, regardless of precedence rules. You can use parentheses, (), to do this. Anything inside parentheses is evaluated first, no matter what. Let's make the 2 + 3 part of the previous example evaluate first:
**有时，你可能希望表达式的某些部分先行，不管优先顺序规则如何。你可以用括号 （） 来实现这一点**。**括号内的内容无论如何都会优先评估。先让前例中的 2+3 部分求值**：

```JS
const result = (2 + 3) * 4;

console.log(result); // 20
```

In the example above, the parentheses force JavaScript to evaluate 2 + 3 first, and then multiply the result by 4. This gives you 20 instead of 14.
在上述示例中，括号强制 JavaScript 先评估 2 + 3，然后将结果乘以 4。这样你就能获得 20 点，而不是 14 点。

The division operator has more precedence than addition or subtraction too:
除法算符的优先级也高于加法或减法：

```JS
const result = 2 + 6 / 3;

console.log(result); // 4
```

If JavaScript evaluated this expression from left to right, you might expect 2 + 6 = 8, then 8 / 3 = 2.67. But since division has a higher precedence than addition, JavaScript evaluates the division first: 6 / 3 = 2, and then adds 2 + 2, giving the result 4.
如果 JavaScript 从左到右计算这个表达式，你可能会预期 2 + 6 = 8，然后 8 / 3 = 2.67。但由于除法优先级高于加法，JavaScript 先评估除法：6 / 3 = 2，然后加 2 + 2，得到 4。

So, in both multiplication and division, those operations will always take place before addition and subtraction unless you use parentheses to change the order. So what happens if the operators have the same precedence? JavaScript uses associativity to figure out the order to evaluate them.
所以，无论是乘法还是除法，这些作总是在加减之前完成，除非你用括号来改变顺序。那么如果算符的优先级相同，会发生什么？JavaScript 利用关联性来确定评估顺序。

Associativity is what tells JavaScript whether to evaluate operators from left to right or right to left. For most operators like addition and multiplication, associativity is left to right. So, JavaScript processes these from the leftmost side of the expression to the right:
**Associativity关联性是告诉 JavaScript 是从左到右还是从右到左评估运算符的依据**。

**对于大多数算符，如加法和乘法，结合性由左到右**associativity is left to right。因此，JavaScript 从表达式最左侧处理这些内容：

```JS
const result = 10 - 2 + 3;

console.log(result); // 11
```

First, 10 - 2 = 8, then 8 + 3 = 11. JavaScript moves left to right in this case. Some operators, like assignment (=), are right-to-left associative. This means the right side of the expression gets evaluated first:
首先，10 - 2 = 8，然后 8 + 3 = 11。这里 JavaScript 从左到右移动。**有些算符，如赋值（=），是右向左结合的**。这意味着表达式的右侧先被评估：

```JS
let a, b;
a = b = 5;

console.log(a); // 5
console.log(b); // 5
console.log(a + b); // 10
```

In the example above, JavaScript assigns 5 to b first, then assigns b (which is now 5) to a.
在上述示例中，JavaScript 先将 5 分配给 b，然后将 b（现在为 5）分配给 a。

The exponent operator is also right-to-left associative:
指数算子也是右到左结合的：

```JS
const result = 2 ** 3 ** 2;

console.log(result); // 512
```

First, JavaScript evaluates 3 ** 2, which equals 9, then, it evaluates 2 ** 9, which equals 512. If the exponent operator had left-to-right associativity, JavaScript would have calculated 2 ** 3 first to get 8, then 8 ** 2 to get 64. 
首先，JavaScript 评估 3 ** 2，即 9，然后，它评估 2 ** 9，即 512。如果指数算子具有从左到右的结合度，JavaScript 会先计算 2 ** 3 得到 8，然后计算 8 ** 2 得到 64。 

### 2、增减算子 Increment and Decrement Operators是如何工作的？

If you're working with numbers and need to increase or decrease a value by one, the increment and decrement operators make the job easier. Let's break it down in a simple way.
如果你在处理数字，需要将某个数值增加或减少一，增减运算符会让工作更简单。让我们用简单的方式来拆解。

The increment and decrement operators are represented by ++ and --, respectively. They both allow you to adjust the value of a variable by 1.
**递增和递减算符分别用 ++ 和 -- 表示。它们都允许你将变量的值调整 1**。

Instead of writing something like x = x + 1 or x = x - 1, you can simply use x++ to add 1, or x-- to subtract 1. It's faster, cleaner, and easier to read.
你可以不用写 x = x + 1 或 x = x - 1，而是用 x++ 加 1，或者用 x-- 减去 1。它更快、更清晰，也更容易阅读。

There's a twist to how the increment and decrement operators work: they come in two forms, prefix and postfix, with the difference being when the value gets updated. For the increment operator, prefix is ++x and postfix is x++.
增减作符的工作方式有个变化：**它们有两种形式，前缀和后缀，区别在于值更新的时间。对于递增运算符，前缀为 ++x，后缀为 x++**。

Prefix (++x) increases the value of the variable first, then returns a new value. Postfix (x++) returns the current value of the variable first, then increases it:
**前缀（++x）首先增加变量的值，然后返回一个新值。后缀（x++）先返回变量当前值，然后增加**：

```JS
let x = 5;

console.log(++x); // 6
console.log(x); // 6
```

In the code above, ++x means "increment x first, then use it". So when you log ++x, you immediately get the incremented value, which is 6.
在上述代码中，++x 意味着“先增加 x，然后使用它”。所以当你 log ++x 时，你会立刻得到递增后的值，也就是 6。

Now, let's take a look at an example using the postfix:
现在，让我们看看使用后缀的一个例子：

```JS
let y = 5;

console.log(y++); // 5
console.log(y); // 6
```

In this example, y++ means "use y first, then increment it". When you log y++, you get 5, but y becomes 6 after that line of code.
在这个例子中，y++ 的意思是“先用 y，然后递增它”。当你登录 y++ 时，你得到的是 5，但从那行代码开始后，y 变成了 6。

The decrement operator does the same thing as increment, except it decreases the value by 1. Again, there are two forms: prefix (--x) decreases the value of the variable first, then returns the new value. And postfix (x--) returns the current value first, then decreases it:
递减算符的作用与递增相同，但将数值减少 1。同样，有两种形式：前缀（--x）先降低变量值，然后返回新值。后缀（x--）先返回当前值，然后递减：

```JS
let x = 5;
console.log(--x); // 4
console.log(x); // 4

let y = 5;
console.log(y--); // 5
console.log(y); // 4
```

So, which should you use: prefix or postfix? In many cases, it doesn't matter which one you use. Both get the job done. However, if you're using the value immediately in an expression, the difference becomes important. Let's take a look at this example:
那么，你应该用前缀还是后缀？很多情况下，用哪种其实无所谓。两者都能完成任务。然而，如果你在表达式中立即使用该值，差值就变得重要。让我们来看这个例子：

```JS
let a = 5;
let b = ++a;
console.log(b); // 6 (a was incremented before assignment)

let c = 5;
let d = c++;
console.log(d); // 5 (c was incremented after assignment)
```

So, if you need the updated value right away, use prefix. If you want the current value first and you don’t care about the increment until later, go with postfix.
**所以，如果你需要立即更新的值，可以使用前缀。如果你想先看到当前值，且不在意增量，建议用后缀**。

### 3、JavaScript 中的复合赋值运算符Compound Assignment Operators是什么，它们是如何工作的？

In JavaScript, all arithmetic operators have a compound assignment form. Compound assignment operators allow you to perform a mathematical operation and reassign the result back to the variable in one line of code. Instead of writing something like this:
在 JavaScript 中，所有算术算子都有复合赋值形式。**复合赋值算子允许你进行数学作，并在一行代码内将结果重新分配回变量**。与其写这样的内容：

```JS
let num = 5;
num = num + 2;

console.log(num); // 7
```

You can write something like this:
你可以这样写：

```JS
let num = 5;
num += 2;

console.log(num); // 7
```

Notice how num += 2 combines both the addition and assignment steps into one. This saves time and reduces clutter in your code. Let's dive deeper into the most common compound assignment operators in JavaScript.
注意 num += 2 将加法和赋值步骤合并为一个。这能节省时间，减少代码中的杂乱。让我们深入探讨 JavaScript 中最常见的复合赋值运算符。

As you've already seen, the += operator lets you add a value to an existing variable. It is known as the addition assignment operator. The addition assignment operator takes the current value of the variable, adds the specified number to it, and then assigns the result back to the variable:
正如你已经看到的，**+= 算符可以让你给现有变量添加一个值。它被称为加法赋值算子**addition assignment operator。**加法赋值算符取变量当前值，将指定数字相加，然后将结果重新赋值到变量**：

```JS
let total = 10;
total += 5;

console.log(total); // 15
```

As you might guess, there's a subtraction assignment operator denoted by -=. The subtraction assignment operator subtracts the specified value from the current value of the variable and assigns the new value back to the variable:
正如你可能猜到的，有一个**减法赋值算子subtraction assignment operator**，记作 -=。减法赋值算子从当前变量值中减去指定值，并将新值重新赋值给变量：

```JS
let score = 20;
score -= 7;

console.log(score); // 13
```

If you didn't use the subtraction assignment, you'd have done something like this:
如果你没有使用减法作业，你会做出类似这样的作：

```JS
let score = 20;
score = score - 7;

console.log(score); // 13
```

The multiplication assignment operator is represented by *=. It multiplies the current value of the variable by the specified number and reassigns it back to the variable:
**multiplication assignment operator乘法赋值算符表示为 *=**。它将当前变量值乘以指定数值，然后将其重新分配到该变量：

```JS
let points = 5;
points *= 3;

console.log(points); // 15
```

Lastly, there's a division assignment operator denoted by /=. Just like others before it, it lets you divide the current value of a variable by a number you specify, then assign the result back to the variable:
最后，还有一个除法赋值算子，记作 /=。和之前的其他方法一样，它允许你将变量当前值除以你指定的数字，然后将结果重新分配给该变量：

```JS
let balance = 100;
balance /= 4;

console.log(balance); // 25
```

Remember there's a compound assignment operator for every operator in JavaScript. So, apart from the four already mentioned, we also have:
记住，JavaScript 中每个运算符都有复合赋值算符。所以，除了前面提到的四个，我们还有：

- Remainder assignment operator (%=), which divides a variable by the specified number and assigns the remainder to the variable.
  剩余赋值算子（%=），将变量除以指定数值，并将剩余部分赋予该变量。
- Exponent assignment operator (**=), which raises a variable to the power of the specified number and reassigns the result to the variable.
  指数赋值算子（**=），将变量提升到指定数的幂次，并将结果重新分配到该变量。
- Bitwise AND assignment operator (&=), which performs a bitwise AND operation with the specified number and reassigns the result to the variable.
  比特与赋值算子（&=），它 对指定数字执行逐位与运算，并将结果重新分配到变量上。
- Bitwise OR assignment operator (|=), which performs a bitwise OR operation with the specified number and reassigns the result to the variable.
  按位或赋值算子（|=），对指定数字执行位位或运算，并将结果重新分配到变量。

### ※、Debug Increment and Decrement Operator Errors in a Buggy App

#### （1）JS

```JS
let counter = 10;
console.log(Counter is currently ${counter});

let updatedCounter = ++counter;
console.log(Counter is now ${updatedCounter});

let score = 8;
console.log(Score is currently ${score});

let finalScore = score++;
console.log(Score is still ${finalScore});

let coins = 3;
console.log(Coins is currently ${coins});

let updatedCoins = --coins;
console.log(Coins is now ${updatedCoins});

let health = 7;
console.log(Health is currently ${health});

let newHealth = health--;
console.log(Health is still ${newHealth});
```

## 三、Comparison and Boolean Operators

### 1、什么是布尔值，它们如何与等号和不等号算子配合？

In an earlier lesson, you were first introduced to the concept of booleans, but in this lesson, we will dive deeper into how booleans work and how the equality and inequality operators work.
在之前的课程中，你首次接触到了布尔的概念，但在本课中，我们将深入探讨布尔的工作原理以及等号和不等式算子的工作原理。

Booleans are a data type with only true and false values. They're useful because they allow you to do something based on some conditions. Booleans are essential when you want to evaluate whether something should happen or not, like deciding if someone can access a certain feature in your app. Here is an example of setting the value true to a variable called isOldEnoughToDrive:
**布尔是一种只有真值和假值的数据类型。它们有用，因为它们允许你根据某些条件做某件事。 当你想评估某件事是否应该发生时，比如决定某人是否能访问你应用中的某个功能，布尔值是必不可少的**。这里是一个将值设置为名为 isOldEnoughToDrive 的变量为真的示例：

```JS
let isOldEnoughToDrive = true;

console.log(isOldEnoughToDrive); // true
```

You can use this variable inside a conditional like this:
你可以在条件句中使用这个变量，比如这样：

```JS
let isOldEnoughToDrive = true;

if (isOldEnoughToDrive) {
 console.log("You're old enough to drive"); // You're old enough to drive
} else {
 console.log("Sorry, you are not old enough to drive");
}
```

A conditional helps you make decisions in your code based on a condition. This example uses what is called an if/else statement.
条件句帮助你根据某个条件在代码中做出决策。这个例子使用了所谓的 if/else 语句。

To compare two values, you can use either the equality or strict equality operator. The result of the comparison will be a boolean of either true or false. Here is an example of using the equality operator to compare a string and a number. The equality operator is represented by a double equals sign (==).
**要比较两个值，可以使用相等号或严格等号算子**。

**比较结果将得到一个真或假的布尔值**。**这里是一个使用等式算子比较字符串和数字的例子。等号算子用一个双等号表示（==）**。

```JS
console.log(5 == "5"); // true
```

In this example, JavaScript converts the string "5" into the number 5 and then checks if they are equal. Since both values are now the same, the result is true. The equality operator uses type coercion before checking if each value is equal.
在这个例子中，JavaScript 将字符串 “5” 转换为数字 5，然后检查它们是否相等。由于两个值现在相同，结果成立。等号算子在检查每个值是否相等之前，先使用类型强制。

This differs from the strict equality operator, which does not perform type coercion. The strict equality operator will check if the types are the same and if the values are the same. Here is an example using the strict equality operator to compare a number and string. This operator is represented by a triple equals sign (===).
**这与严格等号算子不同，严格等号算子不执行类型强制**。

**严格等式算符会检查类型是否相同以及值是否相同。这里有一个使用严格等号算子比较数字和字符串的例子。**

**该算符用三重等号表示（===）**。

The following comparison will be false, because a string data type is not the same as a number data type. If you need to check if something is not equal to another value, then you can use the inequality or strict inequality operators. Here is an example of using the inequality operator (!=) to compare a number with a string.
以下比较为假 ，**因为字符串数据类型与数字数据类型不同。如果你需要检查某值是否等于另一个值，可以使用不等式算子或严格不等式算子**。**这里是一个使用不等式算子（！=）比较数字与字符串的例子**。

```JS
console.log(5 != "5"); // false
```

In this example, the result would be false because the inequality operator first converts the string value to a number and then compares the values. Since the values would be the same it will return false. If you tried to use the strict inequality operator, then you would get a different result. The strict inequality operator is represented by an exclamation mark followed by two equal signs (!==).
**在这个例子中，结果为假 ，因为不等式算子先将字符串值转换为数值，然后比较这些值。由于值相同，它会返回 false。如果你尝试使用严格不等式算子，结果会不同**。**严格不等式算子用感叹号和两个相等号表示（！==）**。

```JS
console.log(5 !== "5"); // true
```

The result would be true because the strict inequality operator does not perform any type coercion. Since the number 5 is not equal to the string "5", then the result is true.
**结果成立是因为严格不等式算符不执行任何类型的强制。由于数字 5 不等于字符串 “5”，那么结果为真** 。

It is considered best practice to use strict inequality and equality operators whenever possible, as they do not perform type coercion. Most of the time in professional projects, you will see codebases that usually prefer these two operators over the inequality and equality operators.
**尽可能采用严格不等式和等式算子被认为是最佳实践，因为它们不执行类型强制**。

在专业项目中，你会看到代码库通常偏好这两个算子，而不是不等式和等式算符。

### 2、什么是比较算子Comparison Operators，它们是如何工作的？

Comparison operators allow you to compare two values and return a true or false result. You can then use the result to make a decision or control the flow of your program. You use comparisons in if statements, loops, and many other situations where you need to make decisions based on certain conditions. Let's dive into the most common comparison operators and see how they work.
**比较算子允许你比较两个值并返回真或假的结果。然后你可以利用结果做出决策或控制程序的流程。你在 if 语句、循环以及许多需要基于特定条件 做出决策的情境中使用比较。让我们深入探讨最常见的比较算子，看看它们是如何工作的**。

The greater than operator, represented by a right-angle bracket (>), checks if the value on the left is greater than the one on the right:
大于算符（用直角括号>）表示，检查左侧的值是否大于右侧：

```JS
let a = 6;
let b = 9;

console.log(a > b); // false
console.log(b > a); // true
```

The greater than or equal operator, represented by a right-angle bracket and the equals sign (>=), checks if the value on the left is either greater than or equal to the one on the right:
大于等算符，用直角括号和等号表示（>=），检查左侧的值是否大于或等于右侧的：

```JS
let a = 6;
let b = 9;
let c = 6;

console.log(a >= b); // false
console.log(b >= a); // true
console.log(a >= c); // true
```

The lesser than operator, represented by a left-angle bracket (<) works similarly to >, but in reverse. It checks if the value on the left is smaller than the one on the right:
小于算符，用左角括号表示（<），其工作原理类似于 >，但方向相反。它检查左侧的值是否小于右侧的：

```JS
let a = 6;
let b = 9;

console.log(a < b); // true
console.log(b < a); // false
```

The less than or equal operator, represented by a left-angle bracket and the equals sign (<=) checks if the value on the left is smaller than or equal to the one on the right:
小于等算符，用左角括号表示，符号为等号（<=），用来检查左侧的值是否小于或等于右侧的值：

```JS
let a = 6;
let b = 9;
let c = 6;

console.log(a <= b); // true
console.log(b <= a); // false
console.log(a <= c); // true
```

### ※、Logic Checker App

A truthy value is a value that evaluates to true in a boolean context. Examples of truthy values are:
真值是指在布尔语境下被评估为真值的值。真理值的例子有：

Non-empty strings  **非空字符串**
Non-zero numbers  **非零数**
The boolean true
**布尔真值**
And other values you'll meet later on.
**以及你以后会遇到的其他值。**

You can use the Boolean() function to check the truthiness of a value. For example, Boolean("Hello World!") will return true because "Hello World!" is truthy.
你可以使用布尔（） 函数来检查某个值的真值性。例如，Boolean（“Hello World！”） 会返回 true，因为 “Hello World！” 是 truey。

#### （1）JS

```JS
const hasDeveloperJob = true;

if (hasDeveloperJob) {
  console.log("Timmy is employed as a developer.");
}

const isTimmyAGamer = false;

if (isTimmyAGamer) {
  console.log("Timmy loves to play World of Warcraft.");
}
const timmyAge = 8;
if (timmyAge >= 16) {
  console.log("Timmy is old enough to drive.");
} else {
  console.log("Timmy is not old enough to drive.");
}
```

## 四、（难点）Unary and Bitwise Operators

### 1、What Are Unary Operators一元算子, and How Do They Work?

Unary operators act on a single operand to perform operations like type conversion, value manipulation, or checking certain conditions. Let's look at some common unary operators and how they work.
**一元算符作用于单个作数，执行类型转换、值作或检查某些条件等作**。

让我们看看一些常见的一元算子及其工作原理。

The unary plus operator converts its operand into a number. If the operand is already a number, it remains unchanged.
一元加算符将其作数转换为数字。

如果作数已经是一个数字，则保持不变。

```JS
const str = '42';
const strToNum = +str;

console.log(strToNum); // 42
console.log(typeof str); // string
console.log(typeof strToNum); // number
```

Unary plus is handy when you want to make sure you're working with a numeric value. As you might guess, there's a unary negation operator. It negates the value of the operand. It works similarly to the unary plus, except it flips the sign.
**当你想确保用的是数值时，一进制加号很有用**。**正如你可能猜到的，有一个一元否定算子**。**它抵消了作数的价值**。**它的运作方式类似于一进制加号，只是它反转了符号**。

```JS
const str = '42';
const strToNegativeNum = -str;

console.log(strToNegativeNum); // -42
console.log(typeof str); // string
console.log(typeof strToNegativeNum); // number
```

The logical NOT operator, represented by an exclamation mark (!), is another unary operator. It flips the boolean value of its operand. So, if the operand is true, it becomes false, and if it's false, it becomes true. 
**逻辑非作符（ 用感叹号！表示）是另一种一元算符。它会翻转作数的布尔值**。**所以，如果作数为真 ，它变为假 ;如果作数为假 ，则变为真** 。 

```JS
let isOnline = true;
console.log(!isOnline); // false

let isOffline = false;
console.log(!isOffline); // true
```

The bitwise NOT operator is a less commonly used unary operator. Represented by a tilde, ~, it inverts the binary representation of a number. Computers store numbers in binary format (1s and 0s). The ~ operator flips every bit, meaning it changes all 1s to 0s and all 0s to 1s. You will learn more about binary and bits in a future lesson.
按位的 NOT 算符是较少使用的一元算符。**它用波浪号~ 表示，是数字的二进制表示**。

计算机以二进制格式（1 和 0）存储数字。

**~ 算符会翻转每一位，意味着它将所有 1 变为 0，所有 0 变为 1**。

将在未来的课程中学到更多关于二进制和比特的内容。

```JS
const num = 5; // The binary for 5 is 00000101

console.log(~num); // -6
```

In this example, 5 became -6 because by applying the ~ operator to 5, you get - (5 + 1), which equals -6 due to two's complement representation. Two's complement is a way computers represent negative numbers in binary. You probably won't use the bitwise NOT often unless you're working with low-level programming tasks like manipulating bits directly.
**在这个例子中，5 变成 -6，因为将 ~ 算符应用到 5，得到 -（5 + 1）， 由于二的补数表示，这等于 -6。二补数是计算机用二进制表示负数的一种方式**。**除非你处理像直接作比特这样的低级编程任务，否则你大概不会经常用到位对应**。

The void keyword is a unary operator that evaluates an expression and returns undefined.
空关键字是一个一元算子，**用于评估表达式并返回未定义** 。

```JS
const result = void (2 + 2);

console.log(result); // undefined
```

void is also commonly used in hyperlinks to prevent navigation:
Void 也常用于超链接中，以防止导航：

```js
<a href="javascript:void(0);">Click Me</a>
```

Finally, there is the typeof operator which you learned about in previous lessons. This returns the type of its operand as a string.
最后，是你之前课程中学过的操作员类型 typeof。**这会返回其作数的类型**，**作为字符串**。

```JS
const value = 'Hello world';

console.log(typeof value); // string
```

### 2、What Are Bitwise Operators比特运算子, and How Do They Work?

Bitwise operators in JavaScript are special operators that work on the binary representations of numbers. To understand bitwise operators, we first need to grasp the concept of bits and binary numbers. In computing, a bit is the most basic unit of information. It can have only two values: 0 or 1. Binary is a number system that uses only these two digits to represent all numbers.
JavaScript 中的**位作符Bitwise operators是处理数字二进制表示的特殊运算符**。

要理解逐位算子Bitwise operators，首先需要掌握比特和二进制数的概念。

在计算机领域，比特是最基本的信息单位。它只能有两个值：0 或 1。二进制是一种仅用这两个数字来表示所有数字的数字系统。

For example, the binary representation of the decimal number 10 is 1010. In this system, each digit represents a power of 2, starting from the rightmost digit and increasing as we move left.
例如，十进制数字 10 的二进制表示是 1010。在这个系统中，每个数字代表 2 的幂次方，从最右边的数字开始，随着向左移动逐渐增加。

<img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20260102014649290.png" alt="image-20260102014649290" style="zoom:50%;" />

In the table above, the first row shows the binary number 1010, the second row shows the power of 2 represented by each binary position, and the third row shows the result of each multiplication. If you add all the values in the third row, they total 10.
在上表中，第一行显示二进制数 1010，第二行表示每个二进制位置表示的 2 的幂次方，第三行显示每次乘法的结果。如果把第三行的所有值加起来，总共是 10。

Now, let's dive into bitwise operators. These operators perform operations on the binary representations of numbers. JavaScript provides several bitwise operators, including AND (&), OR (|), XOR (^), NOT (~), left shift (<<), and right shift (>>).
现在，让我们深入探讨比特运算符。这些算符对数字的二进制表示进行作。JavaScript 提供了若干按位的运算符，包括 AND（&）、OR（|）、XOR （^）、NOT （~）、左移位（<<）和右移位（>>）。

The bitwise AND (&) operator returns a 1 in each bit position for which the corresponding bits of both operands are 1. Here's an example:
位对应的 AND （&） 运算符在每个位位置返回 1，且两个作数对应的位均为 1。举个例子：

```JS
let a = 5;  // Binary: 101
let b = 3;  // Binary: 011
console.log(a & b);  // 1 (Binary: 001)
```

In this example, we perform a bitwise AND operation on 5 (101 in binary) and 3 (011 in binary). The result is 1 (001 in binary) because only the rightmost bit is 1 in both numbers.
在这个例子中，我们对 5（二进制中是 101）和 3（二进制中是 011）执行一个位与运算。结果是 1（二进制为 001），因为只有最右边的位在两个数字中都是 1。

The bitwise OR (|) operator returns a 1 in each bit position for which the corresponding bits of either or both operands are 1. For example:
按位的 OR （|） 运算符在每个位位置返回一个 1，且其中一个或两个作数的对应位数均为 1。例如：

```JS
let a = 5;  // Binary: 101
let b = 3;  // Binary: 011
console.log(a | b);  // 7 (Binary: 111)
```

Here, the result is 7 (111 in binary) because at least one of the bits is 1 in each position.
这里的结果是 7（二进制为 111），因为每个位置至少有一个比特是 1。

The bitwise XOR (^) operator returns a 1 in each bit position for which the corresponding bits of either, but not both, operands are 1. For instance:
按位异或（^）算符在每个位位置返回一个 1，使得对应的作数位位均为 1，但不包括两个。例如：

```JS
let a = 5;  // Binary: 101
let b = 3;  // Binary: 011
console.log(a ^ b);  // 6 (Binary: 110)
```

The result is 6 (110 in binary) because the first and second bits from the right are different in the two numbers.
结果是 6（二进制为 110），因为右边的第一个和第二个位在两个数字中不同。

The bitwise NOT (~) operator inverts all the bits of its operand. For example:
逐比特的 NOT （~） 算符会反转其作数的所有位。例如：

```JS
let a = 5;  // Binary: 101
console.log(~a);  // -6
```

This might seem surprising, but it's because of how negative numbers are represented in binary using two's complement.
！！！！**这可能让人惊讶，但这是因为负数在二进制中用二的补数来表示**。！！！！！！

The left shift (<<) operator shifts all bits to the left by a specified number of positions. For example:
左移（<<）算子将所有位向左移动指定位置。例如：

```JS
let a = 5;  // Binary: 101
console.log(a << 1);  // 10 (Binary: 1010)
```

Here, all bits are shifted one position to the left, effectively multiplying the number by 2.
这里，所有比特向左移动一个位置，实际上将数字乘以 2。

The right shift (>>) operator shifts all bits to the right. For example:
右移（>>）算子将所有位移向右移。例如：

```JS
let a = 5;  // Binary: 101
console.log(a >> 1);  // 2 (Binary: 10)
```

Here, all bits are shifted one position to the right, effectively dividing the number by 2 and rounding down.
**这里，所有位元向右移动一个位置，有效地将数字除以 2 并向下取整**。

Bitwise operators are often used in low-level programming and cryptography. While they may not be as commonly used in everyday JavaScript programming, understanding them can be beneficial for certain specialized tasks and can deepen your understanding of how computers work at a fundamental level.
**比特运算符常用于低层编程和密码学**。

**虽然它们在日常 JavaScript 编程中可能不常见，但理解它们对某些专业任务很有帮助，也能加深你对计算机工作原理的理解**。

## 五、Conditional Logic and Math Methods条件逻辑和数学方法

### 1、什么是条件语句，if/else if/else 语句是如何工作的？

Conditional statements let you make decisions in your JavaScript code. They allow your program to flow in a particular way based on certain conditions. Let's take a look at how if, else if, else, and the ternary operator work to let you control the flow of your code.
条件语句让你在 JavaScript 代码中做出决策。它们允许你的程序根据特定条件以特定方式进行。**让我们看看 if、else if、else 和三进制算符如何工作，让你能够控制代码的流畅**。

An if statement takes a condition and runs a block of code if that condition is truthy. Truthy values are any values that result in true when evaluated in a Boolean context like an if statement. Here are examples of truthy values:
**如果条件是 true，if 语句会处理一个条件并运行一段代码**。

**Truthy 值是指在布尔语境中（如 if 语句）中值时，结果为真的任何值**。以下是真理价值观的例子：

- non-empty strings, for example, hello
  非空字符串，例如，Hello

- any number other than 0 and -0, for example, 4, -5, and others
  除了 0 和 -0 以外的任何数，例如 4、-5 等

- arrays 

  数组

- objects 

  对象

- the boolean true

On the other hand, falsy values are values that evaluate to false in a boolean context. JavaScript has few falsy values, which makes them easy to remember. Here are a few falsy values:
另一方面，假值是指在布尔上下文中被判定为假的值。**JavaScript 几乎没有虚假值，这使得它们易于记忆。以下是一些虚假的数值**：

- boolean false 
- 0 (zero) 
- "" (empty string)
- null
- undefined
- NaN (Not a Number)

Now, that we have a basic understanding of truthy and falsy values, let's see how it works with if statements. In this first example, we are using a couple of if statements to check against truthy and falsy values:
现在，**我们对真值和假值有了基本的理解，接下来看看它如何处理 if 语句**。

在这个第一个例子中，我们使用几个 if 语句来对照真值和假值：

```JS
if (null) {
  console.log("This will not run.");
}

if ("freeCodeCamp") {
  console.log("This will run.");
}
```

Since null is a falsy value, the message inside the block will never be logged to the console. But for the second if statement, the string freeCodeCamp is a truthy value, and will be considered true in this boolean context of the if statement. As a result, the message This will run. will be logged to the console.
由于空值null是虚假值，块内的消息永远不会被记录到控制台。但对于第二个 if 语句， 字符串 freeCodeCamp 是一个真值，在 if 语句的布尔语境下将被视为真 。因此，“ 此将运行 ”的消息将被记录到控制台。

Let's take a look at a few more examples on how if statements work with different comparison operators. Here is an example of using an if statement to check if the user is eligible to vote:
让我们再看看一些例子，说明 if 语句如何与不同的比较算符一起工作。以下是使用 if 语句检查用户是否有投票资格的示例：

```JS
const age = 22;

if (age >= 18) {
 console.log("You're eligible to vote"); // You're eligible to vote
}
```

In this example, since age is currently 22, this means the condition will evaluate to true because 22 is greater than or equal to 18. So the message You're eligible to vote will be logged to the console. If we change the example so age is now 15, then the condition will evaluate to false and the message will not be logged to the console:
在这个例子中，由于年龄目前是 22 岁，这意味着该条件会被评估为真 ，因为 22 大于或等于 18。所以 “您有资格投票 ”的消息会被记录到控制台上。如果我们把示例改为年龄为 15，那么条件将被评估为 false，消息不会被记录到控制台：

```JS
const age = 15;

if (age >= 18) {
 console.log("You're eligible to vote"); // Code not running because age is less than 18
}
```

When a condition is false, then you can use an else clause:
当条件为假时，可以使用 else 子句：

```JS
const age = 15;

if (age >= 18) {
 console.log("You're eligible to vote");
} else {
 console.log("You're not eligible to vote"); // You're not eligible to vote
}
```

In this example, 15 is not greater than or equal to 18, so the condition would be false. The code inside the else block will run in this case.
在这个例子中，15 不大于或等于 18，因此该条件为假 。在这种情况下，else 块内的代码将运行。

If you want to check multiple conditions, you can use an else if block. This allows your program to choose between more than two paths.
**如果你想检查多个条件，可以用else if代码块**。这允许你的项目在多条路径之间做选择。

```JS
const score = 87;

if (score >= 90) {
 console.log('You got an A'); 
} else if (score >= 80) {
 console.log('You got a B'); // You got a B
} else if (score >= 70) {
 console.log('You got a C');
} else {
 console.log('You failed! You need to study more!');
}
```

Since the score is currently 87, then the message of You got a B would be logged to the console.
由于分数目前是 87 分，那么“ 你得了 B”的提示会被记录到控制台。

The ternary operator is a compact way to write simple if/else statements. It has three parts: a condition, a result if the condition is true, and a result if it is false. Here's the basic syntax:
三元算子是一种简洁的方法，可以写出简单的 if/else 语句。 它有三部分：条件、条件为真时的结果，以及假的结果。以下是基本语法：

```js
condition ? expressionIfTrue : expressionIfFalse;
```

Here's an example dealing with weather temperatures in Celsius:
这里有一个关于天气温度（摄氏度）的例子：

#### ①example 三元算子 temperature > 25 ? 'sunny' : 'cool';

```JS
const temperature = 30;
const weather = temperature > 25 ? 'sunny' : 'cool';

console.log(`It's a ${weather} day!`);
```

If temperature is greater than 25, the code above logs It's a sunny day!. If temperature is ever less than 25, it logs It's a cool day!.
如果气温超过 25 度，上面的代码会记录 “今天是个晴天！”。如果气温低于 25 度，它会记录 “天气凉爽”！

So, which should you use between an if statement and a ternary? Use a ternary while dealing with a single condition or single expressions, or when you want a compact syntax for simple logic. Use if/else statements when you're dealing with complex conditions and multiple statements, as things become unreadable if you nest ternaries. 
那么，在 if 语句和三元语句之间，你应该用哪一个？处理单一条件或单表达式时，或者你想要简洁语法以实现简单逻辑时，可以使用三进制。当你处理复杂条件和多条语句时，使用 if/else 语句，因为如果你套装 ternales，信息会变得难以读取。 

### 2、(要求掌握)什么是二进制逻辑算子 Binary Logical Operators，它们是如何工作的？

Binary logical operators help you evaluate two expressions and return a result based on their truthiness. Let's look at the three most common binary logical operators: logical AND, logical OR, and the nullish coalescing operator.
**二元逻辑算子帮助你评估两个表达式，并根据它们的真实性返回结果**。

让我们来看**三种最常见的二进制逻辑算子：逻辑与、逻辑或和空聚合算子**。

The logical AND operator is represented by a double ampersand (&&). It checks if both operands are true and returns a result. If both operands are truthy, it returns the second value, that is, the one on the right:
**逻辑的 AND 算符用双&符号（&&）表示。它检查两个作数是否为真并返回结果。**

**如果两个作数都是真值，则返回第二个值，即右侧的值**：

```JS
const result = true && 'hello';

console.log(result); // hello
```

In the example above, the text hello is logged to the console because both operands are true. If either operand is falsy, it returns the falsy value:
在上述示例中 ，文本 hello 被记录到控制台，因为两个作数都是真 。如果任一作数是假构数，则返回假值：

```JS
const result = 0 && 3;

console.log(result); // 0
```

Since 0 is a falsy value, the number 0 is logged to the console. And if both operands are falsy, it returns the first falsy value:
由于 0 是虚假值，数字 0 会被记录在控制台上。如果两个作数都是虚构值，则返回第一个虚假值：

```js
const result = false && 0;

console.log(result); // false
```

Since false is a falsy value, then false is logged to the console. The logical AND operator is useful when you want to check multiple conditions and ensure that all are true before proceeding. Here is an example:
由于 false 是虚假值，那么 false 会被记录到控制台。逻辑与符在需要检查多个条件并确保它们都为真后再进行时非常有用。这里有一个例子：

```js
if (2 < 3 && 3 < 4) {
 console.log('The if block runs'); 
} else {
 console.log('The else block runs');
} 
```

In the condition, since 2 is less than 3 AND 3 is less than 4, then the sentence The if block runs will be logged to the console.
在条件下，由于 2 小于 3，且 3 小于 4，那么句子“ The if block runs ”将被记录到控制台。

The logical OR operator checks if at least one of the operands is truthy. If the first operand is truthy, it returns that value:
**逻辑或logical OR运算符检查至少一个作数是否为真值**。如果第一个作数是真值，则返回该值：

```js
const result = 'This is truthy' || false;

console.log(result); // This is truthy
```

If the first operand is falsy but the second is truthy, the second value will be logged to the console:
**如果第一个作数是假的，但第二个是真实的，第二个值会被记录到控制台**：

```js
const result = 0 || 'This is truthy';

console.log(result); // This is truthy
```

It is common to use the logical OR operator in if/else statements like this:
在 if/else 语句中，逻辑 OR 运符通常会如是：

```js
let userInput;//undefined

if (userInput || 'Guest') {
 console.log('A user is present');
} else {
 console.log('No user detected');
}
```

Since we didn't assign a value to the userInput variable, it is currently undefined. The condition in the if statement checks if either the userInput variable or the string Guest are truthy. Since the string Guest is true in a boolean context like this, the string A user is present will be logged to the console.
由于我们没有为 userInput 变量分配值，目前它是未定义的。if 语句中的条件检查 userInput 变量或字符串 Guest 是否为 truthy。由于字符串 Guest 在这样的布尔上下文中为真，字符串 A 用户存在会被记录到控制台。

The nullish coalescing operator is more sophisticated than logical OR and logical AND. Represented by a double question mark (??), it helps in scenarios where you want to return a value only if the first one is null or undefined. Here is an example of working with the nullish coalescing operator:
**虚聚合算子 nullish coalescing operator比逻辑或和逻辑和更复杂**。它用双问号（？？）表示，在只想返回第一个值为空或未定义的情况下非常有用。以下是使用零聚算符的示例：

```JS
const result = null ?? 'default';

console.log(result); // default
```

Since null is a nullish value, the string default would be logged to the console. The nullish coalescing operator is incredibly useful in situations where null or undefined are the only values that should trigger a fallback or default value. Here is an example of dealing with a user's preference settings:
**由于 null 是一个空值， 字符串默认值会被记录到控制台。虚聚算符在只有空值或未定义值触发退回或默认值的情况下非常有用**。**以下是处理用户偏好设置的一个示例**：

```JS
const userSettings = {
 theme: null,
 volume: 0,
 notifications: false,
};

let theme = userSettings.theme ?? 'light';
console.log(theme); // light
```

In the example above, we have an object called userSettings that contains theme, volume and notifications properties. We are accessing the theme using dot notation like userSettings.theme. You will learn more about how to work with objects in a future lesson. Since the user's theme is currently set to null, then the string light will be logged to the console.
在上面的例子中，我们有一个叫 userTSettings 的对象，包含主题 、 音量和通知属性。我们使用像 userSettings.theme 这样的点符号来访问主题 。你将在未来的课程中学到更多如何与物体互动。由于用户的主题目前设置为空 ，那么字符串light会被记录到控制台。

### 3、JavaScript 中的 math 对象是什么？有哪些常见的方法？

When diving into JavaScript, you'll quickly discover that performing mathematical operations is a common task. While basic arithmetic operators can handle simple calculations, JavaScript offers a built-in Math object to tackle more complex math challenges.
深入学习 JavaScript 时，你会很快发现执行数学运算是一项常见的任务。

虽然基础算术算符可以处理简单计算，JavaScript 提供了内置的数学对象来应对更复杂的数学挑战。

This handy tool provides a variety of methods that make it easier to perform advanced calculations and manipulate numbers. Let's explore these methods and see how they can simplify your coding experience.
这个方便的工具提供了多种方法，使得进行高级计算和数字作变得更方便。

让我们一起探讨这些方法，看看它们如何简化你的编程体验。

The Math.random() method generates a random floating-point number between 0 (inclusive) and 1 (exclusive). This means the possible output can be 0, but it will never actually reach 1. Here is an example working with the Math.random() method:
Math.random（） 方法生成一个介于 0（含）到 1（独占）之间的随机浮点数。

**这意味着可能的输出可能是 0，但实际上永远不会达到 1**。

这里是一个使用 Math.random（） 方法的示例：

```JS
const randomNum = Math.random();

console.log(randomNum);
// any number between 0 and 1 – 0 inclusive and 1 exclusive
```

Math.min() and Math.max() both take a set of numbers and return the minimum and maximum value, respectively. Here is an example of working both of those methods:
Math.min（） 和 Math.max（） 都取一组数字，分别返回最小值和最大值。这里有一个同时使用这两种方法的示例：

```JS
const smallest = Math.min(1, 5, 3, 9);
console.log(smallest); // 1

const largest = Math.max(1, 5, 3, 9);
console.log(largest); // 9
```

The first console.log() will log the number 1, since 1 is the smallest in that list of numbers. And the second console.log() will log the number 9, since 9 is the largest numbers in that list.
第一个 console.log（） 将记录数字 1，因为 1 是该数字列表中最小的。第二个 console.log（） 会记录数字 9，因为 9 是该列表中最大的数字。

If you wanted to round numbers up or down to the nearest whole integer, you could use the Math.ceil() and Math.floor() methods. Here is an example of working with Math.ceil():
**如果你想将数字向上或向下取整到最接近的整数，可以使用 Math.ceil（） 和 Math.floor（） 方法**。

这里是一个使用 Math.ceil（） 的示例：

```JS
console.log(Math.ceil(4.3)); // 5
```

Math.ceil() will round 4.3 up to the nearest whole integer, which is 5 in this case. Now, let's take a look at rounding a number down:
Math.ceil（） 会将 4.3 四舍五入到最接近的整数，这里是 5。现在，让我们看看如何向下取整一个数字：

```JS
console.log(Math.floor(4.7)); // 4
```

Math.floor() will round 4.7 down to the nearest whole integer, which is 4 in this case. Math.round() is the hybrid of Math.ceil() and Math.floor(). It rounds a number to its nearest integer, taking the decimal point into account:
Math.floor（） 将将 4.7 向下取整，即此例中的整数 4。Math.round（） 是 Math.ceil（） 和 Math.floor（） 的混合体。它将数字四舍五入到最近的整数，考虑了小数点：

```JS
console.log(Math.round(2.3)); // 2
console.log(Math.round(4.5)); // 5
console.log(Math.round(4.8)); // 5
```

So, if the decimal point is less than 5, the number is rounded down. And if the decimal point is 5 or greater, the number is rounded up. A practical application of Math.floor() and Math.random() is to generate a random number between two whole numbers. Here's the syntax for that:
所以，如果小数点小于 5，数字会向下取整。如果小数点在 5 或更大，数字会向上取整。Math.floor（） 和 Math.random（） 的一个实际应用是生成两个整数之间的随机数。这是它的语法：

```JS
const max = 10;
const min = 5;
const randomNum = Math.floor(Math.random() * (max - min + 1)) + min;
console.log(randomNum);
```

Generating a random number between 20 and 1 would look like this:
生成一个介于 20 到 1 之间的随机数如下：

```JS
const randomNumBtw1And20 = Math.floor(Math.random() * 20) + 1;
console.log(randomNumBtw1And20);
```

Another helpful Math method would be the Math.trunc() method. Math.trunc() removes the decimal part of a number, returning only the integer portion, without rounding:
另一个有用的数学方法是 **Math.trunc（） 方法。Math.trunc（） 去除数字的十进制部分**，只返回整数部分，而不四舍五入：

```JS
console.log(Math.trunc(2.9)); // 2
console.log(Math.trunc(9.1)); // 9
```

2
console.log(Math.trunc(2.9)); // 2
console.log(Math.trunc(9.1)); // 9
2
9

If you need to get the **square root** or **cube root** of a number, you can use the Math.sqrt() and Math.cbrt() methods, respectively:
如果你需要获得数字的平方根或立方根，可以分别使用 Math.sqrt（） 和 Math.cbrt（） 方法：

```JS
console.log(Math.sqrt(81)); // 9
console.log(Math.cbrt(27)); // 3
```

The first log statement, will log 9 because the square root of 81 is 9, while the second log statement will log 3 because the cube root of 27 is 3. If you need to get the absolute value of a number, you can use the Math.abs() method:
**第一个对数语句会 log 9，因为 81 的平方根是 9;第二个 log 语句会 log 3，因为 27 的立方根是 3**。

**如果你需要得到某个数字的绝对值，可以使用 Math.abs（） 方法**：

```JS
console.log(Math.abs(-5)); // 5
console.log(Math.abs(5)); // 5
```

Math.abs() returns the absolute value of a number, turning negatives into positives. The last method we will look at will be the Math.pow() method:
**Math.abs（） 返回数字的绝对值，将负数转换为正数**。

我们最后要讲的方法是 Math.pow（） 方法：

```JS
console.log(Math.pow(2, 3)); // 8
console.log(Math.pow(8, 2)); // 64
```

Math.pow() takes two numbers and raise the first to the power of the second. There are many more methods that belong to the Math object, that you can explore on your own. However, these are just a few of the more commonly used ones found in JavaScript codebases.
Math.pow（） 取两个数字，将第一个升为第二个幂。还有许多属于数学对象的方法，你可以自行探索。不过，这些只是 JavaScript 代码库中较常用的部分。

### ※、Mathbot

#### （1）JS

```JS
const botName = "MathBot";
const greeting = `Hi there! My name is ${botName} and I am here to teach you about the Math object!`;

console.log(greeting);

console.log("The Math.random() method returns a pseudo random number greater than or equal to 0 and less than 1.");

const randomNum = Math.random();
console.log(randomNum);

console.log("Now, generate a random number between two values.");

const min = 1;
const max = 100;

const randomNum2 = Math.random() * (max - min) + min;
console.log(randomNum2);

console.log("The Math.floor() method rounds the value down to the nearest whole integer.");

const numRoundedDown = Math.floor(6.7);
console.log(numRoundedDown);

console.log("Now, generate a random integer between two values.");

const randomInt = Math.floor(Math.random() * (max - min) + min);
console.log(randomInt);

console.log("The Math.ceil() method rounds the value up to the nearest whole integer.");

const numRoundedUp = Math.ceil(3.2);
console.log(numRoundedUp);

console.log(
  "The Math.round() method rounds the value to the nearest whole integer."
);

const numRounded = Math.round(2.7);
console.log(numRounded);
const numRounded2 = Math.round(11.2);
console.log(numRounded2);

console.log("The Math.max() and Math.min() methods are used to get the maximum and minimum number from a range.");

const maxNum = Math.max(3, 125, 55, 24);
console.log(maxNum);
const minNum = Math.min(6, 90, 14, 90, 2);
console.log(minNum);

console.log("It was fun learning about the different Math methods with you!");
```

### ※、Fortune Teller

#### （1）JS

```JS
const fortune1 = "Your cat will look very cuddly today.";
const fortune2 = "The weather will be nice tomorrow.";
const fortune3 = "Be cautious of your new neighbors.";
const fortune4 = "You will find a new hobby soon.";
const fortune5 = "It would be wise to avoid the color red today.";

let rdn = Math.random();
let randomNumber = Math.floor(rdn*5 + 1);
console.log(randomNumber);
let selectedFortune;

if(randomNumber = 1){
  selectedFortune = fortune1;
} else if(randomNumber = 2){
  selectedFortune = fortune2;
} else if(randomNumber = 3){
  selectedFortune = fortune3;
} else if(randomNumber = 4){
  selectedFortune = fortune4;
} else if(randomNumber = 5){
  selectedFortune = fortune5;
}

console.log(selectedFortune);


```

### 