# 测试1JavaScript Variables and Data Types Review

## 一、Review

### 1、Working with HTML, CSS, and JavaScript 使用 HTML、CSS 和 JavaScript

While HTML and CSS provide website structure, JavaScript brings interactivity to websites by enabling complex functionality, such as handling user input, animating elements, and even building full web applications.
虽然 HTML 和 CSS 提供网站结构，JavaScript 则通过实现复杂功能，如处理用户输入、动画元素，甚至构建完整网页应用，为网站带来了交互性。

### 2、Data Types in JavaScript JavaScript 中的数据类型

Data types help the program understand the kind of data it's working with, whether it's a number, text, or something else.
数据类型帮助程序理解它所处理的数据类型，无论是数字、文本还是其他内容。

- **Number**: A number represents both integers and floating-point values. Examples of integers include 7, 19, and 90.
  **数字** ：数字表示整数和浮点数值。整数的例子包括 7、19 和 90。
- **Floating point**: A floating point number is a number with a decimal point. Examples include 3.14, 0.5, and 0.0001.
  **浮点**数：浮点数是指带有小数点的数字。例如 3.14、0.5 和 0.0001。
- **String**: A string is a sequence of characters, or text, enclosed in quotes. "I like coding" and 'JavaScript is fun' are examples of strings.
  **字符串** ：字符串是一串字符或文本，被引号包围。“我喜欢编程” 和 “JavaScript 很有趣” 是字符串的例子。
- **Boolean**: A boolean represents one of two possible values: true or false. You can use a boolean to represent a condition, such as isLoggedIn = true.
  **布尔值** ：布尔值代表两种可能的值之一： 真或假 。你可以用布尔值表示条件，比如 isLoggedIn = true。
- **Undefined and Null**: An undefined value is a variable that has been declared but not assigned a value. A null value is an empty value, or a variable that has intentionally been assigned a value of null.
  **未定义且空：** 未定义值是指已声明但未赋予值的变量。 空值是指空值，或被有意赋予空值的变量。
- **Object**: An object is a collection of key-value pairs. The key is the property name, and the value is the property value.
  **对象** ：对象是一组键值对。键是属性名称，值是属性值。

Here, the pet object has three properties or keys: name, age, and type. The values are Fluffy, 3, and dog, respectively.
这里， 宠物对象有三个属性或键： 名称 、 年龄和类型 。这些数值分别是 Fluffy、3 和 dog。

```js
let pet = {
  name: "Fluffy",
  age: 3,
  type: "dog"
};
```

- **Symbol**: The Symbol data type is a unique and immutable value that may be used as an identifier for object properties.
  **符号** ：符号数据类型是唯一且不可变的值，可用作对象属性的标识符。

In this example below, two symbols are created with the same description, but they are not equal.
在下面的例子中，两个符号以相同的描述创建，但它们并不相等。

```js
const crypticKey1= Symbol("saltNpepper");
const crypticKey2= Symbol("saltNpepper");
console.log(crypticKey1 === crypticKey2); // false
```

- **BigInt**: When the number is too large for the Number data type, you can use the BigInt data type to represent integers of arbitrary length.
  **BigInt**：当数字对数字数据类型来说太大时，可以使用 BigInt 数据类型表示任意长度的整数。

By adding an n to the end of the number, you can create a BigInt.
在数字末尾加上一个 n，你可以创建一个 BigInt。

```js
const veryBigNumber = 1234567890123456789012345678901234567890n;
```

### 3、Variables in JavaScript JavaScript 中的变量

- Variables can be declared using the let keyword.
  变量可以通过 let 关键字声明。

```js
let cityName;
```

- To assign a value to a variable, you can use the assignment operator =.
  要为变量赋值，可以使用赋值算子 =。

```js
cityName = "New York";
```

- Variables declared using let can be reassigned a new value.
  使用 let 声明的变量可以重新赋值。

```js
cityName = "Los Angeles";
console.log(cityName); // Los Angeles
```

- Apart from let, you can also use const to declare a variable. However, a const variable cannot be reassigned a new value.
  除了 let，你还可以用 const 来声明变量。然而，cont 变量不能重新分配新值。

```js
const cityName = "New York";
cityName = "Los Angeles"; // TypeError: Assignment to constant variable.
```

- Variables declared using const find uses in declaring constants, that are not allowed to change throughout the code, such as PI or MAX_SIZE.
  使用 const 声明的变量在宣告常量时被用来，这些常量在代码中不允许变化，如 PI 或 MAX_SIZE。

### 4、Variable Naming Conventions 可变命名规范

- Variable names should be descriptive and meaningful.
  变量名称应具描述性和意义。
- Variable names should be camelCase like cityName, isLoggedIn, and veryBigNumber.
  变量名应为 camelCase，如 cityName、isLoggedIn 和 veryBigNumber。
- Variable names should not start with a number. They must begin with a letter, _, or $.
  变量名不应以数字开头。它们必须以字母、_ 或 $ 开头。
- Variable names should not contain spaces or special characters, except for _ and $.
  变量名不应包含空格或特殊字符，除了 _ 和 $。
- Variable names should not be reserved keywords.
  变量名不应保留为关键词。
- Variable names are case-sensitive. age and Age are different variables.
  变量名称区分大小写。 年龄和年龄是不同的变量。

### 5、Strings and String immutability in JavaScript JavaScript 中的字符串与字符串不可变性

- Strings are sequences of characters enclosed in quotes. They can be created using single quotes and double quotes.
  字符串是用引号包住的字符序列。它们可以用单引号和双引号创建。

```js
let correctWay = 'This is a string';
let alsoCorrect = "This is also a string";
```

- Strings are immutable in JavaScript. This means that once a string is created, you cannot change the characters in the string. However, you can still reassign strings to a new value.
  JavaScript 中的字符串是不可变的。这意味着一旦字符串创建，你就不能更改字符串中的字符。不过，你仍然可以将字符串重新分配到一个新值。

```js
let firstName = "John";
firstName = "Jane"; // Reassigning the string to a new value
```

### 6、String Concatenation in JavaScript JavaScript 中的字符串串接

- Concatenation is the process of joining multiple strings or combining strings with variables that hold text. The + operator is one of the simplest and most frequently used methods to concatenate strings.
  串接是指连接多个字符串或将包含文本的变量字符串组合的过程。+ 算子是串联字符串中最简单且最常用的方法之一。

```js
let studentName = "Asad";
let studentAge = 25;
let studentInfo = studentName + " is " + studentAge + " years old.";
console.log(studentInfo); // Asad is 25 years old.
```

- If you need to add or append to an existing string, then you can use the += operator. This is helpful when you want to build upon a string by adding more text to it over time.
  如果你需要在已有字符串上添加或附加，可以使用 += 作符。这在你想通过增加文本来扩展字符串时很有帮助。

```js
let message = "Welcome to programming, ";
message += "Asad!";
console.log(message); // Welcome to programming, Asad!
```

- Another way you can concatenate strings is to use the concat() method. This method joins two or more strings together.
  另一种串接字符串的方法是使用 concat（） 方法。这种方法是将两根或多根弦连接在一起。

```js
let firstName = "John";
let lastName = "Doe";
let fullName = firstName.concat(" ", lastName);
console.log(fullName); // John Doe
```

### 7Logging Messages with console.log() 用 console.log（） 记录消息

- The console.log() method is used to log messages to the console. It's a helpful tool for debugging and testing your code.
  console.log（） 方法用于向控制台记录消息。这是一个有助于调试和测试代码的工具。

```js
console.log("Hello, World!");
// Output: Hello, World!
```

### 8、Semicolons in JavaScript JavaScript 中的分号

- Semicolons are primarily used to mark the end of a statement. This helps the JavaScript engine understand the separation of individual instructions, which is crucial for correct execution.
  分号主要用于标记陈述的结尾。这帮助 JavaScript 引擎理解单个指令的分离，这对于正确执行至关重要。

```js
let message = "Hello, World!"; // first statement ends here
let number = 42; // second statement starts here
```

- Semicolons help prevent ambiguities in code execution and ensure that statements are correctly terminated.
  分号有助于防止代码执行中的歧义，并确保语句正确终止。

### 9、Comments in JavaScript JavaScript 中的注释

- Any line of code that is commented out is ignored by the JavaScript engine. Comments are used to explain code, make notes, or temporarily disable code.
  任何被注释的代码行都会被 JavaScript 引擎忽略。注释用于解释代码、做笔记或暂时禁用代码。
- Single-line comments are created using //.
  单行注释是用 创建的。

```js
// This is a single-line comment and will be ignored by the JavaScript engine
```

- Multi-line comments are created using /* to start the comment and */ to end the comment.
  多行评论通常用 /* 作为评论的开头，*/ 作为评论结束。

```js
/*
This is a multi-line comment.
It can span multiple lines.
*/
```

### 10、JavaScript as a Dynamically Typed Language JavaScript 作为动态类型语言

- JavaScript is a dynamically typed language, which means that you don't have to specify the data type of a variable when you declare it. The JavaScript engine automatically determines the data type based on the value assigned to the variable.
  JavaScript 是一种动态类型语言，这意味着你在声明变量时不必指定数据类型。JavaScript 引擎会根据分配给变量的值自动确定数据类型。

```js
let error = 404; // JavaScript treats error as a number
error = "Not Found"; // JavaScript now treats error as a string
```

- Other languages, like C#, that are not dynamically typed would result in an error:
  其他语言，如 C#，如果没有动态类型，则会导致错误：

```csharp
int error = 404; // value must always be an integer
error = "Not Found"; // This would cause an error in C#
```

### 11、Using the typeof Operator 使用类型  Operator

- The typeof operator is used to check the data type of a variable. It returns a string indicating the type of the variable.
  typeof 作符用于检查变量的数据类型。它返回一个字符串，表示变量的类型。

```js
let age = 25;
console.log(typeof age); // "number"

let isLoggedIn = true;
console.log(typeof isLoggedIn); // "boolean"
```

- However, there's a well-known quirk in JavaScript when it comes to null. The typeof operator returns "object" for null values.
  然而，JavaScript 在 null 方面有一个众所周知的怪癖。typeof 作符返回 “object”，表示为空值。

```js
let user = null;
console.log(typeof user); // "object"
```

## 二、Test

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  Which of the following best describes JavaScript?
  以下哪一个最能描述 JavaScript？

  A server-side programming language.
  一种服务器端编程语言。

  A markup language used to design websites.
  一种用于设计网站的标记语言。

  A database management system.
  一个数据库管理系统。

  A programming language used for web development.
  一种用于网页开发的编程语言。

  Correct! 正确！

- 2.

  Which of the following is NOT a JavaScript data type?
  以下哪一项不是 JavaScript 数据类型？

  `Number`

  `Object`

  `Undefined`

  `Double`

  Correct! 正确！

- 3.

  Which of the following is NOT a valid JavaScript variable declaration?
  以下哪一项不是有效的 JavaScript 变量声明？

  `let x;`

  `public Int x;`

  Correct! 正确！

  `var x;`

  `const x = 0;`

- 4.

  Which of the following is a common naming convention for variables in JavaScript?
  以下哪一种是 JavaScript 中变量常见的命名惯例？

  Giraffe case. 长颈鹿案。

  Camel case. 驼峰案。

  Correct! 正确！

  JavaScript case. JavaScript 案例。

  Lightning case. 闪电案。

- 5.

  What is the difference between `let` and `const` variable declarations in JavaScript?
  JavaScript 中 `let` 和 `const` 变量声明有什么区别？

  `const` cannot be re-assigned or re-declared. `let` can be re-assigned, but not re-declared.
  `const` 不能重新分配或重新声明。` 设`可以重新分配，但不能重新声明。

  Correct! 正确！

  `const` can be re-assigned but not re-declared. `let` can be re-declared, but not re-assigned.
  `const` 可以重新分配，但不能重新声明。` 设`可以重新声明，但不能重新分配。

  `const` cannot be re-assigned nor re-declared. `let` can be re-assigned and re-declared.
  `Const` 不能重新分配或重新声明。` 设`可以重新分配和重新声明。

  `const` can be re-assigned and re-declared. `let` cannot be re-assigned nor re-declared.
  `const` 可以重新分配和重新声明。` 设`不能重新分配或重新声明。

- 6.

  Why are strings considered immutable in JavaScript?
  为什么在 JavaScript 中字符串被认为是不可变的？

  You can change strings, but only through global variables.
  你可以更改字符串，但只能通过全局变量。

  You cannot create strings using variables.
  你不能用变量来创建字符串。

  Strings can only be created using literals.
  字符串只能通过文字创建。

  Once a string is created, you cannot change its characters directly.
  字符串一旦创建，你就不能直接更改它的字符。

  Correct! 正确！

- 7.

  How would you print out the string `Hello, world!` in the console in JavaScript?
  你会如何在控制台用 JavaScript 打印字符串“`Hello， world！”`？

  `System.out.println("Hello, world!");`

  `print("Hello, world!")`

  `alert("Hello, world");`

  `console.log("Hello, world!");`

  Correct! 正确！

- 8.

  What does the code below do?
  下面的代码是做什么的？

  ```js
  let hello = "Hello";
  hello += " world";
  console.log(hello);
  ```

  Combines the current value of `hello` with the string `" world"`, reassigns it to `hello`, and prints it to the console.
  将`当前的 hello` 值与字符串 `“world”` 合并，重新分配到 `hello`，并打印到控制台。

  Correct! 正确！

  Reassigns `" world"` to the variable `hello`, and prints it out in the console.
  将 `“world”` 重新分配到 `hello` 变量，并在控制台中打印出来。

  Prints out the number of characters in `Hello world` in the console.
  在控制台中打印出 `Hello World` 中的字符数量。

  Combines `"Hello"` and `" world"` into a new string and prints it, but the value of `hello` remains `"Hello"`.
  将 `“Hello”` 和 `“world”` 合成新字符串并打印，但 `hello` 的值仍为 `“Hello”`。

- 9.

  Which JavaScript character is used to mark the end of a statement?
  用哪个 JavaScript 字符来标记语句的结尾？

  `,`

  `:`

  `;`

  Correct! 正确！

  `.`

- 10.

  Which of the following is a valid single line comment syntax in JavaScript?
  以下哪一种是 JavaScript 中有效的单行注释语法？

  `# This is a single line comment`

  `-- This is a single line comment`

  `// This is a single line comment`

  Correct! 正确！

  `/* This is a single line comment */`

- 11.

  Dynamic typing in JavaScript means that:
  JavaScript 中的动态类型意味着：

  JavaScript performs type checking before execution, meaning type related errors will be thrown before the code is run.
  JavaScript 在执行前会进行类型检查，这意味着在代码运行前会抛出与类型相关的错误。

  You need to declare the data type of a variable before using it.
  你需要在使用变量前声明其数据类型。

  You cannot assign a value of one data type to a variable of a different type.
  你不能将一种数据类型的值赋予不同类型的变量。

  JavaScript infers the type based on the value assigned to the variable.
  JavaScript 根据分配给变量的值推断类型。

  Correct! 正确！

- 12.

  Which of the following prints out the type of the variable `x` in the console?
  以下哪一个能打印出控制台中变量 `x` 的类型？

  `console.log(typeof x);`

  Correct! 正确！

  `console.log(isNaN(x));`

  `console.log(x.type);`

  `console.log(typeOf(x));`

- 13.

  What will be the output of `console.log(typeof null);`?
  `console.log（typeof null）;` 的输出会是什么？

  `"object"`

  Correct! 正确！

  `"null"`

  `"undefined"`

  `"NaN"`

- 14.

  Which of the following is a valid multi-line comment in JavaScript?
  以下哪一项是 JavaScript 中有效的多行注释？

  

  `''' This is a multi-line comment ''' `

  

  `/* This is a multi-line comment */ `

  Correct! 正确！

  

  `// This is a // multi-line // comment `

  

  `<!-- This is a multi-line comment --> `

- 15.

  Which of the following declares a variable in JavaScript that cannot be changed?
  以下哪一个变量声明了 JavaScript 中不可更改的变量？

  `let x = 0;`

  `var x = 0;`

  `final x = 0;`

  `const x = 0;`

  Correct! 正确！

- 16.

  Which of the following is a valid variable name in JavaScript?
  以下哪一个是 JavaScript 中有效的变量名？

  `tart@n`

  `4cats`

  `$number`

  Correct! 正确！

  `!!dogs`

- 17.

  Which of the following is NOT a valid string concatenation method in JavaScript?
  以下哪一种不是 JavaScript 中的有效字符串连接方法？

  `console.log(string1.concat(" ", string2));`

  `console.log(string1 string2);`

  Correct! 正确！

  `console.log(string1 + " " + string2);`

  `console.log("string1 " + string2);`

- 18.

  Which of the following variable names uses camel case correctly?
  以下变量名称中，哪个正确使用了骆驼壳？

  `ALongVariableName

  `aLongVariableName`

  Correct! 正确！

  `a_long_variable_name`

  `alongvariableName`

- 19.

  Why is it beneficial to use semicolons explicitly even though JavaScript has Automatic Semicolon Insertion?
  为什么即使 JavaScript 有自动分号插入功能，明确使用分号仍然有益？

  To allow for better debugging and error tracing.
  以便更好地调试和错误追踪。

  To increase the execution speed of the code.
  以提高代码的执行速度。

  To maintain consistency with other programming languages.
  为了与其他编程语言保持一致。

  To improve code readability and reliability.
  以提高代码的可读性和可靠性。

  Correct! 正确！

- 20.

  Which of the following is NOT a JavaScript data type?
  以下哪一项不是 JavaScript 数据类型？

  `Boolean`

  `Null`

  `Symbol`

  `Float`

  Correct! 正确！

You have 20 out of 20 questions correct.
你20题中有20题答对了。