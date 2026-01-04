# 测试2 JavaScript Math Review

## 一、Review

### 1、Working with the Number Data Type 使用数字数据类型

- **Definition**: JavaScript's Number type includes integers, floating-point numbers, Infinity and NaN. Floating-point numbers are numbers with a decimal point. Positive Infinity is a number greater than any other number while -Infinity is a number smaller than any other number. NaN (Not a Number) represents an invalid numeric value like the string "Jessica".
  **定义** ：JavaScript 的数字类型包括整数、浮点数、 无限和 NaN。浮点数是带有小数点的数字。正无穷大于任何其他数，而 -无穷大于其他任何数。NaN（Not a Number）表示一个无效的数值，比如字符串 “Jessica”。

### 2、Common Arithmetic Operations 常见算术运算

- **Addition Operator**: This operator (+) is used to calculate the sum of two or more numbers.
  **加法算子** ：该算子（+）用于计算两个或多个数字的和。
- **Subtraction Operator**: This operator (-) is used to calculate the difference between two numbers.
  **减法算子** ：该算子（-）用于计算两个数字之间的差值。
- **Multiplication Operator**: This operator (*) is used to calculate the product of two or more numbers.
  **乘法算子** ：该算符（*）用于计算两个或多个数字的乘积。
- **Division Operator**: This operator (/) is used to calculate the quotient between two numbers
  **除算符** ：该算符（/）用于计算两个数之间的商
- **Division By Zero**: If you try to divide by zero, JavaScript will return Infinity.
  **除以零** ：如果你尝试除以零，JavaScript 会返回无限 。
- **Remainder Operator**: This operator(%) returns the remainder of a division.
  **剩余算子** ：该算子（%） 返回除法的剩余部分。
- **Exponentiation Operator**: This operator (**) raises one number to the power of another.
  **指数算子** ：该算符（**）将一个数字提升为另一个数的幂。

### 3、Calculations with Numbers and Strings 数字和字符串的计算

- **Explanation**: When you use the + operator with a number and a string, JavaScript will coerce the number into a string and concatenate the two values. When you use the -, * or / operators with a string and number, JavaScript will coerce the string into a number and the result will be a number. For null and undefined, JavaScript treats null as 0 and undefined as NaN in mathematical operations.
  **解释** ：当你使用带有数字和字符串的 + 运算符时，JavaScript 会强制将数字合并成字符串并连接这两个值。当你用 -、* 或 / 运算符配合字符串和数字时，JavaScript 会强制字符串变成数字，结果就是数字。对于 null 和 undefid，JavaScript 在数学运算中将 null 视为 0，undefined 视为 NaN。

```JS
onst result = 5 + '10';

console.log(result); // 510
console.log(typeof result); // string

const subtractionResult = '10' - 5;
console.log(subtractionResult); // 5
console.log(typeof subtractionResult); // number

const multiplicationResult = '10' * 2;
console.log(multiplicationResult); // 20
console.log(typeof multiplicationResult); // number

const divisionResult = '20' / 2;
console.log(divisionResult); // 10
console.log(typeof divisionResult); // number

const result1 = null + 5;
console.log(result1); // 5
console.log(typeof result1); // number

const result2 = undefined + 5;
console.log(result2); // NaN
console.log(typeof result2); // number
```

### 4、Operator Precedence 操作员优先级

- **Definition**: Operator precedence determines the order in which operations are evaluated in an expression. Operators with higher precedence are evaluated before those with lower precedence. Values inside the parenthesis will be evaluated first and multiplication/division will have higher precedence than addition/subtraction. If the operators have the same precedence, then JavaScript will use associativity.
  **定义：** 算符优先级决定了表达式中运算的评估顺序。优先级较高的操作员会先于优先级较低的操作员进行评估。括号内的数值将先被评估，乘除优先于加减。如果运算符具有相同的优先级，那么 JavaScript 将使用关联性。

```js
const result = (2 + 3) * 4;

console.log(result); // 20

const result2 = 10 - 2 + 3;

console.log(result2); // 11

const result3 = 2 ** 3 ** 2;

console.log(result3); // 512
```

- **Definition**: Associativity informs us the direction in which an expression is evaluated when multiple operators of the same type exist. It defines whether the expression should be evaluated from left-to-right (left-associative) or right-to-left (right-associative). For example, the exponent operator is also right to left associative:
  **定义** ：结合性告诉我们当存在多个同类型算符时，表达式应被评估的方向。它定义了表达式应从左至右（ 左结合）还是从右至左（ 右结合 ）求值。例如，指数算子也是右到左结合的：

```js
const result4 = 5 ** 4 ** 1; // 625

console.log(result4);
```

### 5、Increment and Decrement Operators 增减算符

- **Increment Operator**: This operator is used to increase the value by one. The prefix notation ++num increases the value of the variable first, then returns a new value. The postfix notation num++ returns the current value of the variable first, then increases it.
  **增量算符** ：该算符用于将数值增加一。前缀符号++num 首先增加变量的值，然后返回新的值。后缀 num++ 先返回变量的当前值，然后增加。

```js
let x = 5;

console.log(++x); // 6
console.log(x); // 6


let y = 5;

console.log(y++); // 5
console.log(y); // 6
```

- **Decrement Operator**: This operator is used to decrease the value by one. The prefix notation and postfix notation work the same way as earlier with the increment operator.
  **递减算子** ：该算子用于将数值减一。前缀符号和后缀符号与之前的递增算符工作方式相同。

```js
let num = 5;

console.log(--num); // 4
console.log(num--); // 4
console.log(num); // 3
```

### 6、Compound Assignment Operators 复合赋值算符

- **Addition Assignment (+=) Operator**: This operator performs addition on the values and assigns the result to the variable.
  **加法赋值（+=）算符** ：该算符对值进行加法，并将结果赋值到变量。
- **Subtraction Assignment (-=) Operator**: This operator performs subtraction on the values and assigns the result to the variable.
  **相减赋值（-=） 算子** ：该算子对数值进行减法，并将结果赋值给变量。
- **Multiplication Assignment (\*=) Operator**: This operator performs multiplication on the values and assigns the result to the variable.
  **乘法赋值（\*=）算符** ：该算符对数值进行乘法，并将结果分配给变量。
- **Division Assignment (/=) Operator**: This operator performs division on the values and assigns the result to the variable.
  **除法赋值（/=）算子** ：该算子对数值进行除法，并将结果赋值给变量。
- **Remainder Assignment (%=) Operator**: This operator divides a variable by the specified number and assigns the remainder to the variable.
  **余数赋值 （%=） 算子** ：该算子将变量除以指定数值，并将余数赋值给该变量。
- **Exponentiation Assignment (\**=) Operator**: This operator raises a variable to the power of the specified number and reassigns the result to the variable.
  **指数赋值（\**=）算子** ：该算符将变量提升到指定数的幂次方，并将结果重新分配到该变量。

### 7、Booleans and Equality 布尔值与平等式

- **Boolean Definition**: A boolean is a data type that can only have two values: true or false.
  **布尔定义** ：布尔是一种只能有两个值的数据类型： 真或假 。
- **Equality (==) Operator**: This operator uses type coercion before checking if the values are equal.
  **等式（==）算符** ：该算符在检查值是否相等前使用类型强制。

```js
console.log(5 == '5'); // true
```

- **Strict Equality (===) Operator**: This operator does not perform type coercion and checks if both the types and values are equal.
  **严格等式（===）算符** ：该算符不执行类型强制，检查类型和值是否相等。

```js
console.log(5 === '5'); // false
```

- **Inequality (!=) Operator**: This operator uses type coercion before checking if the values are not equal.
  **不等式（！=）算子** ：该算子在检查值是否不相等前使用类型强制。
- **Strict Inequality (!==) Operator**: This operator does not perform type coercion and checks if both the types and values are not equal.
  **严格不等式（！==）算符** ：该算符不执行类型强制，并检查类型和值是否相等。

### 8、Comparison Operators 比较算符

- **Greater Than (>) Operator**: This operator checks if the value on the left is greater than the one on the right.
  **大于（>）算子** ：该算符检查左侧的值是否大于右侧的值。
- **Greater Than (>=) or Equal Operator**: This operator checks if the value on the left is greater than or equal to the one on the right.
  **大于（>=）或相等算符** ：该算符检查左侧的值是否大于或等于右侧的值。
- **Less Than (<) Operator**: This operator checks if the value on the left is less than the one on the right.
  **小于（<）算子** ：该算符检查左侧值是否小于右侧。
- **Less Than (<=) or Equal Operator**: This operator checks if the value on the left is less than or equal to the one on the right.
  **小于（<=）或相等算符** ：该算符检查左侧的值是否小于或等于右侧的值。

### 9、Unary Operators 一元算子

- **Unary Plus Operator**: This operator converts its operand into a number. If the operand is already a number, it remains unchanged.
  **一元加算符** ：该运算符将其作数转换为数字。如果作数已经是一个数字，则保持不变。

```js
const str = '42';
const num = +str;

console.log(num); // 42
console.log(typeof num); // number
```

- **Unary Negation (-) Operator**: This operator negates the operand.
  **一元否定（-）算子** ：该算子否定作数。

```js
const num = 4;
console.log(-num); // -4
```

- **Logical NOT (!) Operator**: This operator flips the boolean value of its operand. So, if the operand is true, it becomes false, and if it's false, it becomes true. 
  **逻辑上，一点都不（！）算子** ：该算符翻转其作数的布尔值。所以，如果作数为真 ，它变为假 ;如果作数为假 ，则变为真 。 

### 10、（难点）Bitwise Operators 比特运算符

- **Bitwise AND (&) Operator**: This operator returns a 1 in each bit position for which the corresponding bits of both operands are 1.
  **位和（&）算子** ：该算子在每个位位置返回一个 1，且两个作数对应的位均为 1。
- **Bitwise AND Assignment (&=) Operator**: This operator performs a bitwise AND operation with the specified number and reassigns the result to the variable.
  **位与赋值（&=）运算**符：该运算符对指定数字执行逐位与运算，并将结果重新分配到变量。
- **Bitwise OR (|) Operator**: This operator returns a 1 in each bit position for which the corresponding bits of either or both operands are 1.
  **位元或 （|）算符** ：该算符在每个位位返回 1，且任一或两个作数的对应位均为 1。
- **Bitwise OR Assignment (|=) Operator**: This operator performs a bitwise OR operation with the specified number and reassigns the result to the variable.
  **位数或赋值（|=）运算**符：该运算符对指定数字执行位位或运算，并将结果重新分配到变量上。
- **Bitwise XOR (^) Operator**: This operator returns a 1 in each bit position for which the corresponding bits of either, but not both, operands are 1.
  **比特异或（^）算子** ：该算子在每个位位置返回一个 1，且对应的任一作数位均为 1，但两个作数的对应位均为 1。
- **Bitwise NOT (~) Operator**: This operator inverts the binary representation of a number.
  **位 NOT （~） 运算符** ：该运算符将数字的二进制表示反转。
- **Left Shift (<<) Operator**: This operator shifts all bits to the left by a specified number of positions.
  **左移（<<）算子** ：该算子将所有位向左偏移指定位置。
- **Right Shift (>>) Operator**: This operator shifts all bits to the right.
  **右移（>>）运算符** ：该运算符将所有位向右移位。

### 11、Conditional Statements, Truthy Values, Falsy Values and the Ternary Operator 条件语句、真值、虚假值和三元算子

- **if/else if/else**: An if statement takes a condition and runs a block of code if that condition is truthy. If the condition is false, then it moves to the else if block. If none of those conditions are true, then it will execute the else clause. Truthy values are any values that result in true when evaluated in a Boolean context like an if statement. Falsy values are values that evaluate to false in a Boolean context.
  **if/else if/else**：if 语句取条件并运行代码块，前提条件为 truey。如果条件为假 ，则移至其他 if 块。如果这些条件都不成立 ，则执行 else 子句。Truthy 值是指在布尔语境中（如 if 语句）中值时，结果为真的任何值。 虚假值是指在布尔语境下被判定为虚假的值。

```js
const score = 87;

if (score >= 90) {
 console.log('You got an A'); 
} else if (score >= 80) {
 console.log('You got a B'); // You got an B
} else if (score >= 70) {
 console.log('You got a C');
} else {
 console.log('You failed! You need to study more!');
}
```

- **Ternary Operator**: This operator is often used as a shorter way to write if else statements.
  **三元算子** ：该算子常用作写 if else 语句的简短方式。

```js
const temperature = 30;
const weather = temperature > 25 ? 'sunny' : 'cool';

console.log(It's a ${weather} day!); // It's a sunny day!
```

### 12、Binary Logical Operators 二元逻辑算子

- **Logical AND (&&) Operator**: This operator checks if both operands are true. If both are true, then it will return the second value. If either operand is falsy, then it will return the falsy value. If both operands are falsy, it will return the first falsy value.
  **逻辑 AND （&&） 算子** ：该算符检查两个作数是否为真 。如果两者都为真 ，则返回第二个值。如果任一作数是假值，则返回假值。如果两个作数都是虚假的，则返回第一个虚假值。

```js
const result = true && 'hello';

console.log(result); // hello
```

- **Logical OR (||) Operator**: This operator checks if at least one of the operands is truthy. 
  **逻辑或 （||）算子** ：该算子检查至少一个作数是否为真值。 
- **Nullish Coalescing (??) Operator**: This operator will return a value only if the first one is null or undefined.
  **虚无聚合（？？）算子** ：该算子仅在第一个值为空或未定义时返回。

```js
const userSettings = {
 theme: null,
 volume: 0,
 notifications: false,
};

let theme = userSettings.theme ?? 'light';
console.log(theme); // light
```

### 13、The Math Object 数学对象

- **The Math.random() Method**: This method generates a random floating-point number between 0 (inclusive) and 1 (exclusive). This means the possible output can be 0, but it will never actually reach 1.
  **Math.random（） 方法** ：该方法生成一个介于 0（含）到 1（独占）之间的随机浮点数。这意味着可能的输出可能是 0，但实际上永远不会达到 1。
- **The Math.max() Method**: This method takes a set of numbers and returns the maximum value.
  **Math.max（） 方法** ：该方法对一组数字返回最大值。
- **The Math.min() Method**: This method takes a set of numbers and returns the minimum value.
  **Math.min（） 方法** ：该方法对一组数字返回最小值。
- **The Math.ceil() Method**: This method rounds a value up to the nearest whole integer.
  **Math.ceil（） 方法** ：该方法将取整数取整至最接近的整数。向上取整up
- **The Math.floor() Method**: This method rounds a value down to the nearest whole integer.
  **Math.floor（） 方法** ：该方法将取入数值至最接近的整数。向下取整
- **The Math.round() Method**: This method rounds a value to the nearest whole integer.
  **Math.round（） 方法** ：该方法将取值四舍五入到最接近的整数。

```js
console.log(Math.round(2.3)); // 2
console.log(Math.round(4.5)); // 5
console.log(Math.round(4.8)); // 5
```

- **The Math.trunc() Method**: This method removes the decimal part of a number, returning only the integer portion, without rounding.
  **Math.trunc（） 方法** ：该方法去除数字的十进制部分，只返回整数部分，不进行四舍五入。
- **The Math.sqrt() Method**: This method will return the square root of a number.
  **Math.sqrt（） 方法** ：该方法返回数字的平方根。
- **The Math.cbrt() Method**: This method will return the cube root of a number.
  **Math.cbrt（） 方法** ：该方法将返回数字的立方根。
- **The Math.abs() Method**: This method will return the absolute value of a number.
  **Math.abs（） 方法** ：该方法将返回数字的绝对值。
- **The Math.pow() Method**: This method takes two numbers and raises the first to the power of the second.
  **Math.pow（） 方法** ：该方法取两个数字，将第一个数字提升为第二个幂次方。

### 14、Common Number Methods 常见的数字方法

- **isNaN()**: NaN stands for "Not-a-Number". It's a special value that represents an unrepresentable or undefined numerical result. The isNaN() function property is used to determine whether a value is NaN or not. Number.isNaN() provides a more reliable way to check for NaN values, especially in cases where type coercion might lead to unexpected results with the global isNaN() function.
  **isNaN（）**：NaN 代表“非数字”。它是一个特殊值，代表一个无法表示或未定义的数值结果。isNaN（） 函数性质用于判断一个值是否为 NaN。Number.isNaN（） 提供了更可靠的方法来检查 NaN 值，尤其是在类型强制可能导致全局 isNaN（） 函数出现意外结果的情况下。

```js
console.log(isNaN(NaN));       // true
console.log(isNaN(undefined)); // true
console.log(isNaN({}));        // true

console.log(isNaN(true));      // false
console.log(isNaN(null));      // false
console.log(isNaN(37));        // false


console.log(Number.isNaN(NaN));        // true
console.log(Number.isNaN(Number.NaN)); // true
console.log(Number.isNaN(0 / 0));      // true

console.log(Number.isNaN("NaN"));      // false
console.log(Number.isNaN(undefined));  // false
```

- **The parseFloat() Method**: This method parses a string argument and returns a floating-point number. It's designed to extract a number from the beginning of a string, even if the string contains non-numeric characters later on.
  **parseFloat（） 方法** ：该方法解析字符串参数并返回浮点数。它设计用来从字符串开头提取数字，即使字符串后面包含非数字字符。
- **The parseInt() Method**: This method parses a string argument and returns an integer. parseInt() stops parsing at the first non-digit it encounters. For floating-point numbers, it returns only the integer part. If it can't find a valid integer at the start of the string, it returns NaN.
  **parseInt（） 方法** ：该方法解析字符串参数并返回整数。parseInt（） 在遇到的第一个非数字处停止解析。对于浮点数，它只返回整数部分。如果找不到字符串开头的有效整数，则返回 NaN。
- **The toFixed() Method**: This method is called on a number and takes one optional argument, which is the number of digits to appear after the decimal point. It returns a string representation of the number with the specified number of decimal places.
  **toFixed（） 方法** ：该方法调用于一个数字，并取一个可选参数，即小数点后出现的数字数。它返回一个字符串表示，数字中指定的小数位。

## 二、Test

### 1、JavaScript Math Quiz JavaScript 数学测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What does `NaN` stand for?
  `NaN` 代表什么？

  `Null and Number`

  `Numeric and Number`

  `Not a Null`

  `Not a Number`

  Correct! 正确！

- 2.

  Which of the following is NOT an arithmetic operator in JavaScript?
  以下哪项不是 JavaScript 中的算术运算符？

  `*`

  `??`

  Correct! 正确！

  `-`

  `+`

- 3.

  What happens if you try to divide by zero in JavaScript?
  如果你尝试用 JavaScript 除以零会发生什么？

  JavaScript will throw an error.
  JavaScript 会抛出错误。

  JavaScript will output 0.
  JavaScript 输出 0。

  JavaScript will output `Infinity`
  JavaScript 将输出 `Infinity`

  Correct! 正确！

  Nothing will happen. 什么都不会发生。

- 4.

  Which of the following is the correct use of the exponentiation operator?
  以下哪种是指数算子的正确用法？

  `2%3`

  `2**3`

  Correct! 正确！

  `2*3`

  `2#3`

- 5.

  Which operator should you use when decrementing a variable in JavaScript?
  在 JavaScript 中递减变量时，应该使用哪个运算符？

  `//`

  `**`

  `++`

  `--`

  Correct! 正确！

- 6.

  Which of the following is NOT a bitwise operator?
  以下哪一个不是位运算符？

  `>`

  Correct! 正确！

  `&`

  `^`

  `|`

- 7.

  Which of the following is the correct compound operator for getting the remainder?
  以下哪种复合算子是正确的，可以获得剩余的？

  `%%=`

  `\=`

  `%=`

  Correct! 正确！

  `//=`

- 8.

  What is the difference between the `==` and `===` operators?
  `==` 和 `===` 算符有什么区别？

  The `==` operator only compares values whereas the `===` operator compares values and types.
  `==` 算符仅比较值，而 `===` 算符比较值和类型。

  Correct! 正确！

  The `==` operator can only be used with primitive types while the `===` operator is only used for objects.
  `==` 算符只能用于原始类型，而 `===` 运算符仅用于对象。

  The `==` operator is used to check if the data type is the same while the `===` is used to check if the value is equal.
  `=`=算符用于检查数据类型是否相同，而 `==`=用于检查值是否相等。

  There is no difference. The comparison result will always have the same result.
  没有区别。比较结果总是相同的。

- 9.

  What is the unary plus operator (`+`) used for?
  一元加算符（`+`）是用来做什么的？

  It is used to decrement a value by one.
  它用于将一个数值减一。

  It is used to get the remainder from an operation.
  它用于获取作剩余的部分。

  It is used to invert the binary representation of a number.
  它用于反转数字的二进制表示。

  It is used to convert its operand into a number.
  它用于将作数转换为数字。

  Correct! 正确！

- 10.

  Which of the following `Math` methods rounds a value to the nearest whole integer?
  以下哪种`数学`方法会将值四舍五入到最接近的整数？

  `Math.max()`

  `Math.round()`

  Correct! 正确！

  `Math.min()`

  `Math.trunc()`

- 11.

  What does the `Math.sqrt()` method do?
  `Math.sqrt（）` 方法是做什么的？

  This method returns the square root of a number.
  该方法返回数字的平方根。

  Correct! 正确！

  This method returns the cube of a number.
  该方法返回一个数字的立方体。

  This method returns the absolute value for a number.
  该方法返回数字的绝对值。

  This method returns a random floating point number.
  该方法返回一个随机浮点数。

- 12.

  Which of the following is NOT a valid method for the `Math` object?
  以下哪种方法不是`数学对象的`有效方法？

  `Math.ceil()`

  `Math.abs()`

  `Math.pow()`

  `Math.extend()`

  Correct! 正确！

- 13.

  Which of the following will return `false`?
  以下哪种结果会是`假`的？

  `isNaN(undefined)`

  `isNaN(7)`

  Correct! 正确！

  `isNaN("Matt")`

  `isNaN()`

- 14.

  What does the `parseFloat()` method do?
  `parseFloat（）` 方法是做什么的？

  It parses a string argument and returns `false`.
  它解析字符串参数并返回 `false`。

  It parses a string argument and returns a floating-point number.
  它解析字符串参数并返回浮点数。

  Correct! 正确！

  It parses a string argument and returns an integer.
  它解析字符串参数并返回整数。

  It parses a string argument and performs a bitwise operation on it.
  它解析字符串参数并对其进行逐位作。

- 15.

  What will be logged to the console?
  控制台会记录哪些内容？

  ```js
  let num = 5;
  console.log(++num);
  ```

  `null`

  `error`

  `6`

  Correct! 正确！

  `5`

- 16.

  What would be the output for the following code?
  以下代码的输出会是什么？

  ```js
  console.log(5 == '5');
  ```

  `true`

  Correct! 正确！

  `null`

  `undefined`

  `false`

- 17.

  What is operator precedence?
  什么是操作员优先级？

  Operator precedence is used to check if the value on the left is less than the one on the right.
  运算子优先级用于检查左侧的值是否小于右侧的值。

  Operator precedence is used to increase the value by one.
  运算子优先级用于将数值增加一。

  Operator precedence determines the order in which operations are evaluated in an expression.
  算符优先级决定了表达式中运算的计算顺序。

  Correct! 正确！

  Operator precedence is used to raise a variable to the power of the specified number and reassigns the result to the variable.
  运算子优先级用于将变量提升到指定数值的幂次方，并将结果重新分配到该变量。

- 18.

  Which of the following is NOT a comparison operator?
  以下哪一项不是比较算子？

  `>`

  `!>`

  Correct! 正确！

  `<`

  `>=`

- 19.

  What does the unary negation operator (`-`) do?
  一元否定算子（`-`）是做什么的？

  It flips the boolean value of its operand.
  它会翻转作数的布尔值。

  Incorrect. 不對。

  It increases the value by one.
  它会让价值增加一。

  It decreases the value by one.
  它会将价值降低一。

  It negates the operand. 它会抵消作数。

  Correct! 正确！

- 20.

  Which of the following is an example of using the nullish coalescing operator?
  以下哪一个是使用空合并算子的例子？

  

  `const userSettings = { theme: null, volume: 0, notifications: false, }; userSettings.theme \\ 'light'; `

  

  `const userSettings = { theme: null, volume: 0, notifications: false, }; userSettings.theme ** 'light'; `

  

  `const userSettings = { theme: null, volume: 0, notifications: false, }; userSettings.theme ?? 'light'; `

  Correct! 正确！

  

  `const userSettings = { theme: null, volume: 0, notifications: false, }; userSettings.theme () 'light'; `

You have 19 out of 20 questions correct.
你20题中有19题答对了。