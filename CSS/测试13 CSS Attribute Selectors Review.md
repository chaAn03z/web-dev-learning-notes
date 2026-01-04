# 测试13 CSS Attribute Selectors Review

## 一、Review

###  1、Working with Different Attribute Selectors and Links 使用不同的属性选择器和链接

- **Definition**: The attribute selector allows you to target HTML elements based on their attributes like the href or title attributes.
  **定义** ： **属性选择器允许你根据 HTML 元素的属性（如 href 或标题属性）来定位 HTML 元素**。

```css
a[href] {
  color: blue;
  text-decoration: underline;
}
```

- **title Attribute**: This attribute provides additional information about an element. Here is how you can target links with the title attribute:
  **title 属性** ：该属性提供关于元素的额外信息。以下是你如何针对带有标题属性的链接进行定位的方法：

```css
a[title] {
  font-weight: bold;
  text-decoration: none;
}
```

- **Combine selectors to match links that have both href and title attributes**: Combines multiple attribute selectors.
  **组合选择器以匹配同时具有 href 和 title 属性的链接** ：合并多个属性选择器。

```css
a[href][title] {
  color: green;
}
```

- **Match a single word within a space-separated list**: Targets links that have a specific class word.
  **在空格分隔列表中匹配单个单词** ：针对具有特定类别单词的链接。

```css
a[class~="primary"] {~~~~~
  color: red;
  font-weight: bold;
}
```

- **Match values that start with a specific prefix**: Targets links starting with https://.
  **匹配以特定前缀开头的值** ：目标链接以 https:// 开头。

```css
a[href^="https://"] {^^^^^^
  color: green;
  text-decoration: underline;
}
```

- **Match values that end with a specific suffix**: Targets links ending with .jpg.
  **匹配以特定后缀结尾的值** ：目标链接以 .jpg 结尾。

```css
a[href$=".jpg"] {$$$$$
  color: darkgreen;
  text-decoration: underline dotted;
}
```

- **Match values that contain a substring anywhere**: Targets links that contain https anywhere in the value.
  **匹配包含任意子字符串的值** ：目标是包含 HTTPS 的链接。

```css
a[href*="https"] {****
  color: teal;
}
```

- **Summary**: These patterns make it easy to consistently style links based on their attributes and values.
  **总结** ：这些模式使得基于链接的属性和数值来保持一致的样式变得容易。

### 2、Targeting Elements with the lang and data-lang Attribute 带有 lang 和 data-lang 属性的目标元素

- **lang Attribute**: This attribute is used in HTML to specify the language of the content within an element. You might want to style elements differently based on the language they are written in, especially on a multilingual website.
  **lang 属性** ：该属性用于 HTML 中指定元素内内容的语言。你可能需要根据元素的语言来设计不同的样式，尤其是在多语言网站上。

```css
p[lang="en"] {
  font-style: italic;
}
```

- **data-lang Attribute**: Custom data attributes like the data-lang attribute are commonly used to store additional information in elements, such as specifying the language used within a specific section of text. Here is how you can style elements based on the data-lang attribute:
  **data-lang 属性** ：自定义数据属性如 data-lang 属性常用于存储元素中的额外信息，例如指定文本特定部分中使用的语言。以下是基于 data-lang 属性为元素样式的方法：

```css
div[data-lang="fr"] {
  color: blue;
}
```

### 3、Working with the Attribute Selector, Ordered List Elements and the type Attribute 使用属性选择器、有序列表元素和类型属性

- **type Attribute**: When working with ordered lists in HTML, the type attribute allows you to specify the style of numbering used, such as numerical, alphabetical, or Roman numerals.
  **类型属性** ：在处理 HTML 中的有序列表时， 类型属性允许你指定使用的编号样式，如数字、字母或罗马数字。

```css
/*Example targeting uppercase alphabetical numbering*/
ol[type="A"] {
  color: purple;
  font-weight: bold;
}

/*Example targeting lowercase Roman numerals*/
ol[type="i"] {
  color: green;
}
```

## 二、Test

### 1、CSS Attribute Selectors Quiz CSS 属性选择器测验



- To pass the quiz, you must correctly answer at least 9 of the 10 questions below.
  要通过测验，你必须正确回答以下10个问题中的至少9个。

  - 1.

    What are CSS attribute selectors used for?
    CSS 属性选择器是用来做什么的？

    To apply styles to elements based on their tag name.
    根据标签名称为元素应用样式。

    To apply styles to elements based on their parent element.
    基于其父元素对元素应用样式。

    To apply styles to elements based on their attributes.
    根据元素属性应用样式。

    Correct! 正确！

    To apply styles to elements based on their class name.
    基于类名为元素应用样式。

  - 2.

    Which of the following will NOT be selected by this CSS selector?
    以下哪些内容不会被该 CSS 选择器选中？

    ```css
    [title~="flower"] {
      border: 5px solid yellow;
    }
    ```

    

    `<img src="img2.jpg" title="FLOWERS of flower" width="150" height="113"> `

    

    `<img src="img2.jpg" title="flowers" width="150" height="113"> `

    Correct! 正确！

    

    `<img src="img2.jpg" title="flower" width="150" height="113"> `

    

    `<img src="img1.jpg" title="clematis flower" width="150" height="113"> `

  - 3.

    Which CSS selector matches all `p` elements with a `lang` attribute set to `"fr"`?
    哪个 CSS 选择器匹配所有 `p` 元素，且 `lang` 属性设置为 `“fr”`？

    

    `p[lang="fr"] { color: blue; } `

    Correct! 正确！

    

    `p[lang=="fr"] { color: blue; } `

    

    `p[lang-="fr"] { color: blue; } `

    

    `p[lang~="fr"] { color: blue; } `

  - 4.

    Which CSS selector matches all `a` elements with an `href` attribute?
    哪个 CSS 选择器能`匹配所有带有 ``href` 属性的元素？

    

    `a[href~=""] { color: green; } `

    

    `a[href] { color: blue; } `

    Correct! 正确！

    

    `a(href) { color: green; } `

    

    `a { color: green; } `

  - 5.

    Which CSS selector matches all ordered lists with uppercase Roman numerals?
    哪个 CSS 选择器能匹配所有带有大写罗马数字的有序列表？

    

    `ol[type="i"] { border-color: black; } `

    

    `ol[type="I"] { border-color: black; } `

    Correct! 正确！

    

    `ol[type="a"] { border-color: black; } `

    

    `ol[type="A"] { border-color: black; } `

  - 6.

    What is the `data-lang` attribute commonly used for?
    `data-lang` 属性通常用于什么？

    To set the language of an element based on its parent element.
    基于其父元素设置元素的语言。

    To define the character encoding of the document.
    定义文档的字符编码。

    To apply styles to elements based on this custom data attribute.
    基于该自定义数据属性对元素应用样式。

    Correct! 正确！

    To specify the language of the document.
    具体说明文档的语言。

  - 7.

    Which CSS selector should you use to style `img` elements only if their `alt` attribute is equal to `"code"`?
    只有当 `alt` 属性等于 `“code”` 时，才应该用哪个 CSS 选择器来为 `img` 元素做样式？

    

    `img[alt*="code"] { border: 1px solid red; } `

    

    `img[alt="code"] { border: 1px solid red; } `

    Correct! 正确！

    

    `img[alt=="code"] { border: 1px solid red; } `

    

    `img[alt~="code"] { border: 1px solid red; } `

  - 8.

    Which CSS selector matches ordered lists with a numerical numbering type?
    哪个 CSS 选择器能匹配带有数字编号类型的有序列表？

    

    `ol[type="a"] { color: purple; } `

    

    `ol[type="I"] { color: purple; } `

    

    `ol[type="1"] { color: purple; } `

    Correct! 正确！

    

    `ol[type="i"] { color: purple; } `

  - 9.

    Which of the following CSS selectors would you use to style `a` elements with both `href` and `title` attributes?
    你会用以下哪种 CSS 选择器`来为元素`设计同时具有 `href` 和 `title` 属性的样式？

    

    `a[href] a[title] { text-decoration: underline dotted; } `

    

    `a[href][title] { text-decoration: underline dotted; } `

    Correct! 正确！

    

    `a[href].[title] { text-decoration: underline dotted; } `

    

    `a[href]a[title] { text-decoration: underline dotted; } `

  - 10.

    Which CSS selector would you use if you are developing a website for a restaurant and want to style all elements with the `menu-item` class that have a `data-special` attribute?
    如果你在为餐厅开发网站，并且想用菜单`项`类为所有带有 `data-special` 属性的元素做样式，你会用哪个 CSS 选择器？

    

    `[data-special="menu-item"] { background-color: blue; } `

    

    `.menu-item[data-special] { background-color: blue; } `

    Correct! 正确！

    

    `menu-item[data-special] { background-color: blue; } `

    

    `#menu-item[data-special] { background-color: blue; } `

  You have 10 out of 10 questions correct.
  你10题满分10题答对。

## 三、实践

### 1、Build a Book Inventory App建立图书库存应用

![image-20251225223629794](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251225223629794.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="utf-8">
  <title>Book Inventory</title>
  <link rel="stylesheet" href="styles.css">
</head>

<body>
  <h1>Book Inventory</h1>
  <table>
    <thead>
    <tr>
      <th>Title</th>
      <th>Author</th>
      <th>Category</th>
      <th>Status</th>
      <th>Rate</th>
    </tr>
    </thead>
    <tbody>
      <tr class="read">
        <th>Book A</th>
        <td>A</td>
        <td>A</td>
        <td><span class="status">Read</span></td>
        <td><span class="rate one">33%<span></span><span ></span><span ></span></span></td>
      </tr>


      <tr class="to-read">
        <th>Book B</th>
        <td>B</td>
        <td>B</td>
        <td><span class="status">To Read</span></td>
        <td><span class="rate">B<span></span><span></span><span></span></span></td>
      </tr>

      <tr class="in-progress">
        <th>Book C</th>
        <td>C</td>
        <td>C</td>
        <td><span class="status">In Progress</span></td>
        <td><span class="rate">C<span></span><span></span><span></span></span></td>
      </tr>

      <tr class="read">
        <th>Book D</th>
        <td>D</td>
        <td>D</td>
        <td><span class="status">Read</span></td>
        <td><span class="rate two">66%<span></span><span></span><span></span></span></td>
      </tr>
    </tbody>
  </table>
</body>

</html>
```



#### （2）CSS

```CSS
tr[class="read"]{
background-image:linear-gradient(to right,#f0f0a0,#e0e0e0);
}
tr[class="to-read"]{
background-image:linear-gradient(to right,#f0a0f0,#e0e0e0);
}
tr[class="in-progress"]{
  background-image:linear-gradient(to right,#a0f0f0,#e0e0e0)
}

span{
  display:inline-block;
}

tr[class="to-read"] span[class="status"]{
  border:2px solid red;
  background-image:linear-gradient(to right,pink,pink);
}

tr[class="read"] span[class="status"]{
  border:2px solid brown;
background-image:linear-gradient(to right,yellow,yellow);
}

tr[class='in-progress'] span[class="status"]{
  border:2px solid midnightblue;
  background-image:linear-gradient(to right,#a0a0f0,#a0a0f0)
}

span[class="status"],span[class^="rate"]{
  height:50px;
  width:120px;
  padding:5px;
}
span[class^="rate"]>span{
  border:2px double black;
  border-radius:5px;
  margin:5px;
  height:20px;
  width:40px;
  background-color:#f0f0e0;
}

span[class~="one"] *:first-of-type{
background-image:linear-gradient(to right,pink,pink)
}
span[class~="two"] *:nth-child(-n+2){
  background-image:linear-gradient(to right,pink,pink)
}

span[class~="three"] span{
  background-image:linear-gradient(to right,pink,pink)
}
```

