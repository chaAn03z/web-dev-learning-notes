# 测试4 Arrays

## 一、Review

### 1、JavaScript Array Basics JavaScript 数组基础

- **Definition**: A JavaScript array is an ordered collection of values, each identified by a numeric index. The values in a JavaScript array can be of different data types, including numbers, strings, booleans, objects, and even other arrays. Arrays are contiguous in memory, which means that all elements are stored in a single, continuous block of memory locations, allowing for efficient indexing and fast access to elements by their index.
  **定义** ：JavaScript 数组是一组有序的值，每个值由数字索引标识。JavaScript 数组中的值可以是不同的数据类型，包括数字、字符串、布尔值、对象，甚至其他数组。数组在内存中是连续的，这意味着所有元素都存储在一个连续的内存块中，从而实现高效的索引和通过索引快速访问元素。

```js
const developers = ["Jessica", "Naomi", "Tom"];
```

- **Accessing Elements From Arrays**: To access elements from an array, you will need to reference the array followed by its index number inside square brackets. JavaScript arrays are zero based indexed which means the first element is at index 0, the second element is at index 1, etc. If you try to access an index that doesn't exist for the array, then JavaScript will return undefined.
  **从数组访问元素** ：要访问数组中的元素，你需要在方括号内引用该数组及其索引号。JavaScript 数组是基于零的索引，这意味着第一个元素在索引 0，第二个元素在索引 1，依此类推。如果你尝试访问不存在的数组索引，JavaScript 会返回未定义的。

```js
const developers = ["Jessica", "Naomi", "Tom"];
developers[0] // "Jessica"
developers[1] // "Naomi"

developers[10] // undefined
```

- **length Property**: This property is used to return the number of items in an array.
  **长度属性** ：该属性用于返回数组中的项数。

```js
const developers = ["Jessica", "Naomi", "Tom"];
developers.length // 3
```

- **Updating Elements in an Array**: To update an element in an array, you use the assignment operator (=) to assign a new value to the element at a specific index.
  **数组中的元素**更新：要更新数组中的元素，使用赋值运算符（=）为该元素在特定索引处赋予新值。

```js
const fruits = ['apple', 'banana', 'cherry'];
fruits[1] = 'blueberry';

console.log(fruits); // ['apple', 'blueberry', 'cherry']
```

### 2、Two Dimensional Arrays 二维阵列

- **Definition**: A two-dimensional array is essentially an array of arrays. It's used to represent data that has a natural grid-like structure, such as a chessboard, a spreadsheet, or pixels in an image. To access an element in a two-dimensional array, you need two indices: one for the row and one for the column.
  **定义** ：二维数组本质上是由数组组成的数组。它用于表示具有自然网格结构的数据，如棋盘、电子表格或图像中的像素。要访问二维数组中的元素，你需要两个索引：一个用于行，一个用于列。

```js
const chessboard = [
    ['R', 'N', 'B', 'Q', 'K', 'B', 'N', 'R'],
    ['P', 'P', 'P', 'P', 'P', 'P', 'P', 'P'],
    [' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '],
    [' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '],
    [' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '],
    [' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '],
    ['p', 'p', 'p', 'p', 'p', 'p', 'p', 'p'],
    ['r', 'n', 'b', 'q', 'k', 'b', 'n', 'r']
];

console.log(chessboard[0][3]); // "Q"
```

### 3、Array Destructuring 阵列解构

- **Definition**: Array destructuring is a feature in JavaScript that allows you to extract values from arrays and assign them to variables in a more concise and readable way. It provides a convenient syntax for unpacking array elements into distinct variables.
  **定义** ：数组结构化是 JavaScript 中的一项功能，**允许你从数组中提取数值，并以更简洁易读的方式将它们分配给变量**。它提供了一种方便的语法，用于将数组元素解包为不同的变量。

```js
const fruits = ["apple", "banana", "orange"];

const [first, second, third] = fruits;

console.log(first); // "apple"
console.log(second); // "banana"
console.log(third); // "orange"
```

- **Rest Syntax**: This allows you to capture the remaining elements of an array that haven't been destructured into a new array.
  **休止语法** ：这允许你捕捉尚未被解构成新数组的剩余元素。

```js
const fruits = ["apple", "banana", "orange", "mango", "kiwi"];
const [first, second, ...rest] = fruits;

console.log(first); // "apple"
console.log(second); // "banana"
console.log(rest); // ["orange", "mango", "kiwi"]
```

### 4、Common Array Methods 常见阵列方法

- **push() Method**: This method is used to add elements to the end of the array and will return the new length.
  **push（） 方法** ：该方法用于向数组末尾添加元素，并返回新的长度。

```js
const desserts = ["cake", "cookies", "pie"];
desserts.push("ice cream");

console.log(desserts); // ["cake", "cookies", "pie", "ice cream"];
```

- **pop() Method**: This method is used to remove the last element from an array and will return that removed element. If the array is empty, then the return value will be undefined.
  **pop（） 方法** ：该方法用于从数组中移除最后一个元素，并返回该元素。如果数组为空，则返回值将未定义 。

```js
const desserts = ["cake", "cookies", "pie"];
desserts.pop();

console.log(desserts); // ["cake", "cookies"];
```

- **shift() Method**: This method is used to remove the first element from an array and return that removed element. If the array is empty, then the return value will be undefined.
  **shift（） 方法** ：**该方法用于从数组中移除第一个元素并返回该元素。如果数组为空，则返回值将未定义** 。

```js
const desserts = ["cake", "cookies", "pie"];
desserts.shift();

console.log(desserts); // ["cookies", "pie"];
```

- **unshift() Method**: This method is used to add elements to the beginning of the array and will return the new length.
  **unshift（） 方法** ：该方法用于向数组开头添加元素，并返回新的长度。

```js
const desserts = ["cake", "cookies", "pie"];
desserts.unshift("ice cream");

console.log(desserts); // ["ice cream", "cake", "cookies", "pie"];
```

- **indexOf() Method**: This method is useful for finding the first index of a specific element within an array. If the element cannot be found, then it will return -1.
  **indexOf（） 方法** ：该方法用于查找数组中特定元素的第一个索引。如果找不到该元素，则返回 -1。

```js
const fruits = ["apple", "banana", "orange", "banana"];
const index = fruits.indexOf("banana");

console.log(index); // 1
console.log(fruits.indexOf("not found")); // -1
```

- **splice() Method**: This method is used to add or remove elements from any position in an array. The return value for the splice() method will be an array of the items removed from the array. If nothing is removed, then an empty array will be returned. This method will mutate the original array, modifying it in place rather than creating a new array. The first argument specifies the index at which to begin modifying the array. The second argument is the number of elements you wish to remove. The following arguments are the elements you wish to add.
  **splice（） 方法** ：该方法用于添加或移除数组中任意位置的元素。splice（） 方法的返回值将是从数组中移除的项组成的数组。如果没有移除任何内容，则会返回一个空数组。该方法会对原始数组进行变异，即原地修改它，而不是创建新的数组。第一个参数指定了从哪个索引开始修改数组。第二个理由是你想去除的元素数量。以下是你想加入的论点。

```js
const colors = ["red", "green", "blue"];
colors.splice(1, 0, "yellow", "purple");

console.log(colors); // ["red", "yellow", "purple", "green", "blue"]
```

- **includes() Method**: This method is used to check if an array contains a specific value. This method returns true if the array contains the specified element, and false otherwise.
  **includes（） 方法** ：该方法用于检查数组是否包含特定值。如果数组包含指定元素，该方法返回为真 ，否则返回为假 。

```js
const programmingLanguages = ["JavaScript", "Python", "C++"];

console.log(programmingLanguages.includes("Python")); // true
console.log(programmingLanguages.includes("Perl")); // false
```

- **concat() Method**: This method creates a new array by merging two or more arrays.
  **concat（） 方法** ：该方法通过合并两个或多个数组创建新数组。

```js
const programmingLanguages = ["JavaScript", "Python", "C++"];
const newList = programmingLanguages.concat("Perl");

console.log(newList); // ["JavaScript", "Python", "C++", "Perl"]
```

- **slice() Method**: This method returns a new array containing a shallow copy of a portion of the original array, specified by start and end indices. The new array contains references to the same elements as the original array (not duplicates). This means that if the elements are primitives (like numbers or strings), the values are copied; but if the elements are objects or arrays, the references are copied, not the objects themselves.
  **slice（） 方法** ：该方法返回一个新数组，包含原始数组部分的浅拷贝，由起始和结束索引指定。新数组包含与原数组相同的元素引用（不重复）。这意味着如果元素是原元（如数字或字符串），则这些值会被复制;但如果元素是对象或数组，则复制的是引用，而不是对象本身。

```js
const programmingLanguages = ["JavaScript", "Python", "C++"];
const newList = programmingLanguages.slice(1);

console.log(newList); // ["Python", "C++"]
```

- **Spread Syntax**: The spread syntax is used to create shallow copies of an array.
  **扩展语法** ：扩展语法用于创建数组的浅层副本。

```js
const originalArray = [1, 2, 3];
const shallowCopiedArray = [...originalArray];

shallowCopiedArray.push(4);

console.log(originalArray); // [1, 2, 3]
console.log(shallowCopiedArray); // [1, 2, 3, 4]
```

- **split() Method**: This method divides a string into an array of substrings and specifies where each split should happen based on a given separator. If no separator is provided, the method returns an array containing the original string as a single element.
  **split（） 方法** ：该方法将字符串划分为子字符串数组，并根据给定分隔符指定每次拆分的位置。如果没有提供分隔符，方法会返回一个包含原始字符串作为单一元素的数组。

```js
const str = "hello";
const charArray = str.split("");

console.log(charArray); // ["h", "e", "l", "l", "o"]
```

- **reverse() Method**: This method reverses an array in place.
  **reverse（） 方法** ：该方法将原位数组反转。

```js
const desserts = ["cake", "cookies", "pie"];
console.log(desserts.reverse()); // ["pie", "cookies", "cake"]
```

- **join() Method**: This method concatenates all the elements of an array into a single string, with each element separated by a specified separator. If no separator is provided, or an empty string ("") is used, the elements will be joined without any separator.
  **join（） 方法** ：该方法将数组中的所有元素串接成一个字符串，每个元素之间由指定的分隔符分隔。如果没有提供分隔符，或者使用空字符串（“”），则元素将无缝连接。

```js
const reversedArray = ["o", "l", "l", "e", "h"];
const reversedString = reversedArray.join("");

console.log(reversedString); // "olleh"
```

## 二、Test

### 1、JavaScript Arrays Quiz JavaScript 数组测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What will be the output for the following code?
  接下来的代码输出会是什么？

  ```js
  const numbers = [1, 2, 3];
  console.log(numbers[10]);
  ```

  `10`

  `[1, 2, 3]`

  `undefined`

  Correct! 正确！

  `null`

- 2.

  Which of the following is the correct way to access the string `"Jessica"` from the `developers` array?
  以下哪种方式是从`开发者`数组中访问字符串 `“Jessica”` 的正确方式？

  

  `const developers = ["Jessica", "Naomi", "Tom"]; developers[-1] `

  

  `const developers = ["Jessica", "Naomi", "Tom"]; developers[1] `

  

  `const developers = ["Jessica", "Naomi", "Tom"]; developers[0] `

  Correct! 正确！

  

  `const developers = ["Jessica", "Naomi", "Tom"]; developers[2] `

- 3.

  What value will be assigned to the `index` variable?
  索引`变量会`被赋予什么值？

  ```js
  const numbers = [10, 20, 30, 40];
  const index = numbers.indexOf(20);
  console.log(index);
  ```

  2

  1

  Correct! 正确！

  3

  -1

- 4.

  What does the rest syntax do?
  其余语法是做什么的？

  It is used to add or remove elements from any position in an array.
  它用于添加或移除数组中任意位置的元素。

  It is used to divide a string into an array of substrings.
  它用于将字符串划分为子字符串数组。

  It is used to add elements to the end of the array and will return the new length.
  它用于向数组末端添加元素，并返回新的长度。

  It captures the remaining elements of an array into a new array.
  它将数组剩余元素捕获到一个新的数组中。

  Correct! 正确！

- 5.

  What is array destructuring?
  什么是阵列解构？

  It is used to concatenate all of the elements of an array into a single string.
  它用于将数组中的所有元素串接到一个字符串中。

  It is used to extract values from arrays and assign them to variables in a more concise and readable way.
  它用于从数组中提取数值，并以更简洁易读的方式将其分配给变量。

  Correct! 正确！

  It is used to check if an array contains a specific value.
  它用于检查数组是否包含特定值。

  It is used to remove the last element from an array and will return that removed element.
  它用于从数组中移除最后一个元素，并返回该被移除的元素。

- 6.

  What value will be assigned to the `arr2` variable?
  `ARR2` 变量会被赋予什么值？

  ```js
  const arr1 = [1, 2, 3];
  const arr2 = [...arr1, 4, 5];
  console.log(arr2);
  ```

  `[1, 2, [3, 4, 5]]`

  `[1, 2, 3]`

  `[1, 2, 3, 4, 5]`

  Correct! 正确！

  `[4, 5, 1, 2, 3]`

- 7.

  What will this code log to the console?
  这段代码会记录到控制台上什么？

  ```js
  const colors = ["red", "blue", "green", "yellow"];
  colors.splice(1, 2, "purple");
  console.log(colors);
  ```

  `["red", "blue", "green", "yellow"]`

  `["red", "blue", "yellow"]`

  `["red", "yellow"]`

  `["red", "purple", "yellow"]`

  Correct! 正确！

- 8.

  What value will be assigned to the `slicedArr` variable?
  `slicedArr` 变量会被赋予什么值？

  ```js
  const arr = ["apple", "banana", "cherry", "date"];
  const slicedArr = arr.slice(1, 3);
  console.log(slicedArr);
  ```

  `["apple", "banana"]`

  `["cherry", "date"]`

  `["banana", "cherry"]`

  Correct! 正确！

  `["apple", "cherry"]`

- 9.

  Which method returns the first index of a given element in an array?
  哪个方法返回数组中给定元素的第一个索引？

  `lastIndex()`

  `searchIndex()`

  `firstIndex()`

  `indexOf()`

  Correct! 正确！

- 10.

  Which method is used to remove the first element from an array and returns that removed element?
  用哪种方法从数组中移除第一个元素并返回该元素？

  `splice()`

  `pop()`

  `slice()`

  `shift()`

  Correct! 正确！

- 11.

  What does the `concat()` method do?
  `concat（）` 方法是做什么的？

  Merges two arrays into a new array.
  将两个数组合并成一个新数组。

  Correct! 正确！

  Removes an element from the array.
  从数组中移除一个元素。

  Adds an element to the beginning of an array.
  在数组开头添加一个元素。

  Joins array elements into a string.
  将数组元素连接成字符串。

- 12.

  What will be the output of this code?
  这段代码的输出会是什么？

  ```js
  const fruits = ["apple", "banana", "cherry", "apple", "orange"];
  
  fruits.splice(0, 1);
  
  console.log(fruits);
  ```

  `["apple", "banana", "cherry", "apple", "orange"]`

  `["cherry", 'apple']`

  `["banana", "cherry", "apple", "orange"]`

  Correct! 正确！

  `["apple", "banana", "cherry"]`

- 13.

  What does the `includes()` method do?
  `includes（）` 方法是做什么的？

  It is used to add or remove elements from any position in an array.
  它用于添加或移除数组中任意位置的元素。

  It is used to concatenate all of the elements of an array into a single string.
  它用于将数组中的所有元素串接到一个字符串中。

  It is used to divide a string into an array of substrings.
  它用于将字符串划分为子字符串数组。

  It is used to check if an array contains a specific value.
  它用于检查数组是否包含特定值。

  Correct! 正确！

- 14.

  Which of the following methods is used to reverse an array in place?
  以下哪种方法用于原地反转阵列？

  `reversed()`

  `reverseArr()`

  `reverse()`

  Correct! 正确！

  `reversing()`

- 15.

  What is a two dimensional array?
  什么是二维数组？

  An array of arrays. 一堆阵列。

  Correct! 正确！

  An array that only contains object literals.
  一个只包含对象文字的数组。

  An array of floating point numbers.
  一个浮点数组。

  An array of fixed length.
  一个固定长度的数组。

- 16.

  Which of the following is true about the `indexOf()` method in arrays?
  关于数组中的 `indexOf（）` 方法，以下哪一项是正确的？

  It throws an error if the element is not found.
  如果找不到该元素，则会报错。

  It always returns the last occurrence of the element.
  它总是返回该元素的最后一次出现。

  It requires the array to be sorted.
  它需要对数组进行排序。

  It returns `-1` if the element is not found.
  如果找不到该元素，返回为 `-1`。

  Correct! 正确！

- 17.

  Which of the following is NOT an array method?
  以下哪一种不是数组方法？

  `trim()`

  Correct! 正确！

  `push()`

  `includes()`

  `pop()`

- 18.

  What will be the output for the following code?
  接下来的代码输出会是什么？

  ```js
  const arr = ["o", "l", "l", "e", "h"];
  console.log(arr.join(""));
  ```

  `["o", "l", "l", "e", "h"]`

  `undefined`

  `"hello"`

  `"olleh"`

  Correct! 正确！

- 19.

  What will be the result of using the `shift()` method on an empty array?
  在空数组上使用 `shift（）` 方法会有什么结果？

  `null`

  `undefined`

  Correct! 正确！

  `[]`

  `TypeError`

- 20.

  Which method will return a new array without changing the original array?
  哪种方法能在不更改原始数组的情况下返回新数组？

  `pop()`

  `shift()`

  `slice()`

  Correct! 正确！

  `push()`

You have 20 out of 20 questions correct.
你答对了20道题中的20道。