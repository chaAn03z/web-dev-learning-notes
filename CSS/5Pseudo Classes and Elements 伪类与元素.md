# 5Pseudo Classes and Elements 伪类与元素

## 一、Working with Pseudo-Classes and Pseudo-Elements in CSS在CSS处理伪类和伪元素

### 1、什么是伪类，它们是如何工作的？

Pseudo-classes are special CSS keywords that allow you to select an element based on its specific state or position. The element's state or position could include:
**伪类是特殊的 CSS 关键词，允许你根据元素的特定状态或位置选择它**。

该元素的状态或位置可能包括：

- When it's active. 
  **当它处于激活状态时。**
- When it's being hovered over by a mouse.
  **当鼠标悬停在上面时。**
- When it's the first child of a parent.
  **当是父母的第一个孩子时。**
- When it's the last child of a parent.
  **当那是父母的最后一个孩子时。**
- When a link has been visited.
  **当链接被访问时。**
- When it's disabled. 
  **禁用时。**

To use a pseudo-class, you add it to the selector by using a colon (:) followed by the name of the pseudo-class:
**使用伪类时，你通过冒号（：）加上伪类名称将其添加到选择器中**：

```css
selector:pseudo-class {
  /* CSS properties */
}
```

Let's see how you can use a pseudo-class to represent each of the states and positions we already mentioned.
让我们看看如何用伪类来表示我们已经提到的每个状态和位置。

The :active pseudo-class lets you select the active state of an element, like clicking on a button:
**：active 伪类允许你选择元素的激活状态，就像点击按钮一样**：

```CSS
<link rel="stylesheet" href="styles.css" />
<button>Example Button</button>

button:active {
  background: greenyellow;
}
```

The :hover pseudo-class defines the hover state of an element. An example would be hovering over a button or link:
：hover 伪类定义了元素的悬停状态。例如，鼠标悬停在按钮或链接上：

```CSS
a:hover {
  text-decoration: none;
  color: white;
  background: crimson;
}
```

The :first-child pseudo-class selects an element that is the first child of its parent element. Here's an example of targeting the first paragraph element in a div container:
**：first-child伪类选择的是其父元素的第一个子元素**。这里有一个针对 div 容器中第一段元素的目标示例：

```CSS
<link rel="stylesheet" href="styles.css" />
<div class="container">
  <p>first child</p>
  <p>second child</p>
  <p>third child</p>
  <p>last child</p>
</div>

.container p:first-child {
  background: lightcoral;
  padding: 0.4rem;
}
```

The first paragraph element in that div will receive the lightcoral background color and padding of 0.4rem on all four sides.
**该分区的第一段元素将获得lightcoral光珊瑚色背景色和四边 0.4rem 的填充 。**

The :last-child pseudo-class targets the last element that is the child of its parent. Here is an example of targeting the last paragraph element in the container div element:
**：last-child 伪类针对的是其父节点的最后一个子节点**。以下是针对 container div 元素最后一段元素的示例：

```CSS
.container p:last-child {
  background: lightcoral;
  padding: 0.4rem;
}
```

The :visited pseudo-class lets you style a link the user has already visited:
：visited 伪类允许你为用户已访问的链接进行样式：

The :disabled pseudo-class lets you style an interactive element in disabled mode:
:disabled 伪类允许你在禁用模式下样式化交互元素：

```css
button:disabled {
  background-color: lightgray;  
}
```

As you can see, pseudo-classes let you style elements based on user interactions, like hovering or visiting a link. This makes your website feel more interactive.
**如你所见，伪类允许你根据用户互动来样式元素，比如悬停或访问链接。这让你的网站感觉更具互动性**。

Apart from the pseudo-classes already mentioned, there are others like:
除了前面提到的伪类，还有其他类似的：

- `:focus`
- `:first-of-type`
- `:last-of-type`
- `:nth-of-type`
- `:modal`
- `:enabled`
- `:checked`
- `:required`, and more.

### 2、元素用户操作伪类有哪些例子？User action pseudo-classes

User feedback is a crucial element of web design. For instance, it's important for users to receive visual cues when they interact with elements on a website, such as hovering over a button or clicking a link. This feedback helps users understand the state of interactive elements, like indicating whether a link has been visited or not.
**用户反馈是网页设计中至关重要的元素**。

**例如，用户在与网站元素互动时，比如悬停在按钮上或点击链接时，接收视觉提示非常重要**。

**这些反馈帮助用户理解互动元素的状态，比如显示链接是否已被访问**。

User action pseudo-classes in CSS are special keywords that allow you to provide this kind of feedback without needing JavaScript or other programming languages.
**CSS 中的用户动作伪类是特殊关键词，允许你在不需要 JavaScript 或其他编程语言的情况下提供这种反馈**。

These pseudo-classes include :hover, :active, :focus, and :visited, among others. They enable you to change the appearance of elements based on user interactions, improving the overall user experience.
这些伪类包括 ：hover、：active、：focus 和 ：visited 等。**它们使你能够根据用户互动改变元素的外观，提升整体用户体验**。

Let's dive into some of the user action pseudo-classes we have and see how they work.
让我们深入探讨一些用户作伪类，看看它们的工作原理。

The :active pseudo-class applies styles when an element is activated by the user. For example, when the user clicks a button or a link, it provides immediate visual feedback, showing users that their actions are being recognized.
：active 伪类在用户激活元素时应用样式。例如，当用户点击按钮或链接时，系统会立即提供视觉反馈，向用户展示他们的行为被认可。

```CSS
a:active {
  color: crimson;
}
```

The :hover pseudo-class is triggered when a user hovers over an element with their mouse or other pointing device. Developers often use it to create visual feedback for buttons, links, or any element that should respond to user attention. Here's a button a user would hover over before clicking:
：hover 伪类是在用户用鼠标或其他指向装置悬停在元素上时触发的。开发者常用它来为按钮、链接或任何应响应用户注意力的元素创建视觉反馈。这里有一个用户点击前会悬停在上的按钮：

```
.btn:hover {
  background-color: darkgreen;
  color: white;
  cursor: pointer;
}
```

The :focus pseudo-class applies styles when an element gains focus, typically through keyboard navigation or when a user clicks into a form input. This is not just for feedback but also crucial for accessibility. It ensures that users who rely heavily on keyboards can easily identify which element they are interacting with.
：focus 伪类在元素获得焦点时应用样式，通常通过键盘导航或用户点击表单输入时。这不仅是为了收集反馈，更是对无障碍性至关重要。它确保了高度依赖键盘的用户能够轻松识别自己正在作的元素。

```css
input:focus {
  outline: 2px solid darkgreen;
  border-radius: 4px;
}
```

The :visited pseudo-class targets a link the user has visited. This can be useful for helping users distinguish between pages they have already visited and the ones they are yet to visit. Here is an example of changing the anchor text color to cyan when the link is visited:
：visited 伪类针对用户访问的链接。这有助于用户区分已访问的页面和尚未访问的页面。以下是访问链接时将锚文本颜色更改为青色的示例：

```CSs
a:visited {
  color: cyan;
}
```

The :checked pseudo-class in CSS allows you to style form elements such as checkboxes and radio buttons when they are selected (checked). This pseudo-class is useful for customizing the appearance of these elements to enhance user experience, even though browsers provide default styles for them.
**CSS 中的 ：checked 伪类允许你在选择（勾选）时对表单元素（如复选框和单选按钮）进行样式化**。该伪类适合自定义这些元素的外观以提升用户体验，尽管浏览器默认为它们提供样式。

```
.checkbox {
  appearance: none;
  width: 18px;
  height: 18px;
  border: 2px solid #ccc;
  border-radius: 4px;
  display: inline-block;
  position: relative;
  cursor: pointer;
  transition: all 0.25s ease;
  vertical-align: middle; 
}

.checkbox:hover {
  border-color: #888;
}

.checkbox:checked {
  background-color: #4caf50;
  border-color: #4caf50;
}

.checkbox:checked::after {
  content: "";
  position: absolute;
  left: 4px;
  top: 0px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.checkbox:focus {
  outline: 2px solid #90caf9;
  outline-offset: 2px;
}

```

In this example, we are using the appearance property set to none to remove the default styling applied by the browser to checkbox inputs. When the user checks the box, it will have a background color of green.
在这个例子中，**我们使用将appearance外观属性设置为 none 来移除浏览器对复选框输入应用的默认样式**。当用户勾选该框时，背景颜色为绿色 。

Other examples of action pseudo-classes are:
其他动作伪类的例子有：

- `:focus-within`: for applying styles to an element when it or any of its descendants have focus.
  `：focus-within`：**用于在元素或其后代拥有焦点时，对元素应用风格**。
- `:enabled`: for targeting form buttons or other elements that are currently enabled.
  `：enabled`：**用于定位表单按钮或其他当前启用的元素**。
- `:disabled`: for targeting form buttons or other elements that are disabled.
  `:disabled`：**用于锁定被禁用的表单按钮或其他元素**。
- `:target`: for applying styles to an element that is the target of a URL fragment (the part of a URL after the `#` symbol).
  `：target`：**用于将样式应用到 URL 片段（URL 中 `#符号之后`的部分）的目标元素**。

### 3、输入伪类有哪些例子？Input Pseudo-classes

The appearance and behavior of input elements matter when building web forms. A form with inputs that respond to user actions goes a long way in improving user experience, and it should not cause confusion or frustration.
**输入元素的外观和行为在构建网页表单时非常重要**。

**一个输入能响应用户作的表单，能极大提升用户体验，不应引起困惑或挫败感**。

CSS provides several input pseudo-classes that can make your forms more intuitive and user-friendly. Let's look at these pseudo-classes in detail.
**CSS 提供了多种input pseudo-classes 输入类，可以让你的表单更直观、更友好**。让我们详细看看这些伪职业。

The :focus pseudo-class allows you to target an input element when a user selects or clicks on it, drawing attention to the active input field. This helps users easily identify where they're currently typing:
：focus 伪类允许你在用户选择或点击输入元素时针对该元素进行定位，从而吸引注意力到当前的输入字段。这帮助用户轻松识别当前输入的位置：

```CSS
<link rel="stylesheet" href="styles.css" />
<form>
  <input type="text" />
</form>

input:focus {
  border: 2px solid crimson;
  outline: none;
}
```

As the name implies, the :hover pseudo-class is triggered when the user places the cursor over an element. It provides visual feedback before the user interacts with the input, effectively alerting them that the input is ready for action.
顾名思义，：hover 伪类在用户将光标放在元素上时触发。它在用户与输入互动前提供视觉反馈，有效地提醒用户输入已准备好作。

![image-20251212191410668](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212191410668.png)

```
input:hover {
  background-color: orange;
}
```

In the example above, the input element background changes to an orange color when the user hovers over it, letting them know that the field is ready for interaction.
在上述示例中，当用户将鼠标悬停在输入元素背景上时，背景会变成橙色，表示字段已准备好进行交互。

The :checked pseudo-class lets you style a radio button or checkbox differently when a user selects it. This way, the user can easily see which option they've chosen.
**：checked 伪类允许你在用户选择时对单选按钮或复选框进行不同的样式**。

这样，用户可以轻松看到自己选择了哪个选项。

Here is an example with a checkbox to agree to terms on a website.
这里有一个带有复选框的示例，用于同意网站上的条款。

NOTE: Some of the CSS in this example uses properties that haven't been covered yet. This is just to give you an idea of how to create a custom checkbox. You will learn how all of this works in future lessons and workshops.
注意：本例中的一些 CSS 使用了尚未涵盖的属性。这只是为了让你了解如何创建自定义复选框。你将在未来的课程和工作坊中学习这些工作原理。

![image-20251212191613973](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212191613973.png)

:required targets input elements that have the required attribute. It signals to the user that they must fill out the field to submit the form.
**：required 针对具有所需属性的输入元素。它向用户提示必须填写该字段以提交表格**。

Here is an example with a form that has some required input fields:
这里有一个包含一些必填字段的表单示例：

![image-20251212191655735](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212191655735.png)

```css
<link rel="stylesheet" href="styles.css" />
<form action="#">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" required />

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required />

  <label for="phone">Phone Number:</label>
  <input type="tel" id="phone" name="phone" />

  <button type="submit">Submit</button>
</form>

input:required {
  border: 2px solid orange;
}
```

When validating forms, you can use the :valid pseudo-class to style the input fields that meet the validation criteria, and :invalid to style the input fields that do not meet the criteria. Typically, you will use green for a valid input and red for an invalid input.
**在验证表单时，你可以用 ：valid 伪类来样式符合验证标准的输入字段**，

用 **：invalid 来样式不符合条件的输入字段**。通常，你会用绿色表示有效输入，红色表示无效输入。

Here is an example using the :valid pseudo-class:
这里有一个使用 ：valid 伪类的例子：

```
input:valid {
  border-color: green;
}
input:invalid {
  border-color: red;
}
```

The :disabled pseudo-class allows you to select and style input elements that are disabled. These elements have the disabled attribute, which prevents users from interacting with them. When an input is disabled, it cannot be clicked, focused, or edited.
:disabled 伪类允许你选择和样式禁用的输入元素。这些元素带有 disabled 属性，阻止用户与它们交互。当输入被禁用时，无法点击、聚焦或编辑。

```CSSS
.text-input:disabled {
  background-color: lightgray;
  cursor: not-allowed;
}
```

cursor: not-allowed;

![image-20251212192106717](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212192106717.png)

The cursor: not-allowed; CSS property value changes the appearance of the cursor to indicate that an action is not permitted.
光标：不允许;CSS 属性值会改变光标的外观，表示不允许执行该作。

When applied to an element, it shows a cursor with a circle-slash symbol (usually a circle with a diagonal line through it) to signal to users that the element is not interactive or cannot be clicked or interacted with.
当应用到元素上时，会显示一个带有圆圈斜杠符号的光标（通常是带有斜线的圆圈），以向用户提示该元素不可交互或无法点击或交互。

Here are some other examples of input pseudo-classes and what they do:
以下是输入伪类的其他例子及其作用：

- `:autofill`: applies styles to input fields that the browser automatically fills with saved data.
  `：autofill`：对输入字段应用样式，浏览器会自动填充保存数据。
- `:optional`: styles input elements that are not required and can be left empty.
  `：optional`： styles 输入元素不需要且可以留空。
- `:in-range` and `:out-of-range`: style elements based on whether their values are within or outside specified range constraints.
  ：`in-range` 和 `：out-ofrange`： 风格元素，基于其值是否在指定范围约束内或外。

### 4、位置伪类有哪些例子？Location Pseudo-classes

Location pseudo-classes are used for styling links and elements that are targeted within the current document. They offer a way to apply styles based on whether a link is visited or whether an element is currently in focus.
**位置伪类Location pseudo-classes用于当前文档中针对的链接和元素的样式**。

**它们提供了一种基于链接是否被访问或元素当前聚焦的样式应用方式**。

Examples of location pseudo-classes are:
位置伪类的例子包括：

- :link
- :visited
- :any-link
- :local-link
- :target

Let's take a deeper look at each of these pseudo-classes.
让我们更深入地看看这些伪职业。

The :link pseudo-class allows you to target all unvisited links on a webpage. You can use it to style links differently before the user clicks on them. For example, you might want to make all unvisited links blue or your website's primary color:
**：link 伪类允许你针对网页上所有未访问的链接进行定位**。

**你可以用它在用户点击链接前进行不同的样式**。例如，你可能想将所有未访问链接设置为蓝色，或者将你网站的主色设为：

```
a:link {
  color: magenta;
}
```

In this case, any link the user hasn't clicked yet will appear magenta. Once the user clicks the link, the :link style no longer applies, and the :visited pseudo-class takes over. The :visited pseudo-class comes into play after the user clicks the link, so you can use it to target links the user has already clicked.
**在这种情况下，用户还没点击的任何链接都会显示为品红色magenta**。

**一旦用户点击链接，：link 样式就不再适用，：visited 伪类接管。**

**：visited 伪类在用户点击链接后才会生效，所以你可以用它来定位用户已经点击过的链接**。

Here is an example of changing the visited link state to the color purple:
这里是一个将访问链接状态改为紫色的示例：

```CSS
a:visited {
  color: purple;
}
```

The :visited pseudo-class helps users distinguish between links they have visited and those they have not.
**：visited 伪类帮助用户区分他们访问过的链接和未访问的链接**。

The :any-link pseudo-class is a combination of the :link and :visited pseudo-classes. So it matches any anchor element with an href attribute, regardless of whether it's visited or not.
**:any-link 伪类是：link 和 ：visited 伪类的组合**。

**所以它匹配任何带有 href 属性的锚元素，无论是否被访问**。

Here is an example of changing the link color for the :any-link pseudo-class to crimson:
**以下是将 ：any-link 伪类链接颜色改为深红色的示例**：

```CSS
a:any-link {
  color: crimson;
}
```

The :local-link pseudo-class targets links that point to the same document. It can be useful when you want to differentiate internal links from external ones. Currently, no browser supports the :local-link pseudo-class.
**：local-link 伪类针对指向同一文档的链接**。

**当你想区分内部链接和外部链接时，它非常有用**。**目前，没有浏览器支持 ：local-link 伪类**。

The :target pseudo-class selects an element that matches the current URL fragment identifier, for example, #section1. It's very useful for pages with in-page navigation.
**：target 伪类选择与当前 URL 片段标识符匹配的元素，例如 #section1**。

**对于带有页面内导航的页面非常有用**。

Here's an HTML example that represents an in-page navigation. The CSS uses the :target pseudo-class to style the section that matches where the user navigates to:
这里有一个 HTML 示例，表示页面内导航。CSS 使用 ：target 伪类来样式与用户导航到的部分相匹配：

![image-20251212192723130](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212192723130.png)

```CSS
<link rel="stylesheet" href="styles.css" />
<nav id="table-of-contents">
  <ul>
    <li><a href="#section1">Introduction</a></li>
    <li><a href="#section2">Features</a></li>
  </ul>
</nav>

<section id="section1">
  <h2>Introduction</h2>
  <p>This is the introduction section.</p>
</section>

<section id="section2">
  <h2>Features</h2>
  <p>This section describes the features.</p>
</section>

section:target {
  background-color: green;
  border: 2px solid green;
  padding: 10px;
  outline:2px solid red;
}
```

When the user clicks on one of the navigation links, the background color for that respective section will change to green.
当用户点击导航链接时，该部分的背景颜色会变为绿色。

### 5、树结构伪类有哪些例子？Tree-structural Pseudo-classes

Tree-structural pseudo-classes allow you to target and style elements based on their position within the document tree. The document tree refers to the hierarchical structure of elements in an HTML document.
**树结构伪类允许你根据元素在文档树中的位置定位和样式**。

**文档树指的是 HTML 文档中元素的层级结构**。

Here is a list of tree-structural pseudo-classes:
以下是树结构伪类的列表：

- :root
- :empty
- :nth-child(n)
- :nth-last-child(n)
- :first-child
- :last-child
- :only-child
- :nth-of-type
- :first-of-type
- :last-of-type
- :only-of-type

Let's take a closer look at each of the tree-structural pseudo-classes, accompanied by examples.
让我们仔细看看每一个树结构伪类，并附上示例。

The :root pseudo-class is usually the root html element. It helps you target the highest level in the document so you can apply a common style to the entire document.
**：root 伪类通常是根 html 元素**。

**它帮助你针对文档中最高层级的目标，从而在整个文档中应用统一的风格**。

![image-20251212193104758](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212193104758.png)

```
<link rel="stylesheet" href="styles.css" />
<h1>Welcome to My Website</h1>
<p>This is a sample paragraph to demonstrate the :root pseudo-class.</p>

:root {
  background: black;
  color: aliceblue;
}
```

The :root pseudo-class is also commonly used in setting CSS variables:
**：root 伪类也常用于设置 CSS 变量**：

```CSS
:root {
  --main-font: 'Arial, sans-serif';
  --primary-color: blue; 
  --secondary-color: green; 
}
```

With CSS variables, you get to store values and reuse them in your stylesheet. You will learn more about these later on.
通过 CSS 变量，你可以存储数值并在样式表中重复使用。你以后会了解更多。

Empty elements, that is, elements with no children other than white space, are also included in the document tree. That's why there's an :empty pseudo-class to target empty elements. For example, this HTML code has two empty list items. With the :empty pseudo-class, you can style the empty list items differently:
**空元素Empty elements，即除了空白外没有子元素，也会包含在文档树中**。

**这就是为什么有一个 ：empty 伪类来针对空元素**。

**例如，这个 HTML 代码有两个空列表项。使用 ：empty 伪类，你可以对空列表项进行不同的样式**：

```CSS
<link rel="stylesheet" href="styles.css" />
<ul>
  <li>Item 1</li>
  <li></li> <!-- This list is empty -->
  <li>Item 2</li>
  <li></li> <!-- Another empty list -->
  <li>Item 3</li>
</ul>

:empty {
  background: black;
}
```

![image-20251212193445525](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212193445525.png)

The most practical thing to do with the empty list items is probably not displaying them at all:
对这些空列表项目最实际的处理方式可能是根本不显示它们：

![image-20251212193524835](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212193524835.png)

```CSS
:empty {
  display: none;
}
```

:nth-child(n) allows you to select elements based on their position within a parent, while :nth-last-child(n) enables you to select elements by counting from the end. The n can be a specific number or a keyword like odd or even. This is incredibly useful in styling table cells based on position: even and odd.
**：nth-child（n） 允许你根据元素在父节点中的位置选择元素**，

而 **：nth-last-child（n） 则允许你从结尾开始计数来选择元素**。

**n 可以是具体数字，也可以是奇数或偶数等关键词**。

**这在基于位置（偶数和奇数）样式表单元格时非常有用**。

```html
<link rel="stylesheet" href="styles.css" />
<table>
  <tr>
    <th>Item</th>
    <th>Price</th>
  </tr>
  <tr>
    <td>Apple</td>
    <td>$1.00</td>
  </tr>
  <tr>
    <td>Banana</td>
    <td>$0.50</td>
  </tr>
  <tr>
    <td>Orange</td>
    <td>$0.80</td>
  </tr>
</table>
```

![image-20251212193715280](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212193715280.png)

```CSS
th,
td {
  border: 1px solid lightgray;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: orangered;
}

tr:nth-child(odd) {
  background-color: lightgreen;
}
```

The :first-child, :last-child, and :only-child pseudo-classes all act on items within a parent container or the entire document.
**：first-child、：last-child 和 ：only-child 伪类都作用于父容器内的项目或整个文档**。

- `:first-child` selects the first element in a parent element or the document.
  **`：first-child` 选择父元素或文档中的第一个元素**。
- `:last-child` selects the last element in a parent element or the document.
  **`：last-child` 选择父元素或文档中的最后一个元素**。
- `:only-child` selects the only element in a parent element or the document.
  **`：only-child` 选择父元素或文档中唯一的元素**。

Using the :first-child and :last-child pseudo-classes will select both Item 1 and Item 3 in this example:
使用 ：first-child 和 ：last-child 伪类，会在此示例中同时选择项目 1 和 item 3：

![image-20251212193849454](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212193849454.png)

```CSS
li:first-child {
  background-color: orangered;
}

li:last-child {
  background-color: lightgreen;
}
```

If you have more unordered lists on the page, you have to be more specific with the selection:
如果你页面上有更多无序列表，你必须在选择上更加具体：

To show you how the :only-child pseudo-class works, here's an HTML example with two separate div elements. Using the :only-child pseudo-class ensures only the div element with a single child is selected:
为了演示 ：only-child 伪类的工作原理，这里有一个包含两个独立 div 元素的 HTML 示例。

**使用 ：only-child 伪类确保只选中带有单个子节点的 div 元素**：

![image-20251212194112970](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212194112970.png)

The :first-of-type and :last-of-type pseudo-classes select the first and last occurrence of a specific element type within its parent. They are useful for applying unique styles to the first or last instance of that element type among its siblings.
**:first-of-type和 :last-of-type的最后一个伪类选择了某一特定元素类型在其父类型中出现的第一个和最后一个。**

它们有助于对该元素类型的兄弟类型中的第一个或最后一个实例应用独特的样式。

In the example below, :first-of-type and :last-of-type applies to the first element and last element within the section element:
在下面的例子中，**：first of-type 和 ：last-of-type 适用于截面元素中的第一个元素和最后一个元素**：

![image-20251212194347190](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212194347190.png)

:nth-of-type(n) allows you to select a specific element within its parent based on its position among siblings of the same type. For instance, in the HTML below, :nth-of-type(2) targets the second element in the container:
**：nth-of-type（n） 允许你根据其在同类型兄弟元素中的位置选择其父元素中的某个元素**。

例如，在下面的 HTML 中，：nth-of-type（2） 针对容器中的第二个元素：

![image-20251212194704106](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212194704106.png)

```CSS
<link rel="stylesheet" href="styles.css" />

<div class="container">
  <p>First paragraph</p>
  <p>Second paragraph</p>
  <p>Third paragraph</p>
  <p>First paragraph</p>
  <p>Second paragraph</p>
  <p>Third paragraph</p>
</div>

p:nth-of-type(5) {
  color: red;
  font-weight: bold;
}
```

:only-of-type selects an element if it's the only one of its type within its parent. This can be useful for emphasizing single items or ensuring that they are styled differently when they’re not part of a group.
**：only-of-type 选择一个元素，前提是该元素是其父中唯一该类型的元素**。

**这有助于突出单个单品，或确保它们在不属于某个组合时以不同的风格呈现**。

In the example below, there are two div elements with one having a single element. The CSS only applies to the first container:
在下面的例子中，有两个 div 元素，其中一个只有一个元素。CSS 仅适用于第一个容器：

![image-20251212195029211](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212195029211.png)

### 6、函数伪类有哪些例子？

Functional pseudo-classes allow you to select elements based on more complex conditions or relationships. Unlike regular pseudo-classes which target elements based on a state, for example, :hover, :focus, functional pseudo-classes accept arguments within parentheses, hence the name "functional pseudo-classes".
**函数伪类允许你基于更复杂的条件或关系选择元素**。

**与基于状态（例如 ：hover、：focus）定位元素的常规伪类不同，函数式伪类接受括号内的参数，因此得名“函数伪类”**。

Examples of functional pseudo-classes are:
函数伪类的例子包括：

- :is()
- :where()
- :has()
- :not()

Let's take a deeper look at each of these functional pseudo-classes with examples.
让我们通过示例深入探讨这些函数伪类。

The :is() pseudo-class is useful when you want to style a group of elements that share some, but not all, characteristics. For example, you might want to style different types of buttons on your website, including button elements, links styled as buttons, and input elements with types submit and reset. Here's an example representing that. Without the :is() function, you would have to write a complex selector like this:
**当你想为一组元素设置共享部分特征但非全部特征时**，**：is（） 伪类非常有用**。

**例如，你可能想为网站上不同类型的按钮进行样式，包括按钮button元素、以按钮样式为样式的链接，以及带有提交submit和重置reset的输入input元素**。

这里有一个例子。没有 ：is（） 函数，你得写一个复杂的选择器，比如这样：

```HTML
<link rel="stylesheet" href="styles.css" />
<button>Example Button</button>
<a href="#" class="button">Link styled like a button</a>
<input type="submit" value="Submit" />
<input type="reset" value="Reset" />
```

![image-20251212201217787](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212201217787.png)

```CSS
button,
a.button,
input[type='submit'],
input[type='reset'] {
  background-color: darkblue;
  color: white;
  border: 1px solid darkblue;
  padding: 10px 20px;
  text-decoration: none;
  border-radius: 5px;
  cursor: pointer;
  display: inline-block;
  margin: 5px;
  font-size: 16px;
  text-align: center;
}

button:hover,
a.button:hover,
input[type='submit']:hover,
input[type='reset']:hover {
  background-color: blue;
  border-color: blue;
}
```

With the :is() function, you can write a more compact and understandable selector like this:
使用 ：is（） 函数，你可以写一个更简洁易懂的选择器，比如这样：

用:is()函数，是一样的效果，代码更加清晰

![image-20251212201308572](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212201308572.png)

The :where() pseudo-class functions similarly to :is(), but it doesn't increase the specificity of your selectors. This makes it ideal for applying styles without affecting the specificity of other rules.
**：where（） 伪类的功能类似于 ：is（）， 但不会增加选择器的特异性**。

这使得**它非常适合应用风格而不影响其他规则的具体性**。

For example, you can use the :where() function to apply zero margin and padding to heading elements. This ensures that the reset won't interfere with more specific styles you might apply later. Here's an example for that:
**例如，你可以使用 ：where（） 函数对标题元素应用margin零边距和padding填充** 。

**这样可以确保重置不会干扰你以后可能应用的更具体风格**。举个例子：

![image-20251212202221810](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212202221810.png)

Styling a parent element based on its children's states was previously challenging until the :has() pseudo-class was introduced. It allows you to apply styles to a parent element based on the presence or state of its child elements.
**基于子状态样式化父元素以前很有挑战性，直到 ：has（） 伪类被引入**。

它允许你根据父元素的存在或状态对其样式应用。

For example, the CSS below will only apply to any article element that has an h2 in it:
例如，下面的 CSS 仅适用于包含 h2 的文章article元素：

![image-20251212202423486](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212202423486.png)

```CSS
article:has(h2) {
  border: 2px solid hotpink;
}
```

The :not() pseudo-class is ideal for situations where you want to apply styles to a group of elements, excluding one or more specific exceptions. In the CSS below, any button that is not a primary button will have a grey background:
：not（） 伪类非常适合想对一组元素应用样式的情况，排除一个或多个特定例外。在下面的 CSS 中，任何非主按钮的按钮都会显示灰色背景：

```CSS
button {
  padding: 10px 20px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  border: none;
  color: white;
}

button.primary {
  background-color: deepskyblue;
}

button:not(.primary) {
  background-color: grey;
}
```

![image-20251212202649633](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212202649633.png)

### 7、什么是伪元素，它们是如何工作的？ Pseudo-elements

One of the most interesting aspects of CSS is the use of pseudo-elements. In this context, "pseudo" means "not real", so pseudo-elements are virtual or synthetic elements that don't directly match any actual HTML elements. They allow you to style specific parts of an element or insert content without adding extra HTML.
**CSS 最有趣的方面之一是伪元素的使用**。

**在这里，“伪元素”意味着“非真实”，所以伪元素是指与任何实际 HTML 元素不直接匹配的虚拟或合成元素**。

**它们允许你为元素的特定部分做样式，或者插入内容，而无需添加额外的 HTML**。

To apply a pseudo-element, attach it to the original element's selector using a double colon (::). Note that the selector can be any type, such as a class or ID selector. Here's what the basic syntax of pseudo-elements looks like:
**要应用伪元素，使用双冒号（：：） 将其附加到原始元素的选择器上**。

注意，选择器可以是任何类型，比如类选择器或 ID 选择器。伪元素的基本语法如下：

```css
selector::pseudo-element {
  property: value;
}
```

This double colon is what distinguishes pseudo-elements from pseudo-classes, which use a single colon.
**这种双冒号是伪元素与伪类的区别**，**后者使用单一冒号**。

Pseudo-elements allow you to style specific parts of an element's content or insert content before or after it, but they cannot exist independently. The element to which a pseudo-element is attached is called its originating element.
**伪元素允许你为元素内容的特定部分进行样式**，**或在它之前或之后插入内容，但它们不能独立存在**。

**伪元素所附着的元素称为其起始元素**。起始元素originating element

Let's start by looking at examples for the ::before and ::after pseudo-elements. As their names suggest, ::before lets you insert content just before the element's content while ::after lets you insert content after it.
**让我们先看看：：before 和 ：：after 的伪元素示例**。

顾名思义，**：：before 允许你在元素内容之前插入内容**，**而 ：：after 则允许你在元素内容之后插入内容**。

Here is an example of a button element. In the CSS, we will use absolute positioning and the ::before pseudo-element to add a star before the button's Learn More text. You will learn more about absolute positioning in future lessons.
**这里有一个按钮元素的示例**。

**在 CSS 中，我们将使用绝对定位和 ：：before 伪元素，在按钮的 “了解更多” 文本前添加一个星号**。

你将在未来的课程中学到更多关于absolute positioning绝对站位的知识。

![image-20251212204013338](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212204013338.png)

The content property is used to represent the content you wish to add before the button text. In this example, we are adding a star. You'll notice that you can not only insert content but also style it. Here's an example of the ::after pseudo-element with the same button:
**content内容属性用于表示你想在按钮文本之前添加的内容。**

**在这个例子中，我们添加了一颗星**。

**你会发现，不仅可以插入内容，还能进行风格化**。

这里有一个：：after 伪元素的例子，按钮相同：

![image-20251212204253477](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212204253477.png)

```CSS
.cta-button {
  background-color: orange;
  border: none;
  padding: 10px 30px;
  cursor: pointer;
  position: relative;
}

.cta-button::after {
  content: '➡️';
  position: absolute;
  right: 5px;
  bottom: 6px;
  font-size: 1.125rem;
  transition: transform 0.3s ease;
}

.cta-button:hover::after {
  transform: translateX(150px);
}
```

In the ::after pseudo-element, the transition property is used to animate changes over 0.3 seconds with an easing effect, creating a smooth and gradual transformation rather than a sudden one. You will learn more about the transition property in future lessons.
**在 ：：after 伪元素中， 过渡transition属性用于在 0.3 秒内动画变化，并有缓和效果，创造平滑渐进的变换，而非突然变换**。

你将在未来的课程中学到更多关于过渡性质的内容。

![image-20251212204726461](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212204726461.png)

With transform: translateX(2px) in the hover state, the content gets pushed to the right by 2px any time the user hovers on the button. The transition property in the ::after itself ensures the process takes 0.3s.
**在悬停状态下，transform： translateX（150px） 会让用户在按钮上时，内容会被 150px 推向右侧。**

**：：after 中的转换性质确保过程耗时 0.3 秒 。**

That's what the transform property does – it allows you to rotate, skew, scale, or translate an element in a particular direction. You will learn more about that in future lessons.
**这就是变换属性的作用——它允许你旋转、倾斜、缩放或将元素按特定方向平移**。

你将在未来的课程中学到更多。

In the next example, we will look at the ::first-letter pseudo-element. The ::first-letter pseudo-element targets the first letter of an element's content, allowing you to style it. Here's an example of some paragraph text. If we want to style the first letter, we can use the ::first-letter pseudo-element like this:
在下一个例子中，我们将看**::first-letter伪元素--首字母伪元素。**

**首字母伪元素针对元素内容的首字母**，**允许你对其进行样式**。

**这里有一个段落文本的示例**。**如果我们想为第一个字母做样式**，**可以用 ：：第一个字母的伪元素**，像这样：

![image-20251212205022194](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212205022194.png)

In the last example, we will look at the ::marker pseudo-element, which lets you select the marker, bullet or numbering of list items for styling. The ::marker pseudo-element offers a way to enhance your website's brand identity by customizing list markers to match your color scheme.
**在最后一个例子中，我们将介绍：：marker 伪元素**，**它允许你选择列表项的标记、项目符号或编号以进行样式化**。

**：：marker 伪元素通过定制列表标记以匹配你的配色方案，增强了你网站的品牌形象**。

Here's an example of an unordered list and an ordered list. To change the list item's marker color and size, you can use the ::marker pseudo-element like this:
**这里有一个无序列表和有序列表的例子。**

**要更改列表项的标记颜色和大小，可以使用 ：：marker 伪元素，如下**：

![image-20251212205250836](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212205250836.png)

In this lesson, we have covered only a few pseudo-elements. But there are many more like the ::placeholder, ::spelling-error and ::selection that I encourage you to explore on your own.
在本课中，我们只涵盖了几个伪元素。**但还有许多类似：：placeholder、：：spelling-error和 ：：selection 这样的**，我鼓励你自己去探索。

## 二、实践

### 1、※Design a Greeting Card设计贺卡※

![image-20251213123935029](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251213123935029.png)

The transform property can transform the element look. For example, giving it a value of scale(0.9) would make the element 10% smaller.
 **transform property变换属性可以变换元素的外观**。

**例如，给它一个比例（0.9） 的值会让元素小 10%**。

```css
p {
  transform: scale(0.9);
}
```

```CSS
.card:hover {
  background-color: khaki;
  transform:scale(1.1);
}
```

When the a elements are hovered, the color of the background makes a transition to a different color. You can regulate how that transition happens with the transition property:
**当元素悬停时，背景颜色会过渡到另一种颜色**。**你可以用过渡性质来调节这种转变的发生方式**：

```CSS
a {
  transition: color 1s linear;
}
```

The values that the transition property accepts are, in order, the property that the transition is applied to, the duration of the transition, and then the timing.
transition property过渡性质接受的值**依次是应用转移的属性（如例子中的color）、过渡持续时间（1s），然后是时间**。

If there are multiple properties that have a transition, you can write the values for each separated by a comma:
如果有多个属性带有过渡，你可以用逗号分隔每个属性的值：

```css
p {
  transition: property1 0.1s, property2 0.6s linear;
}
```

If a value is omitted, like the timing for the first property, a default value is applied.
**如果省略了某个值，比如第一个属性的时序，则应用默认值**。

```
h1::before{
  content:"🥳 ";
}
```

Another value that can be used for the transform property is skewX, this function skews the element horizontally.
**另一个可用于变换性质的值是 skewX**，**该函数使元素水平偏斜**。

```CSS
div {
  transform: skewX(7deg);
}
```

As last thing to complete this project, add a display property set to none to the section selector.
完成这个项目的最后一步，是在部分选择器中添加一个设置为无的显示属性。

After that, create a section:target selector, and add there a display property set to block so that the section elements are visible only when the links are clicked.
之后，创建一个 section：target 选择器，并添加一个设置为 block 的显示属性，这样只有点击链接时才能看到 section 元素。

```CSS
section {
  margin: 20px auto;
  max-width: 600px;
  background-color: whitesmoke;
  padding: 20px;
  border-radius: 10px;
  display:none;
}
section:target{
  display:block;
}
```

### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Greeting Card</title>
    <link href="styles.css" rel="stylesheet">
  </head>
  <body>
    <div class="card" id="greeting-card">
      <h1>Happy Birthday!</h1>

      <p class="message">
        Wishing you all the happiness and joy on your special day!
      </p>

      <div class="card-links">
        <a href="#send" class="send-link">Send Card</a>
        <a href="#share" class="share-link">Share on Social Media</a>
      </div>
  	</div>

  <section id="send">
    <h2>Sending your card...</h2>
    <p>Card successfully sent to your recipient!</p>
  </section>

  <section id="share">
    <h2>Sharing your card...</h2>
    <p>Your card was shared on social media!</p>
  </section>

  </body>
</html>

```

### （2）CSS

```CSS
body {
  font-family: Arial, sans-serif;
  padding: 40px;
  text-align: center;
  background-color: brown;
}

.card {
  background-color: white;
  max-width: 400px;
  padding: 40px;
  margin: 0 auto;
  border-radius: 10px;
  box-shadow: 0 4px 8px gray;
  transition: transform 0.3s, background-color 0.3s ease
}

.card:hover {
  background-color: khaki;
  transform: scale(1.1);
}

h1::before {
  content: "🥳 ";
}

h1::after {
  content: " 🥳";
}

.message {
  font-size: 1.2em;
  margin-bottom: 20px;
}

.card-links {
  margin-top: 20px;
  display: flex;
  justify-content: space-around;
}

.card-links a {
  text-decoration: none;
  font-size: 1em;
  padding: 10px 20px;
  border-radius: 5px;
  color: white;
  background-color: midnightblue;
  transition: background-color 0.3s ease;
}

.card-links a:hover {
  background-color: orangered;
}

.card-links a:active {
  background-color: midnightblue;
}

.card-links a:focus {
  outline: 2px solid yellow;
}

.card-links a:visited {
  color: crimson;
}


section {
  margin: 20px auto;
  max-width: 600px;
  background-color: whitesmoke;
  padding: 20px;
  border-radius: 10px;
  display:none;
}
section:target{
  display:block;
}

section:hover{
  transform: skewX(10deg);
}

```

![image-20251213135710416](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251213135710416.png)

### 2、※Design a Parent Teacher Conferrence Form※

![image-20251217160631275](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251217160631275.png)

To make the legend text more prominent, you need to style it.
要让说明文字更突出，你需要做样式。

Select the fieldset legend element. Set its font-size to 1.3rem and its font-weight to 600.
选择字段集图例元素。将字体大小设置为 1.3rem， 字体粗大设置为 600。

font-weight controls the boldness of text.
字体粗细控制文本的粗体度。

Common values of font-weight are:
常见的字体粗细值有：

normal → Regular weight (default)
普通  → 普通重量（默认）
bold → Bold text
加粗 →加粗文字
lighter → Lighter than the parent element
比母元素更轻 →
bolder → Bolder than the parent element
更大胆 →比母元素更大胆
Numeric values like:   数值如下：
100 (thin)  100（瘦）
400 (normal)  400（正常）
700 (bold)  700（加粗）
900 (extra bold)
900（加粗）

```CSS
fieldset legend{
  font-size:1.3rem;
  font-weight:600;
}
label:not(.contact-method){
  display:block;
  margin:10px 0;
}
input:not(.contact-method-radio-btn),textarea{
  background-color:#ffffff1a;
  width:95%;
  border:1px solid gray;
  border-radius:5px;
  padding:10px;
}
input,input::placeholder,textarea{
  color:whitesmoke;
}

```

### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Parent Teacher Conference Form</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
  <main class="container">
    <h1 class="title center">Parent Teacher Conference Form</h1>
    <p class="description center">Please fill out the form below to help schedule your parent-teacher conference.</p>

     <form>
        <fieldset>
          <legend>Student Information</legend>
          <label for="student-name">Full Name: </label>
          <input
            type="text"
            name="student-name"
            id="student-name"
            required
            placeholder="E.g., Jane Doe"
          />

          <label for="grade">Student Grade: </label>
          <input
            type="number"
            name="grade"
            id="grade"
            required
            placeholder="E.g., 4"
          />
        </fieldset>
        
        <fieldset>
          <legend>Parent/Guardian Information</legend>
          <label for="parent-name">Parent/Guardian Information: </label>
          <input
            type="text"
            name="parent-name"
            id="parent-name"
            required
            placeholder="E.g., Nancy Doe"
          />
        </fieldset>

        <fieldset>
          <legend>Preferred Contact Method</legend>
          <label class="contact-method" for="email">Email: </label>
          <input
            id="email"
            class="contact-method-radio-btn"
            type="radio"
            name="contact-method"
            value="email"
            checked
          />

          <label class="contact-method" for="phone">Phone: </label>
          <input
            id="phone"
            class="contact-method-radio-btn"
            type="radio"
            name="contact-method"
            value="phone"
          />
        </fieldset>

        <fieldset>
          <legend>Additional Notes</legend>
          <label for="notes"
            >Any specific concerns or topics you'd like to discuss?</label
          >
          <textarea id="notes" name="notes" rows="4" cols="50"></textarea>
        </fieldset>

        <button class="submit-btn" type="submit">Submit Form</button>
      </form>
  </main>
  </body>
</html>
```



### （2）CSS（重点）

```CSS
body {
  background-color: MidnightBlue;
  color: whitesmoke;
}

.container {
    background-color: #ffffff1a;
    width: 80%;
    max-width: 600px;
    border-radius: 10px;
    margin: 20px auto;
    padding: 10px 20px;
    box-shadow: 0 5px 15px black;  
}

.center {
  text-align: center;
}

.description {
  font-size: 1.2rem;
}

fieldset {
  border: 1px solid gray;
  border-radius: 5px;
  margin: 20px 0;
  padding: 20px;
}

fieldset legend {
  font-size: 1.3rem;
  font-weight: 600;
}

label {
  font-size: 1.2rem;
}

label:not(.contact-method) {
  display: block;
  margin: 10px 0;
}

input:not(.contact-method-radio-btn),
textarea {
  background-color: #ffffff1a;
  width: 95%;
  border: 1px solid gray;
  border-radius: 5px;
  padding: 10px;
}

input,
input::placeholder,
textarea {
  color: whitesmoke;
}


.contact-method-radio-btn {
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 2px solid gray;
  vertical-align: bottom;
}

.contact-method-radio-btn::before {
  display: block;
  content: " ";
  width: 10px;
  height: 10px;
  border-radius: 50%;
  transform: translate(3px, 3px) scale(0);
  transition: all 0.3s ease-in;
}

.contact-method-radio-btn:checked::before {
  transform: translate(3px, 3px) scale(1);
  background-color: lightgreen;
}

.submit-btn {
  cursor: pointer;
  background-color: royalblue;
  color: whitesmoke;
  border: none;
  border-radius: 6px;
  padding: 12px 20px;
  font-size: 1.1rem;
  display: block;
  margin: auto;
}

.submit-btn:hover{
  background-color:midnightblue;
}

```



### 3、※Bulid a Job Application Form 制作一份求职申请表※

### （1）HTML

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Job Application Form</title>
    <link href="styles.css" rel="stylesheet">
</head>
<body>
    <div class="container">
        <form>
            <label for="name">Name</label>
            <input type="text" name="full-name" id="name">
            
            <label for="email">Email</label>
            <input type="email"name="email"id="email">
            
            <select id="position">
                <option>工程职员</option>
                <option>后勤职员</option>
                <option>财务职员</option>
                <option>技术职员</option>
            </select>
            <fieldset class="radio-group" >
                <input type="radio"id="full-time" name="availability"value="full-time" >
                <label for="full-time">Full-Time</label>

                <input type="radio"id="part-time"name="availability"value="part-time">
                <label for="part-time">Part-Time</label>
                <textarea id="message">

                </textarea>
            </fieldset>
            <button type="submit">submit</button>
        </form>
    </div>
</body>
</html>
```

### （2）CSS

```
input:focus,
textarea:focus{
  border-color:yellow;
  outline: none;
}
input:invalid,
select:invalid,
textarea:invalid{
  border-color:red;
}

input:valid,
select:valid,
textarea:valid{
  border-color:green;
}
button:hover{
  background-color:pink;
}

.radio-group input[type="radio"]:checked{
  border-color:red;
  background-color:black;
  box-shadow: 0 0 5px rgba(74, 144, 226, 0.5)
}
.radio-group input[type="radio"]:checked + label {
    color: #4a90e2;
    background-color: #e6f2ff; /* 浅蓝色背景 */
    padding: 5px 10px;
    border-radius: 4px;
}

input:first-of-type{
  background-color:pink;
}
```

### （3）CSS美化

![image-20251213152324452](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251213152324452.png)

```CSS
/* 基础重置和字体设置 */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    color: #333;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
}

.container {
    max-width: 600px;
    margin: 40px auto;
    background: white;
    padding: 40px;
    border-radius: 15px;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
}

/* 表单样式 */
form {
    display: flex;
    flex-direction: column;
    gap: 20px;
}

label {
    font-weight: 600;
    color: #2c3e50;
    margin-bottom: 5px;
    font-size: 14px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

/* 输入框、下拉框和文本域基础样式 */
input, select, textarea {
    width: 100%;
    padding: 12px 15px;
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    font-size: 16px;
    transition: all 0.3s ease;
    background-color: #f8f9fa;
    color: #333;
}

/* 焦点状态 */
input:focus,
select:focus,
textarea:focus {
    border-color: #667eea;
    background-color: white;
    outline: none;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
    transform: translateY(-1px);
}

/* 验证状态 */
input:invalid,
select:invalid,
textarea:invalid {
    border-color: #e74c3c;
    background-color: #ffeaea;
}

input:valid,
select:valid,
textarea:valid {
    border-color: #2ecc71;
    background-color: #eaffea;
}

/* 单选按钮组样式 */
fieldset.radio-group {
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    padding: 20px;
    margin: 10px 0;
    background: #f8f9fa;
}

.radio-group {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
    align-items: center;
}

/* 自定义单选按钮样式 */
.radio-group input[type="radio"] {
    display: none; /* 隐藏原始单选按钮 */
}

.radio-group label {
    position: relative;
    padding: 12px 25px;
    border: 2px solid #ddd;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
    font-weight: normal;
    text-transform: none;
    letter-spacing: normal;
    background: white;
    margin: 0;
    flex: 1;
    min-width: 120px;
    text-align: center;
    color: #666;
}

/* 单选按钮选中时的标签样式 */
.radio-group input[type="radio"]:checked + label {
    color: white;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    border-color: #667eea;
    box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
    transform: translateY(-2px);
    font-weight: 600;
}

/* 第一个输入框的特殊样式 */
input:first-of-type {
    background-color: rgba(255, 182, 193, 0.1);
    border-left: 4px solid pink;
}

/* 按钮样式 */
button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 15px 30px;
    font-size: 18px;
    font-weight: 600;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-top: 20px;
}

button:hover {
    background: linear-gradient(135deg, #764ba2 0%, #667eea 100%);
    transform: translateY(-2px);
    box-shadow: 0 7px 20px rgba(102, 126, 234, 0.3);
}

button:active {
    transform: translateY(0);
}

/* 下拉框美化 */
select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23667eea' d='M10.293 3.293L6 7.586 1.707 3.293A1 1 0 00.293 4.707l5 5a1 1 0 001.414 0l5-5a1 1 0 10-1.414-1.414z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 15px center;
    background-size: 12px;
    appearance: none;
    -webkit-appearance: none;
    -moz-appearance: none;
    padding-right: 40px;
}

/* 文本域特定样式 */
textarea {
    min-height: 150px;
    resize: vertical;
    font-family: inherit;
    line-height: 1.5;
}

/* 响应式设计 */
@media (max-width: 768px) {
    .container {
        margin: 20px auto;
        padding: 25px;
    }
    
    .radio-group {
        flex-direction: column;
        align-items: stretch;
    }
    
    .radio-group label {
        min-width: auto;
    }
}

/* 表单元素悬停效果 */
input:hover, select:hover, textarea:hover {
    border-color: #bbb;
}
```

