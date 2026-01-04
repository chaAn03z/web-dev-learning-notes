# 4 Arrays 数组

## 一、Arrays

### 1、What Are the Key Characteristics关键特征 of JavaScript Arrays?

An array in JavaScript is an ordered collection of values, each identified by a numeric index. The values in a JavaScript array can be of different data types, including numbers, strings, booleans, objects, and even other arrays.
**JavaScript 中的数组是一组有序的值，每个值由数字索引标识**。

JavaScript 数组中的值**可以是不同的数据类型，包括数字、字符串、布尔值、对象，甚至其他数组**。

To create an array in JavaScript, you can use square brackets, [], and separate the values with commas. Here's an example:
在 JavaScript 中创建数组时，可以用方括号、[]，并用逗号分隔这些数值。举个例子：

```js
let fruits = ["apple", "banana", "orange"];
```

In this example, we declare a variable fruits and assign it an array containing three string values: apple, banana, and orange.
在这个例子中，我们声明一个变量 fruits，并赋予一个包含三个字符串值的数组： 苹果 、 香蕉和橙子 。

One of the key characteristics of arrays is that they are zero-indexed, meaning that the first element in an array has an index of 0, the second element has an index of 1, and so on. You can access individual elements in an array using their index. For example:
数组的一个关键特征是它们的索引为零zero-indexed，**也就是说，数组中的第一个元素的索引为 0，第二个元素的索引为 1，依此类推**。你可以通过数组中的索引访问单个元素。例如：

```JS
let fruits = ["apple", "banana", "orange"];
console.log(fruits[0]); // "apple"
console.log(fruits[2]); // "orange"
```

In this example, we use the index 0 to access the first element (apple) and the index 2 to access the third element (orange).
在这个例子中，我们用索引 0 访问第一个元素（apple）， 用索引 2 访问第三个元素（ 橙色 ）。

Arrays in JavaScript have a special length property that returns the number of elements in the array. You can access this property using the length keyword. For example:
JavaScript 中的数组具有特殊的长度属性，用于返回数组中的元素数量。您可以使用长度关键词访问该属性。例如：

```JS
let fruits = ["apple", "banana", "orange"];
console.log(fruits.length); // 3
```

Another key characteristic of arrays in JavaScript is that they are dynamic, meaning that their size can change after they are created. You can add or remove elements from an array using various array methods, such as push(), pop(), shift(), unshift(), splice(), and more. These methods will be taught in upcoming lessons.
JavaScript 中数组的另一个关键特征是它们是动态的，意味着它们在创建后大小可能会变化。

**您可以使用各种数组方法添加或移除元素，如 push（）、pop（）、shift（）、unshift（）、splice（）等** 。这些方法将在后续课程中教授。

JavaScript arrays are versatile and useful when it comes to data storage inside your programs. Throughout this module, you'll get to see firsthand how working with arrays will help you efficiently manage and manipulate collections of data.
JavaScript 数组在程序中的数据存储非常灵活且实用。在整个模块中，你将亲眼见证数组作如何帮助你高效管理和作数据集合。

### 2、How Do You Access and Update访问和更新 Elements in an Array?

In the previous lesson, you were first introduced to working with arrays and accessing different elements from arrays. Here is a reminder on how to access the second element from an array:
在上一节课中，你首次接触到数组作以及从数组中访问不同元素。这里提醒一下如何从数组访问第二个元素：

```JS
const fruits = ["apple", "banana", "cherry"];

console.log(fruits[1]); // "banana"
```

Since arrays are zero based indexed, the first element will be at index 0, the second index will be at index 1, etc. It's important to note that if you try to access an index that doesn't exist in the array, JavaScript will return undefined.
由于数组是基于零的索引，第一个元素位于索引 0，第二个元素位于索引 1，依此类推。需要注意的是，如果你尝试访问数组中不存在的索引，JavaScript 会返回未定义的。

```JS
let fruits = ["apple", "banana", "cherry"];
console.log(fruits[3]); // undefined
```

In this example, there is no index 3 for the fruits array. So the log will show undefined. Now, let's look at how to update elements in an array. You can update an element by assigning a new value to a specific index.
在这个例子中，fruits 数组没有索引 3。所以日志会显示为未定义 。现在，让我们看看如何更新数组中的元素。你可以通过给特定索引分配一个新值来更新元素。

```JS
let fruits = ["apple", "banana", "cherry"];
fruits[1] = "blueberry";
console.log(fruits); // ["apple", "blueberry", "cherry"]
```

In this example, we've replaced banana with blueberry at index 1. This method allows you to change any element in the array, as long as you know its index. You can also add new elements to an array by assigning a value to an index that doesn't yet exist:
在这个例子中，我们用蓝莓替换了指数 1 的香蕉 。这种方法允许你更改数组中的任意元素，只要你知道它的索引。你也可以通过给尚未存在的索引赋予值，向数组添加新元素：

```JS
let fruits = ["apple", "banana", "cherry"];
fruits[3] = "date";
console.log(fruits); // ["apple", "blueberry", "cherry", "date"]
```

However, exercise caution when doing this. If you assign a value to an index that is much larger than the current length of the array, you will create undefined elements for the indices in between, which can lead to unexpected behavior. As you continue to work with JavaScript, you'll find that these ways of accessing and updating array elements are fundamental to many programming tasks. Whether you're building a simple todo list or processing complex data structures, these skills will be invaluable.
**不过，这样做时要小心**。**如果你给索引赋予一个远大于当前数组长度的值，你会为中间的索引创建未定义的元素，这可能导致意想不到的行为**。

随着你继续使用 JavaScript，你会发现这些访问和更新数组元素的方式对许多编程任务来说都是基础。无论你是在构建简单的待办事项清单，还是处理复杂的数据结构，这些技能都将非常宝贵。

### 3、How Do You Add and Remove Elements from the Beginning and End of an Array?添加和移除数组的起始和结尾

Arrays in JavaScript are dynamic, which means you can easily add or remove elements from them. There are four main methods for adding and removing elements from the beginning and end of an array: push(), pop(), shift(), and unshift(). Let's explore each of these methods in detail.
**JavaScript 中的数组是动态的，这意味着你可以轻松添加或移除元素**。

在数组的开头和结尾添加和移除元素主要有四种方法：push（）、pop（）、shift（） 和 unshift（）。让我们详细探讨每一种方法。

The push() method is used to add one or more elements to the end of an array. The return value for the push() method is the new length of the array. Here's an example of adding a new fruit to the existing fruits array:
**push（） 方法用于在数组末尾添加一个或多个元素**。

**push（） 方法的返回值是数组的新长度**。这里有一个向现有水果阵列添加新水果的示例：

```JS
const fruits = ["apple", "banana"];
const newLength = fruits.push("orange");
console.log(newLength); // 3 push返回值是newlength所以是3
console.log(fruits); // ["apple", "banana", "orange"]
```

In this example, we start with an array called fruits which contains two elements. We then use the push() method to add the string orange to the end of the array.
在这个例子中，我们从一个名为 fruits 的数组开始，它包含两个元素。然后我们使用 push（） 方法在数组末尾添加字符串 orange。

You might have noticed that we are using const when declaring the fruits array. But why is it possible to add more elements to this fruits array when fruits is a constant? This is possible because declaring an array with the const keyword creates a reference to the array. While the array itself is mutable and can be modified, you cannot reassign a new value to the fruits constant, like this:
你可能注意到我们在声明 fruits 数组时使用了 const。**但为什么水果是常数，还能向水果数组添加更多元素呢** ？

**这是因为声明带有 const 关键字的数组会创建对该数组的引用**。**虽然数组本身是可变且可以修改的，但你不能像这样重新分配一个新的值给fruits常量**：如下

```js
const fruits = ["apple", "banana"];
fruits = ["This", "will", "not", "work"];
console.log(fruits); // Uncaught TypeError: Assignment to constant variable. 
```

The next method we will look at is the pop() method. The pop() method removes the last element from an array and returns that element. It also modifies the original array. Here's how it works:
接下来我们将探讨的是 pop（） 方法。**pop（） 方法从数组中移除最后一个元素并返回该元素**。它还会修改原始数组。具体流程如下：

```JS
let fruits = ["apple", "banana", "orange"];
let lastFruit = fruits.pop();
console.log(fruits); // ["apple", "banana"]//可见移除了最后一个
console.log(lastFruit); // "orange"//pop（）方法返回的就不是length了而是移除的orange元素
```

In this example, we start with an array of three fruits. The pop() method removes the last element (orange) from the array and returns it. The original fruits array is modified and contains only two elements.
在这个例子中，我们从三个水果组成的数组开始。pop（） 方法从数组中移除最后一个元素（ 橙色 ）并返回它。原始的水果数组经过修改，仅包含两个元素。

The unshift() method adds one or more elements to the beginning of an array and returns its new length. It works similarly to push(), but modifies the start of the array instead of the end. Here's an example:
**unshift（） 方法在数组开头添加一个或多个元素，并返回其新长度**。

它的工作原理类似于 push（）， 但修改的是数组的起始位置，而不是结束。举个例子：

```JS
let numbers = [2, 3];
let newLength = numbers.unshift(1);
console.log(numbers); // [1, 2, 3]
console.log(newLength); // 3 //类似push返回的也是length
```

Finally, the shift() method removes the first element from an array and returns that element. It's similar to pop(), but it works at the beginning of the array instead of the end. Here's how it works:
最后，**shift（） 方法从数组中移除第一个元素并返回该元素**。它类似于 pop（）， 但它是在数组的开头工作，而不是在结尾。具体流程如下：

```JS
let colors = ["red", "green", "blue"];
let firstColor = colors.shift();
console.log(colors); // ["green", "blue"]
console.log(firstColor); // "red"
```

In this example, we start with an array of three colors. The shift() method removes the first element (red) from the array and returns it. The original colors array is modified to contain only two elements.
在这个例子中，我们从一个由三种颜色组成的数组开始。shift（） 方法从数组中移除第一个元素（ 红色 ）并返回它。原始颜色数组被修改为仅包含两个元素。

Note that while push() and unshift() can add multiple elements at once, pop() and shift() remove only one element at a time.
注意，**push（） 和 unshift（） 可以一次添加多个元素**， 而 pop（） 和 shift（） 一次只移除一个元素。

What will be the output of the following code?
接下来代码的输出会是什么？

```js
let arr = ["a", "b", "c", "d"];
let first = arr.shift();
let last = arr.pop();
console.log(first, last, arr);

"a" "d" ["b", "c"] 选这个
```

### 4、What Is the Difference Between One-Dimensional and Two-Dimensional Arrays?一、二维数组区别

In programming, arrays are fundamental data structures used to store collections of elements. Understanding the difference between one-dimensional and two-dimensional arrays is crucial for organizing and manipulating data effectively. Let's explore these concepts in a way that's easy for beginners to grasp.
在编程中，**数组是用于存储元素集合的基本数据结构**。

理解一维和二维数组的区别对于有效组织和作数据至关重要。让我们以一种让初学者容易理解的方式来探讨这些概念。

A one-dimensional array, often called an array, is like a single row of boxes. Imagine you have a line of storage lockers at a train station. Each locker can hold one item, and you can access any locker directly if you know its number.
一维数组，通常称为数组，就像一排一排方框。想象一下，你在火车站有一排储物柜。每个储物柜可以放一件物品，只要知道编号，就可以直接进入任何储物柜。

In programming terms, each item in a one-dimensional array is accessed using a single index. For example, in JavaScript, you might create and use a one-dimensional array like this:
**在编程术语中，一维数组中的每个项目都通过单一索引访问**。

例如，在 JavaScript 中，你可以创建并使用一个一维数组，如下：

```JS
let fruits = ["apple", "banana", "cherry", "date"];
console.log(fruits[2]); // "cherry"
```

Here, fruits is a one-dimensional array. You can think of it as a single row of fruit names. To access any fruit, you use one number (the index) inside square brackets.
这里， 水果是一个一维数组。你可以把它看作一排水果名称。要访问任何水果，你只需用一个数字（索引）在方括号内。

Now, let's move on to two-dimensional arrays. If a one-dimensional array is like a single row of lockers, a two-dimensional array is like a grid of lockers – multiple rows and columns. In programming, a two-dimensional array is essentially an array of arrays. It's used to represent data that has a natural grid-like structure, such as a chessboard, a spreadsheet, or pixels in an image.
现在，我们来谈谈二维数组。如果一维数组像一排储物柜，**那么二维数组就像一个网格——多行多列。在编程中，二维数组本质上是数组的数组**。它用于表示具有自然网格结构的数据，如棋盘、电子表格或图像中的像素。

o access an element in a two-dimensional array, you need two indices: one for the row and one for the column. Here's an example of how you might create and use a two-dimensional array in JavaScript:
要访问二维数组中的元素，你需要两个索引：**一个用于行，一个用于列**。这里有一个示例，说明你如何在 JavaScript 中创建和使用二维数组：

```JS
let chessboard = [
    ["R", "N", "B", "Q", "K", "B", "N", "R"],
    ["P", "P", "P", "P", "P", "P", "P", "P"],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    ["p", "p", "p", "p", "p", "p", "p", "p"],
    ["r", "n", "b", "q", "k", "b", "n", "r"]
];

console.log(chessboard[0][3]); // "Q"
```

In this example, chessboard is a two-dimensional array representing a chess game's initial setup. To access the queen (Q) in the top row, we use two indices: [0][3]. The first index, 0, selects the first row, and the second index, 3, selects the fourth column in that row.
在这个例子中， **棋盘是一个二维数组，代表国际象棋局的初始设置。要访问顶排的皇后（Q），我们使用两个索引：[0][3]。 第一个索引 0 选择第一行，第二个索引 3 选择该行的第四列**。

The key difference between one-dimensional and two-dimensional arrays lies in how you access and organize the data. One-dimensional arrays use a single index and are suitable for linear data like lists or sequences. Two-dimensional arrays use two indices and are ideal for grid-like data structures.
**一维和二维数组的关键区别在于你如何访问和组织数据。一维数组使用单一索引，适用于线性数据如列表或序列**。**二维数组使用两个索引，非常适合网格状数据结构**。

It's worth noting that in JavaScript, two-dimensional arrays are actually arrays of arrays. This means each element of the outer array is itself an array. This nested structure allows for great flexibility but also requires careful handling to avoid errors.
值得注意的是，在 JavaScript 中，二维数组实际上是数组的数组。这意味着外层数组的每个元素本身就是一个数组。这种嵌套结构提供了极大的灵活性，但也需要谨慎作以避免错误。

**值得注意的是，在 JavaScript 中，**

**二维数组实际上是数组的数组。这意味着外层数组的每个元素本身就是一个数组**

As you progress in your programming journey, you'll find that choosing between one-dimensional and two-dimensional arrays depends on the nature of your data and how you need to manipulate it.
随着编程的进展，你会发现选择一维和二维数组取决于数据的性质以及你需要如何作它。

One-dimensional arrays are simpler and sufficient for many tasks, while two-dimensional arrays become invaluable when dealing with more complex, structured data.
一维数组更简单且足以应对许多任务，而二维数组在处理更复杂、结构化数据时尤为宝贵。

**two-dimensional arrays are actually arrays of arrays**

### 5、What Is Array Destructuring数组解构, and How Does It Work?

Array destructuring is a feature in JavaScript that allows you to extract values from arrays and assign them to variables in a more concise and readable way. It provides a convenient syntax for unpacking array elements into distinct variables.
**数组解构是 JavaScript 中的一项功能，允许你从数组中提取数值，并以更简洁易读的方式将它们分配给变量**。

**它提供了一种方便的语法，用于将数组元素解包为不同的变量**。

This technique is particularly useful when working with arrays and functions that return multiple values. Here is an example of using array destructuring:
该技术在处理返回多个值的数组和函数时尤其有用。以下是使用数组结构化的一个示例：

```JS
let fruits = ["apple", "banana", "orange"];

let [first, second, third] = fruits;

console.log(first);  // "apple"
console.log(second); // "banana"
console.log(third);  // "orange"
```

In this example, we have an array called fruits with three elements. Using array destructuring, we assign the first element to the variable first, the second element to second, and the third element to third. This allows us to easily access individual elements of the array without using index notation.
在这个例子中，我们有一个称为 fruits 的数组，包含三个元素。**通过数组解构，我们将第一个元素分配给first变量， 第二个元素给second，第三个元素给third**。 这使我们能够在不使用索引符号的情况下轻松访问数组的单个元素。

Here is what it would look like if you accessed each of those elements by their index instead of using array destructuring:
如果你通过索引访问这些元素，而不是使用数组结构化，会是这样的情况：

```JS
const fruits = ["apple", "banana", "orange"];

const first = fruits[0];
const second = fruits[1];
const third = fruits[2];

console.log(first); // "apple"
console.log(second); // "banana"
console.log(third); // "orange"
```

Array destructuring also allows you to skip elements you're not interested in by using commas. For instance:
数组结构化还允许你通过逗号跳过不感兴趣的元素。例如：

```JS
let colors = ["red", "green", "blue", "yellow"];
let [firstColor, , thirdColor] = colors;

console.log(firstColor); // "red"
console.log(thirdColor); // "blue"
```

In this example, we skip the second element of the colors array by using an extra comma. This assigns red to firstColor and blue to thirdColor, effectively ignoring green.
**在这个例子中，我们通过使用额外的逗号跳过了颜色数组的第二个元素。这会将红色分配给第一色 ， 蓝色分配给第三色 ，实际上忽略了绿色** 。

Another powerful feature of array destructuring is the ability to use default values. If the array has fewer elements than the variables you're trying to assign, you can provide default values:
**数组结构化的另一个强大特性是可以使用默认值**。**如果数组的元素数少于你想分配的变量，你可以提供默认值**：

```JS
let numbers = [1, 2];
let [a, b, c = 3] = numbers;

console.log(a); // 1
console.log(b); // 2
console.log(c); // 3
```

Here, we assign default value 3 to c because the numbers array doesn't have a third element.
这里，我们给 c 赋予默认值 3，因为数字数组没有第三个元素。

Now, let's discuss the rest syntax, denoted by three dots (...). It allows you to capture the remaining elements of an array that haven’t been destructured into a new array. Here's how it works:
现在，让我们讨论一下剩余语法，**用三个点表示（...）。它允许你捕捉尚未被分解成新数组的剩余元素。工作原理如下**：

```JS
let fruits = ["apple", "banana", "orange", "mango", "kiwi"];
let [first, second, ...rest] = fruits;//let[first,second,...rest] = fruits

console.log(first);  // "apple"
console.log(second); // "banana"
console.log(rest);   // ["orange", "mango", "kiwi"]
```

In this example, first and second capture the first two elements of the fruits array, and rest captures all remaining elements as a new array. The rest syntax must be the last element in the destructuring pattern.
在此示例中， 第一和第二捕获果实数组的前两个元素， 剩余部分捕获所有剩余元素作为新数组。剩余语法必须是结构化模式中的最后一个元素。

Array destructuring is a powerful feature that can make your code more concise and easier to read. It's especially useful when working with arrays, and when you need to extract specific elements from an array.
数组结构化是一个强大的功能，可以让你的代码更简洁、更易阅读。在处理数组时，以及需要从数组中提取特定元素时，它尤其有用。

What will be the output of the following code?
接下来代码的输出会是什么？

```js
let numbers = [1, 2, 3, 4, 5];
let [a, , b, ...rest] = numbers;
console.log(a, b, rest);
1 2 [3, 4, 5]
1 3 [4, 5]选择这个
1 2 [4, 5]
1 3 [2, 4, 5]
```

What will be the output of the following code?
接下来代码的输出会是什么？

```js
let fruits = ["apple", "banana", "orange", "grape"];
let [first, ...rest, last] = fruits;//This will throw a SyntaxError.语法错误
console.log(first, rest, last);

```

### 6、How Can You Use String and Array Methods to Reverse a String?反转字符串split() reverse() join()

Reversing a string is a common programming task that can be accomplished in JavaScript using a combination of string and array methods. The process involves three main steps:
**反转字符串是 JavaScript 中常用的编程任务，可以通过字符串和数组方法的组合完成**。该过程包括三个主要步骤：

- Splitting the string into an array of characters.
  **1、将字符串拆分为多个字符数组。**split

- Reversing the array. 

  **2、反转阵列。**reverse

- Joining the characters back into a string.
  **3、把角色重新串成一串。**join

Let's explore each of these steps using the split(), reverse(), and join() methods.
让我们用 **split（）、reverse（） 和 join（）** 方法来探索这些步骤。

The first step in reversing a string is to convert it into an array of individual characters. We can do this using the split() method. The split() method divides a string into an array of substrings and specifies where each split should happen based on a given separator. If no separator is provided, the method returns an array containing the original string as a single element. Examples of common separators include:
反转字符串的第一步是将其转换为单个字符数组。我们可以使用 split（） 方法来实现这一过程。

**split（）** 方法**将字符串划分为子字符串数组**，并**根据给定的分隔符指定每次分割的位置**。

**如果没有提供分隔符，该方法会返回一个包含原始字符串的数组**，**作为单一元素**。常见分隔符的例子包括：

- An empty string (""), which splits the string into individual characters.
  **一个空字符串（“”），将字符串拆分为单个字符**。
- A single space (" "), which splits the string wherever spaces occur.
  **一个空格（“ ”），将字符串中出现空格的地方分开**。
- A dash ("-"), which splits the string at each dash.
  **一个破折号（“-”），在每个破折号处分开字符串**。

Here's an example of using the split method to create an array of characters:
这里有一个使用拆分方法创建字符数组的示例：

```JS
let str = "hello";
let charArray = str.split("");//选择哪种拆分方式（“”）（“ ”）("-"),
console.log(charArray); // ["h", "e", "l", "l", "o"]
```

In this example, we use split("") (with an empty string pass to it) to convert the string hello into an array of its individual characters. Once we have an array of characters, we can use the reverse() method to reverse the order of elements in the array.
在这个例子中，我们使用 split（“”）**（ 字符串传递为空）将字符串 hello 转换为其单个字符的数组**。一旦有了字符数组，我们可以使用 reverse（） 方法反转数组中元素的顺序。

The reverse() method is an array method that reverses an array in place. This means it modifies the original array rather than creating a new one. Here's how we can use it:
**reverse（） 方法是一种原地数组方法**。**这意味着它修改的是原始数组，而不是创建一个新的数组**。

以下是我们可以如何使用它的方法：

```JS
let charArray = ["h", "e", "l", "l", "o"];
charArray.reverse();
console.log(charArray); // ["o", "l", "l", "e", "h"]
```

In this example, reverse() changes the order of elements in charArray, reversing it from ["h", "e", "l", "l", "o"] to ["o", "l", "l", "e", "h"].
在此示例中，reverse（） 改变了字符数组中元素的顺序，将 [“h”， “e”、“l”、“l”， “o”] 反转为 [“o”， “l”， “l”， “e”， “h”]。

The final step is to convert the reversed array of characters back into a string. We can accomplish this using the join() method. The join() method creates and returns a new string by concatenating all of the elements in an array, separated by a specified separator string. If you want to join the characters without any separator, you can use an empty string as the argument. Here's an example:
最后一步是将反向数组字符转换回字符串。我们可以通过 join（） 方法实现这一点。join（） 方法通过将数组中的所有元素串接，并用指定的分隔符字符串分隔，创建并返回新字符串。如果你想连接没有分隔符的字符，可以使用空字符串作为参数。这里有一个例子：

```JS
let reversedArray = ["o", "l", "l", "e", "h"];
let reversedString = reversedArray.join("");
console.log(reversedString); // "olleh"
```

In this example, join("") (with an empty string pass to it as an argument) combines all the characters in the array into a single string without any separator between them.
在这个例子中，join（“”）（ 参数是空字符串传递）将数组中的所有字符合并为一个字符串，且之间没有分隔符。

Remember that strings in JavaScript are immutable, which means you can't directly reverse a string by modifying it. That's why we need to convert it to an array, reverse the array, and then convert it back to a string. This combination of string and array methods provides a powerful and flexible way to manipulate strings in JavaScript.
**记住，JavaScript 中的字符串是不可变的，这意味着你不能通过修改字符串直接反转它。这就是为什么我们需要把它转换成数组，反转数组，然后再转换回字符串**。！！！

这种字符串和数组方法的结合为 JavaScript 中字符串作提供了强大且灵活的方式。

What will be the output of the following code?
接下来代码的输出会是什么？

```js
let str = "coding";
let reversed = str.split("").reverse().join("");//先拆分 再反转 再组合字符串gnidoc
console.log(reversed);
gnidoc//选择这个

```

```js
let word = "hello";
let chars = word.split("");
chars.reverse();
console.log(chars.join("-"));
o-l-l-e-h //选择这个

```

## 二、Test

### 1、※Shopping List

```JS
function getShoppingListMsg(arr) {
  	return `Current Shopping List: ${arr}`;
}
function getShoppingListMsg(arr){
	return "Current Shopping List: " + arr;
}
```



#### （1）JS

```
console.log("Grocery shopping list");

const shoppingList = [];

console.log("It will be nice to have some fruit to eat.");

shoppingList.push("Apples");

function getShoppingListMsg(arr) {
  return `Current Shopping List: ${arr}`;
}

console.log(getShoppingListMsg(shoppingList));

shoppingList.push("Grapes");
console.log(getShoppingListMsg(shoppingList));

console.log("It looks like we need to get some cooking oil.");

shoppingList.unshift("Vegetable Oil");
console.log(getShoppingListMsg(shoppingList));

shoppingList.push("Popcorn", "Beef Jerky", "Potato Chips");
console.log(getShoppingListMsg(shoppingList));

console.log("This looks like too much junk food.");

shoppingList.pop();
console.log(getShoppingListMsg(shoppingList));

console.log("It might be nice to get a dessert.");

shoppingList.unshift("Chocolate Cake");
console.log(getShoppingListMsg(shoppingList));

console.log("On second thought, maybe we should be more health conscious.");

shoppingList.shift();
shoppingList[0] = "Canola Oil";

console.log(getShoppingListMsg(shoppingList));
```

### 2、※Lunch Picker Program

#### （1）JS

```JS
let lunches = [];
let addLunchToEnd = (arr,str) => {
  arr.push(str);
  console.log(`${str} added to the end of the lunch menu.`);
  return arr;
}

let addLunchToStart = (arr,str) => {
  arr.unshift(str);
  console.log(`${str} added to the start of the lunch menu.`)
  return arr;
}

function removeLastLunch(arr){
  if(arr.length !== 0 ){
  let arrPop = arr.pop();
  console.log(`${arrPop} removed from the end of the lunch menu.`);
  } else {
    console.log("No lunches to remove.");
  }
  return arr;
}

let removeFirstLunch = (arr) => {
  if(arr.length !== 0){
    let arrShift = arr.shift();
    console.log(`${arrShift} removed from the start of the lunch menu.`);
  } else {
    console.log("No lunches to remove.");
  }
  return arr;
}

function getRandomLunch(arr){
  if(arr.length !== 0){
  let random = Math.floor(Math.random()*(arr.length));
  console.log(`Randomly selected lunch: ${arr[random]}`);
  } else {
    console.log("No lunches available.");
  }
}

function showLunchMenu(arr) {
  if (arr.length !== 0) {
    let arrToString = arr.join(", ");
    console.log(`Menu items: ${arrToString}`);
  } else {
    console.log("The menu is empty.");
  }
}
```

### 3、※Golf Score Translator

#### （1）JS

```JS
const names = ["Hole-in-one!", "Eagle", "Birdie", "Par", "Bogey", "Double Bogey", "Go Home!"];

function golfScore(par,strokes){
  if(strokes === 1){
    return names[0];
  } else if(strokes <= (par - 2)){
    return names[1];
  } else if(strokes == (par - 1)){
    return names[2];
  } else if(strokes == par){
    return names[3];
  } else if(strokes == (par + 1)){
    return names[4];
  } else if(strokes == (par +2)){
    return names[5];
  } else if(strokes >= (par + 3)){
    return names[6];
  }
}
console.log(golfScore(3,6));
```

## 三、Common Array Methods数组方法

### 1、indexOf 方法-索引

In JavaScript, the indexOf() method is useful for finding the first index of a specific element within an array. If the element cannot be found, then it will return -1. Here is the basic syntax:
在 JavaScript 中，indexOf（） 方法用于查找数组中特定元素的第一个索引。

**如果找不到该元素，则返回 -1。以下是基本语法**：

```js
array.indexOf(element, fromIndex)
```

element represents the value you want to search for within the array, and the fromIndex parameter is the position from which the search should start. The fromIndex parameter is optional. If fromIndex is not provided, the search starts from the beginning of the array. Let's look at an example:
**element 代表你想在数组中搜索的值，fromIndex 参数是搜索应从的位置开始。**fromIndex 参数是可选的。如果没有提供 fromIndex，搜索将从数组的开头开始。让我们来看一个示例：

```JS
let fruits = ["apple", "banana", "orange", "banana"];
let index = fruits.indexOf("banana");
console.log(index); // 1
```

In this example, we have an array fruits containing various fruit names. We use the indexOf() method to find the index of the string banana within the fruits array. Since banana is present at index 1, the method returns 1, which is stored in the index variable and logged to the console.
在这个例子中，我们有一个包含各种水果名称的水果数组。我们使用 indexOf（） 方法在水果数组中查找字符串 banana 的索引。由于 banana 位于索引 1，方法返回 1，并将其存储在索引变量中并记录到控制台。

If the element you're searching for is not found in the array, indexOf() returns -1. For example:
如果你搜索的元素在数组中找不到，indexOf（） 返回 -1。例如：

```JS
let fruits = ["apple", "banana", "orange"];
let index = fruits.indexOf("grape");
console.log(index); // -1
```

Here, we search for the string grape in the fruits array using indexOf(). Since grape is not present in the array, the method returns -1, which is stored in the index variable and logged to the console.
这里，我们使用 indexOf（） 在 fruits 数组中搜索字符串 grape。由于 grape 不在数组中，方法返回 -1，该值存储在索引变量中并记录到控制台。

If you want to start looking for an item after a specific index number, then you can pass a second argument like in this example:
如果你想在某个特定索引号之后开始寻找某个项，可以传递第二个参数，就像这个例子所示：

```JS
let colors = ["red", "green", "blue", "yellow", "green"];
let index = colors.indexOf("green", 3);
console.log(index); // 4
```

In this example, the search does not start from the start of an array, rather it starts from the index number 3 which is yellow and gets the output of 4.
在这个例子中，搜索不是从数组的起始点开始，而是从索引 3（ 黄色 ）开始，输出为 4。

```JS
let colors = ["red", "green", "blue", "yellow", "green"];
let index = colors.indexOf("green", 1);
console.log(index);// 1

let colors = ["red", "green", "blue", "yellow", "green"];
let index = colors.indexOf("green", 2);
console.log(index);// 4
```

### 2、splice（）

**How Do You Add and Remove Elements from the Middle of an Array?**
**如何添加和移除数组中间的元素？**

The splice() method in JavaScript is a powerful way for modifying arrays. It allows you to add or remove elements from any position in an array, including the middle. The return value for the splice() method will be an array of the items removed from the array. If nothing was removed, then an empty array will be returned.
**JavaScript 中的 splice（） 方法是一种强大的修改数组方式。它允许你从数组中任意位置添加或移除元素，包括中间位置**。

**splice（） 方法的返回值将是从数组中移除的项组成的数组**。

如果没有移除任何内容，则返回一个空数组。

It is important to note that this method will mutate the original array, modifying it in place rather than creating a new array. This is something to be aware of when working with splice(). Here is the basic syntax:
**需要注意的是，这种方法会原地修改原始数组，而不是创建新数组**。

在使用 splice（） 时，这一点需要注意。以下是基本语法：

```js
array.splice(startIndex, itemsToRemove, item1, item2)
```

startIndex specifies the index at which to begin modifying the array, while itemsToRemove is an optional parameter indicating how many elements to remove. If itemsToRemove is omitted, splice() will remove all elements from startIndex to the end of the array. The subsequent parameters (item1, item2, and so on) are the elements to be added to the array, beginning at the start index.
**startIndex 指定从哪个索引开始修改数组，而 itemsToRemove 是一个可选参数，指示需要移除多少元素**。

**如果 itemsToRemove 被省略，splice（） 会从 startIndex 移除数组末尾的所有元素**。

**后续参数（item1、item2 等）是从起始索引开始要添加到数组的元素**。

Let's start with an example of removing elements from the middle of an array:
让我们先从数组中间移除元素的例子开始：

```JS
let fruits = ["apple", "banana", "orange", "mango", "kiwi"];
let removed = fruits.splice(2, 2);// 从index=2开始 orange 移除两个 orange和 mango

console.log(fruits);  // ["apple", "banana", "kiwi"]
console.log(removed); // ["orange", "mango"]
```

In this example, splice(2, 2) starts at index 2 and removes 2 elements. The modified array will now consist of only apple, banana, and kiwi. Now, let's look at how to add elements to the middle of an array:
**在这个例子中， splice（2， 2） 从索引 2 开始，移除两个元素**。

修改后的阵列将仅由苹果 、 香蕉和猕猴桃组成。现在，让我们看看如何在数组中间添加元素：

```JS
let colors = ["red", "green", "blue"];

// 从index=1开始green，Remove 0个 然后添加（item） yellow 和 purple到数组中
colors.splice(1, 0, "yellow", "purple");
console.log(colors); // ["red", "yellow", "purple", "green", "blue"]
```

Here, splice(1, 0, "yellow", "purple") starts at index 1, removes 0 elements, and inserts yellow and purple. The second parameter (0) means no elements are removed before insertion. You can also use splice() to simultaneously remove and add elements:
这里，从索引 1 开始， splice(1, 0, "yellow", "purple") 去除 0 个元素，插入黄色和紫色 。第二个参数（0）表示插入前不移除任何元素。你也可以用 splice（） 来同时移除和添加元素：

```JS
let numbers = [1, 2, 3, 4, 5];
numbers.splice(1, 2, 6, 7, 8);// 去掉23 增加 678 最后结果=>1 678 45

console.log(numbers); // [1, 6, 7, 8, 4, 5]
```

In this case, splice(1, 2, 6, 7, 8) starts at index 1, removes 2 elements (2 and 3), and inserts 6, 7, and 8. If you need to keep the original array unchanged, you should create a copy before using splice():
在这种情况下， 拼接（1， 2， 6， 7， 8） 从索引 1 开始，移除两个元素（2 和 3），并插入 6、7 和 8。如果你需要保持原始数组不变，应该先创建一个副本再使用 splice（）：

```JS
let original = [1, 2, 3, 4, 5];
let copy = [...original];// 是let copy = [...original] 而不是let copy = original;
copy.splice(2, 1, 6);

console.log(original); // [1, 2, 3, 4, 5]
console.log(copy);     // [1, 2, 6, 4, 5]
```

##### ※注意

问题如下：为什么不能用let copy = original;

```JS
let original = [1, 2, 3, 4, 5];
let copy = [...original]; //正确做法：创建新数组，复制所有元素
// let copy = original;  // 错误做法：浅拷贝（引用复制）copy 和 original 指向同一个数组
copy.splice(2, 1, 6);

console.log(original); // [1, 2, 3, 4, 5]
console.log(copy);     // [1, 2, 6, 4, 5]
```

**如果用 let copy = original;，这是浅拷贝（引用复制），不是深拷贝，两个变量指向同一个数组**。

text

```
情况1（错误）：
original ──────> [1, 2, 3, 4, 5] <────── copy
              两个变量引用同一个数组

情况2（正确）：
original ──────> [1, 2, 3, 4, 5]
copy     ──────> [1, 2, 3, 4, 5]  ← 这是全新的数组
```

```JS
javascript
// 1. 扩展运算符（最常用）
let copy1 = [...original];

// 2. Array.from()
let copy2 = Array.from(original);

// 3. slice()
let copy3 = original.slice();

// 4. concat()
let copy4 = [].concat(original);

// 对于多层嵌套数组（需要深拷贝）
let nested = [[1, 2], [3, 4]];
let shallowCopy = [...nested];  // 只拷贝第一层
let deepCopy = JSON.parse(JSON.stringify(nested));  // 完全深拷贝
```

In this example, to create a copy of the original array without modifying it, we use the spread operator (...). The spread operator will create a shallow copy of the elements of the original array into a new array. You will learn more about this in future lessons.
在这个例子中，为了创建原始数组的副本而不修改它，我们使用扩散算子（...）。扩散算符会将原数组的元素浅层复制到一个新数组中。你将在未来的课程中学到更多相关内容。

When we use copy.splice(2, 1, 6), it modifies the copy array by removing the element at index 2 (which is 3) and inserting the new element 6 at that position.
当我们使用 copy.splice（2， 1， 6） 时，它通过移除索引 2（即 3）的元素，并在该位置插入新的元素 6 来修改复制数组。

One common use case for splice() is to remove a single element from an array when you know its index:
**splice（） 的一个常见用例是，当你知道某个元素的索引时，可以从数组中移除单个元素：**

```JS
let fruits = ["apple", "banana", "orange", "mango"];
let indexToRemove = fruits.indexOf("orange");//这里indexToRemove = 2
if (indexToRemove !== -1) { //这里表示查找到了
    fruits.splice(indexToRemove, 1); //splice(2,1)把索引为2的删掉，就删掉了orange
}

console.log(fruits); // ["apple", "banana", "mango"]
```

In this example, we first use the indexOf() method to find the index of the element orange in the fruits array. The indexOf() method returns the index of the first occurrence of the given element or -1 if the element is not found in the array.
在这个例子中，我们首先使用 indexOf（） 方法来查找 fruits 数组中元素 orange 的索引。indexOf（） 方法返回给定元素首次出现的索引，若元素未在数组中则返回 -1。

We then compare indexToRemove with -1 to ensure that the element exists in the array before attempting to remove it. If indexToRemove is not equal to -1 (meaning the element is found), we use splice() to remove one element starting from the indexToRemove position.
然后我们将 indexToRemove 与 -1 进行比较，以确保该元素在数组中存在，然后再尝试移除。如果 indexToRemove 不等于 -1（表示找到该元素），我们使用 splice（） 从索引 ToRemove 位置开始移除一个元素。

You can also use splice() to clear an array by removing all elements:
你也可以使用 splice（） 清除数组，移除所有元素：

```JS
let array = [1, 2, 3, 4, 5];
array.splice(0);//从index=0开始也就是第一个，没有indexToRemove参数表示从索引开始往后全部删除

console.log(array); // []
```

While splice() is powerful, it's worth noting that for very large arrays, it can be less efficient than other methods, especially when modifying the beginning of the array. This is because splice() may need to shift all subsequent elements. In such cases, if you're only adding or removing elements at the end of the array, methods like push(), pop(), unshift(), and shift() might be more appropriate.
**虽然 splice（） 功能强大，但值得注意的是，对于非常大的数组，尤其是在修改数组开头时，它可能比其他方法效率低**。

**这是因为 splice（） 可能需要移动所有后续元素**。

**在这种情况下，如果你只在数组末尾添加或移除元素，像 push（）、pop（）、unshift（） 和 shift（）这样的方法可能更合适**。

In conclusion, the splice() method is a versatile way for modifying arrays in JavaScript. It allows for precise control over adding and removing elements from any position in an array. Understanding how to use splice() effectively can greatly enhance your ability to manipulate arrays in your JavaScript code.
**总之，splice（） 方法是一种在 JavaScript 中修改数组的多功能方法**。

**它允许精确控制数组中任意位置的添加和移除元素**。

了解如何有效使用 splice（） 可以大大提升你在 JavaScript 代码中作数组的能力。

```JS
let arr = [1, 2, 3, 4, 5];
arr.splice(2, 0, 6, 7);
console.log(arr);

[1, 2, 6, 7, 3, 4, 5]
```

### 3、includes()

**How Can You Check if an Array Contains a Certain Value?** 

**如何检查一个数组是否包含某个值？**

In JavaScript, the includes() method is a simple and efficient way to check if an array contains a specific value. This method returns a boolean value: true if the array contains the specified element, and false otherwise.
在 JavaScript 中，includes（） 方法是一种简单高效的方法，用于检查数组是否包含特定值。

**该方法返回一个布尔值**：**当数组包含指定元素时为真 ，否则为假** 。

The includes() method is particularly useful when you need to quickly verify the presence of an element in an array without needing to know its exact position. Let's start with an example of how to use the includes() method:
includes（） 方法尤其适用于需要快速验证元素在数组中的存在，而不需要知道其确切位置。让我们先从一个使用 includes（） 方法的示例开始：

```JS
let fruits = ["apple", "banana", "orange", "mango"];
console.log(fruits.includes("banana")); // true
console.log(fruits.includes("grape"));  // false
```

In this example, we have an array of fruits. We use the includes() method to check if banana is in the array. It returns true because banana is indeed present. We then check for grape, which returns false because it's not in the array.
在这个例子中，我们有一组水果。我们使用 includes（） 方法检查香蕉是否在数组中。这会成为真 ，因为香蕉确实存在。然后我们检查 grape，结果是 false，因为它不在数组中。

The includes() method is case-sensitive when dealing with strings. This means that Banana with a capital B and banana with all lowercase letters are considered different values. Here's an example that illustrates this:
**includes（） 方法在处理字符串时具有大小写区分**。这意味着大写 B 的香蕉和全小写字母的香蕉被视为不同的值。这里有一个例子说明这一点：

```JS
let fruits = ["apple", "banana", "orange"];
console.log(fruits.includes("banana")); // true
console.log(fruits.includes("Banana")); // false
```

In this case, banana (all in lowercase) is found in the array, but Banana (with the first letter capitalized) is not, so the second includes() call returns false.
在这种情况下，banana（全小写）在数组中被发现，但 Banana（第一个字母大写）不在，因此第二个 include（） 调用返回 false。

The includes() method can also accept an optional second parameter that specifies the position in the array to start the search. This is useful if you want to check for an element's presence in a specific part of the array. Here's how you can use this feature:
**includes（） 方法还可以接受可选的第二个参数，指定数组中开始搜索的位置**。

如果你想检查元素在数组特定区域的存在，这非常有用。以下是如何使用此功能的方法：

```JS
let numbers = [10, 20, 30, 40, 50, 30, 60];
console.log(numbers.includes(30, 3)); // true
console.log(numbers.includes(30, 4)); // true
```

For the first console.log, we are looking for the number 30 starting at index 3. In this case, there is a number 30 that appears after index 3, so the includes() method returns true.
第一个 console.log，我们寻找从指数 3 开始的数字 30。在这种情况下，索引 3 后面出现一个数字 30，includes（） 方法返回真 。

The same is true for the second console.log. We are looking for the number 30 starting at index 4. Since the number 30 does appear after that index, then it will return true.
第二 console.log 也是如此。我们正在寻找从指数 4 开始的数字 30。由于数字 30 确实出现在该索引后面，那么它会返回真 。

##### ※注意

It's worth noting that includes() uses the strict equality comparison (===), which means it can distinguish between different types. For example:
**值得注意的是，includes（） 使用严格等价比较（===）， 这意味着它可以区分不同的类型。例如：**

```JS
let mixedArray = [1, "2", 3, "4", 5];
console.log(mixedArray.includes(2));  // false
console.log(mixedArray.includes("2")); // true
```

In this case, the number 2 and the string "2" are considered different data types. So, the first console.log will return false, while the second console.log will return true.
在这种情况下，数字 2 和字符串 “2” 被视为不同的数据类型。因此，第一个 console.log 返回为假 ，而第二个 console.log 返回为真 。

The includes() method is a powerful tool for checking the presence of elements in arrays. It's simple to use, efficient, and can save you from writing more complex loops or conditions to search through arrays. Whether you're working with strings, numbers, or mixed data types, includes() provides a straightforward way to verify if a value exists in your array.
includes（） 方法是一个强大的工具，用于检查数组中元素的存在。它使用简单高效，还能帮你省去写更复杂的循环或条件来搜索数组。无论你处理的是字符串、数字还是混合数据类型，includes（） 都提供了一种直接的方式来验证数组中是否存在某个值。

### 4、concat() 与slice() 与[...] shallow copy浅层副本 

What Is a Shallow Copy of an Array, and What Are Some Ways to Create These Copies?

 **什么是Shallow Copy浅层数组副本？有哪些方法可以创建这些副本？**

A shallow copy of an array is a new array that has the same items as the original. If the array only contains primitive values like numbers or strings, the new array is completely separate. But if the array contains other arrays inside it, both the original and the copy have references to the same inner arrays. This means that if you change something inside a shared inner array, you will see that change in both arrays.
**浅层副本的数组是指包含与原始数组相同的新数组**。

**如果数组只包含原始值，如数字或字符串，则新数组是完全独立的**。

**但如果数组内部包含其他数组，原始和副本都引用相同的内部数组**。**这意味着如果你在共享的内部数组内部更改某些内容，你会在两个数组中看到相同的变化**。

Shallow copies are helpful when you need to modify the top-level structure, such as adding, removing, or reordering elements, without modifying the original array or the inner array.
**浅层复制在需要修改顶层结构时非常有用，比如添加、删除或重新排序元素，而不修改原始数组或内部数组**。

There are several methods for creating shallow copies of arrays, and we'll explore some of the most common ones: concat(), slice(), and the spread operator.
**创建浅层数组的方法有多种，我们将探讨一些最常见的方法：concat（）、slice（） 和扩散算子**。

Let's start with the concat() method. This method creates a new array by merging two or more arrays. When used with a single array, it effectively creates a shallow copy. Here's an example:
我们先从 concat（） 方法说起。该方法通过合并两个或多个数组创建新数组。当与单一数组一起使用时，实际上会创建一个浅层副本。举个例子：

```JS
const originalArray = [1, 2, 3];
const copyArray = [].concat(originalArray);

console.log(copyArray); // [1, 2, 3]
console.log(copyArray === originalArray); // false //这表示他们两个数组引用的并不是同一个，而是两个单独的数组
```

In this example, we are using the concat() method to concatenate an empty array to the originalArray. This will create a new array that is a shallow copy of originalArray.
在这个例子中，**我们使用 concat（） 方法将一个empty array 空数组连接到 originalArray**。

**这会创建一个新的数组，它是 originalArray 的浅表副本**。

The copyArray contains the same elements as originalArray, but it is a different array object, which is why the strict equality check (===) returns false.
**copyArray 包含与 originalArray 相同的元素，但它是不同的数组对象，这也是严格等式检查 （===） 返回 false 的原因**。

Another method to create a shallow copy is the slice() method. When called without arguments, slice() returns a shallow copy of the entire array. Here's how it works:
另一种创建浅副本的方法是 slice（）方法。**当无参数调用时，slice（） 返回整个数组的浅层副本**。具体流程如下：

```JS
const originalArray = [1, 2, 3];
const copyArray = originalArray.slice();

console.log(copyArray); // [1, 2, 3]
console.log(copyArray === originalArray); // false
```

In this case, originalArray.slice() creates a new array that is a shallow copy of originalArray. Again, the copyArray contains the same elements but is a different array object.
在这种情况下，**originalArray.slice（） 创建一个新的数组new array，它是 originalArray 的浅层复制**。**同样，copyArray 包含相同的元素，但属于不同的数组对象**。

The spread operator (...), introduced in ES6, provides another concise way to create shallow copies of arrays. Here's an example:
扩展算子（...），在 ES6 中引入，**提供了另一种简洁的方式来创建数组的浅副本。举个例子**：

```JS
const originalArray = [1, 2, 3];
const copyArray = [...originalArray];

console.log(copyArray); // [1, 2, 3]
console.log(copyArray === originalArray); // false
```

The spread operator (...) spreads the elements of originalArray into a new array, effectively creating a shallow copy. It's important to note that all these methods create new array objects, which means you can modify the copy without affecting the original array. For example:
**spread 算子（...）将 originalArray 的元素扩展到一个新的数组中，实际上创建一个浅层副本**。

需要注意的是，这些方法都会创建新的数组对象，这意味着你可以修改副本而不会影响原始数组。例如：

```JS
const originalArray = [1, 2, 3];
const copyArray = [...originalArray];

copyArray.push(4);
console.log(originalArray); // [1, 2, 3]
console.log(copyArray);     // [1, 2, 3, 4]
```

In this example, adding an element to copyArray doesn't affect originalArray.
在这个例子中，向 copyArray 添加元素不会影响 originalArray。

In summary, shallow copies of arrays can be easily created using methods like concat(), slice(), or the spread operator. These methods are useful for creating new arrays that can be manipulated independently of the original array.
总之，浅层数组副本可以通过 concat（）、slice（） 或扩散算符等方法轻松创建。这些方法有助于创建可以独立于原数组作的新数组。

What will be the output of the following code?
接下来代码的输出会是什么？

```js
const arr1 = [1, 2, 3];
const arr2 = arr1.slice();
arr2.push(4);
console.log(arr1, arr2);
※[1, 2, 3] [1, 2, 3, 4]※
[1, 2, 3, 4] [1, 2, 3, 4]
[1, 2, 3] [1, 2, 3]
```



What will be the output of the following code?
接下来代码的输出会是什么？

```js
const fruits = ["apple", "banana", "orange"];
const fruitsCopy = [...fruits];
console.log(fruitsCopy.length);
0
2
※3※
undefined
```

What will be the output of the following code?
接下来代码的输出会是什么？

```js
const arr1 = [1, 2, 3];
const arr2 = [].concat(arr1);
console.log(arr1 === arr2);
true
※false※
undefined
```