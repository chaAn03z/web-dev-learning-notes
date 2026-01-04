# 测试16 CSS Grid

## 一、Review

### 1、CSS Grid Basics CSS 网格基础

- **Definition**: CSS Grid is a two-dimensional layout system used to create complex layouts in web pages. Grids will have rows and columns with gaps between them. To define a grid layout, you would set the display property to grid.
  **定义** ：CSS 网格是一种用于创建网页复杂布局的二维布局系统。网格之间会有行和列之间有空隙。要定义网格布局，你要把显示属性设置为网格 。

```
.container {
  display: grid;
}
```

- **The fr (Fractional) Unit**: This unit represents a fraction of the space within the grid container. You can use the fr unit to create flexible grids.
  **fr（分数）单位** ：该单位代表网格容器内空间的一部分。你可以用 FR 单元来创建灵活的网格。
- **Creating Gaps Between Tracks**: There are three ways to create gaps between tracks in CSS grid. You can use the column-gap property to create gaps between columns. You can use the row-gap property to create gaps between rows. Or you can use the gap shorthand property to create gaps between both rows and columns.
  在 CSS 网格**中创建轨道间隙** ：在 CSS 网格中创建轨道间隙有三种方法。你可以利用列间隙属性来在列之间创建间隙。你可以利用行间隔特性来在行之间制造间隙。或者你可以利用间隙速记特性，在行和列之间制造空隙。
- **grid-template-columns**: This is used to set lines names and sizing for the grid track columns.
  **网格模板列：** 用于设置网格轨道列的线名和大小。

```css
.container {
  display: grid;
  width: 100%;
  grid-template-columns: 30px 1fr;
}
```

- **grid-template-rows**: This is used to set lines names and sizing for the grid track rows.
  **网格模板行：** 用于设置网格轨道行的线名和大小。
- **grid-auto-flow**: This determines how auto-placed items fit in the grid.
  **网格自动流 **：这决定了自动放置物品在网格中的定位。

```css
.container {
  display: grid;
  width: 100%;
  grid-auto-flow: column;
}
```

- **grid-auto-columns**: This is used to set the size for columns created implicitly.
  **网格自动列 **：用于设置隐式创建的列的大小。

```css
.container {
  display: grid;
  width: 100%;
  grid-auto-columns: auto;
}
```

- **place-items**: This is used to align items for both block and inline directions.
  **place-items**：用于对方块和内联方向的对齐。
- **align-items**: This is used to set the alignment for the items in a grid container.
  **对齐物品 **：用于设置网格容器中物品的对齐。
- **repeat() Function**: This function is used to repeat sections in the track listing. Instead of writing grid-template-columns: 1fr 1fr 1fr; you can use the repeat() function instead.
  **repeat（） 功能** ：该功能用于重复曲目列表中的某些部分。你可以不用写作 grid-template-columns: 1fr 1fr 1fr; ，而是用 repeat（） 函数。

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
    =grid-template-columns:1fr 1fr 1fr;
}
```

- **Explicit Grid**: You can specify the number of lines or tracks using the grid-template-columns or grid-template-rows properties.
  **显式网格** ：您可以使用 grid-template-columns 或 grid-template-rows 属性来指定线路或轨道的数量。
- **Implicit Grid**: When items are placed outside of the grid, then rows and columns are automatically created for those outside elements.
  **隐式网格** ：当物品放置在网格外时，自动为这些外部元素创建行和列。
- **minmax() Function**: This function is used to set the minimum and maximum sizes for a track.
  **minmax（） 函数** ：该函数用于设置轨道的最小和最大大小。

```css
.container {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: minmax(150px, auto);
}
```

- **Line-based Placement**: All grids have lines. To specify where the item begins on a line, you can use the grid-column-start and grid-row-start properties. To specify where the item ends on the line, you can use the grid-column-end and grid-row-end properties. You can also choose to use the grid-column or grid-row shorthand properties instead.
  **基于线的布局** ：所有网格都有线。要指定条目在一行中的起始位置，可以使用网格-列-起始和网格-行-起始属性。要指定该项目在行中的终点，可以使用网格-列-端和网格-行-端属性。你也可以选择使用网格-列或网格-行的简写属性。

Here is an example of using the grid-column property to make an element stretch across all columns.
这里有一个使用网格-列性质使元素横跨所有列的示例。

```css
.element {
  grid-column: 1 / -1;
}
```

- **grid-template-areas**: The property is used to provide a name for the items you are going to position on the grid.
  **网格模板-区域 **：该属性用于为你将在网格上放置的物品命名。

```html
<div class="container">
  <div class="header">Header</div>
  <div class="sidebar">Sidebar</div>
  <div class="main">Main Content</div>
  <div class="footer">Footer</div>
</div>
```

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr; 
  grid-template-rows: auto 1fr auto; 
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer"; 
  gap: 20px; 
}

.header {
  grid-area: header; 
  background-color: #4CAF50;
  padding: 10px;
  color: white;
}

.sidebar {
  grid-area: sidebar;
  background-color: #f4f4f4;
  padding: 10px;
}

.main {
  grid-area: main; 
  background-color: #e0e0e0;
  padding: 10px;
}

.footer {
  grid-area: footer; 
  background-color: #4CAF50;
  padding: 10px;
  color: white;
}
```

### 2、Debugging CSS 调试 CSS

- **DevTools (Developer Tools)**: DevTools allow you to inspect and modify your CSS in real-time. The Styles pane shows all the CSS rules applied to the selected element, including inherited styles. You can toggle individual properties on and off, edit values, and even add new rules directly in the browser. This immediate feedback is incredibly useful for experimenting with different styles without modifying your source code.
  **DevTools（开发者工具）：** 开发工具允许你实时检查和修改 CSS。样式面板显示了所有应用于所选元素的 CSS 规则，包括继承的样式。你可以在浏览器中直接开关单个属性，编辑数值，甚至添加新规则。这种即时反馈对于尝试不同风格非常有帮助，无需修改源代码。
- **CSS Validators**: Validators are used to check your CSS against the official specifications and reports any errors or warnings. A popular validator you can use is the W3C CSS Validator.
  **CSS 验证器** ：验证器用于将你的 CSS 与官方规范对照，并报告任何错误或警告。你可以使用的一个常用验证器是 W3C CSS 验证器。
- **Debugging Responsive Designs**: The DevTools has an option to allow you to simulate how your site looks on various screen sizes and devices. This can help you identify breakpoint issues or styles that don't scale well across different viewport sizes.
  **调试响应式设计** ：DevTools 提供了一个选项，可以让你模拟网站在不同屏幕尺寸和设备上的外观。这有助于你识别断点问题或在不同视口大小下不适合扩展的样式。

## 二、Test

### 1、CSS Grid Quiz CSS 网格测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What is CSS Grid? 什么是 CSS 网格？

  A method used for tiling images.
  一种用于图像平铺的方法。

  A way to display outlines around HTML elements.
  一种在 HTML 元素周围显示轮廓的方法。

  A two-dimensional layout for HTML documents.
  HTML 文档的二维布局。

  Correct! 正确！

  A method used for displaying tables on a website.
  一种用于在网站上展示表格的方法。

- 2.

  Which of the following is the correct way to create a grid container?
  以下哪种方法是创建网格容器的正确方法？

  `grid-template: set;`

  `display: grid;`

  Correct! 正确！

  `display: grid-area;`

  `grid: grid-template;`

- 3.

  What does the `grid-template-columns` property do?
  `网格-模板-列属性`是做什么的？

  Defines two columns and three rows for a grid container.
  定义网格容器的两列三行。

  Defines the number of columns in a grid layout.
  定义网格布局中的列数。

  Correct! 正确！

  Creates a two column grid layout container.
  创建一个两列网格布局容器。

  Sets all columns for the grid layout to a fixed length.
  将网格布局中的所有列设置为固定长度。

- 4.

  What does the `grid-template-rows` property do?
  `grid-template-rows` 属性是做什么的？

  Creates a template for creating new grid rows.
  创建一个模板用于创建新的网格行。

  Incorrect. 不對。

  Specifies a grid item's size and location in a grid layout.
  指定网格物品的大小和在网格布局中的位置。

  Specifies the number and height for each row in a grid layout.
  指定网格布局中每一行的数量和高度。

  Correct! 正确！

  Specifies a default row size in the grid container.
  指定网格容器中的默认行大小。

- 5.

  What does the `minmax()` function do?
  `minmax（）` 函数是做什么的？

  Returns the average of the two inputs.
  返回两个输入的平均值。

  Sets the minimum and maximum sizes for a track.
  设定轨道的最小和最大尺寸。

  Correct! 正确！

  Sets the minimal size of the element for browser working in full-screen mode.
  设置全屏模式下浏览器工作的最小元素大小。

  Toggles between the first and second value, depending on available space.
  根据可用空间在第一个和第二个值之间切换。

- 6.

  What is the shorthand for the `column-gap` and `row-gap` properties?
  列`间隙`和`行间隙`属性的简写是什么？

  `gutters`

  `gap-column-row`

  `gap`

  Correct! 正确！

  `grid-gap`

- 7.

  What is the difference between an implicit and explicit grid?
  隐式网格和显式网格有什么区别？

  Implicit grids use the `grid-template-columns` or `grid-template-rows` properties to create columns while rows and columns are automatically created in explicit grids.
  隐式网格使用`网格-模板-列`或`网格-模板-行`属性来创建列，而行和列则在显式网格中自动生成。

  Explicit grids use the `grid-template-columns` property while implicit grids use the `grid-template-rows` property.
  显式网格使用`网格-模板-列`属性，而隐式网格使用`网格模板-行`属性。

  Implicit grids use the `grid-template-columns` property while explicit grids use the `grid-template-rows` property.
  隐式网格使用`网格-模板-列`属性，而显式网格使用`网格-模板-行`属性。

  Explicit grids use the `grid-template-columns` or `grid-template-rows` properties to create columns while rows and columns are automatically created in implicit grids.
  显式网格使用`网格-模板-列`或`网格-模板-行`属性来创建列，而行和列则自动生成在隐式网格中。

  Correct! 正确！

- 8.

  Which of the following units represents a fraction of the space within the grid container?
  以下哪个单元代表网格容器内空间的一小部分？

  `fr`

  Correct! 正确！

  `f`

  `frac`

  `fractional`

- 9.

  What are grid lines? 什么是网格线？

  Shorthand for rows and columns.
  行和列的简写。

  Lines along which grid columns and rows are created.
  沿着网格的列和行线条。

  Incorrect. 不對。

  Outlines of a grid element.
  网格元素的轮廓。

  Lines on which each of the grid items begin and end.
  网格条目起点和终点的线条。

  Correct! 正确！

- 10.

  What does the `grid-column` property do?
  `网格列`属性是做什么的？

  Sets two columns for a grid container.
  为网格容器设置两列。

  Tells the grid item on which grid line it should start and end at.
  告诉网格项目应该从哪条网格线开始并结束。

  Correct! 正确！

  Aligns text in the grid item vertically.
  将网格项目中的文本垂直对齐。

  Adds a new grid element as a child of the element it's applied to.
  添加一个新的网格元素作为该元素的子节点。

- 11.

  How do you create four columns of equal width?
  如何制作四列等宽的列？

  `grid-template-columns: repeat(1, 4);`

  `grid-template-columns: repeat(1fr, 4);`

  `grid-template-columns: repeat(4, 1fr);`

  Correct! 正确！

  `grid-template-columns: repeat(4);`

- 12.

  What does the `grid-template-areas` property do?
  `网格-模板-区域`属性是做什么的？

  It is used to provide a name for the items you are going to position on the grid.
  它用来为你将在网格上放置的物品命名。

  Correct! 正确！

  It is used to create gaps between tracks in the container.
  它用于在集装箱内的履带之间制造间隙。

  It is used to repeat sections in the track listing.
  它用于重复曲目列表中的某些部分。

  It is used to specify where the item begins on a line in the grid container.
  它用于指定物品在网格容器中某行的起始位置。

- 13.

  What does the `grid-auto-flow` property do?
  `网格自动流`性质是做什么的？

  Controls the order in which grid items are displayed.
  控制网格物品显示的顺序。

  Automatically adjusts the element to fit in the grid.
  它会自动调整元素以适应网格。

  Controls how auto-placed elements get inserted to the grid.
  控制自动放置元素如何插入到网格中。

  Correct! 正确！

  Adjusts the spacing between the grid elements.
  调整网格元素之间的间距。

- 14.

  Which of the following is the correct way to use the `grid-template-areas` property?
  以下哪种方式是使用`网格-模板-区域`属性的正确方式？

  

  `.container {  display: grid;  grid-template-columns: 200px 1fr;   grid-template-rows: auto 1fr auto;   grid-template-areas: set(    "header header"    "sidebar main"    "footer footer"   );  gap: 20px;  } `

  

  `.container {  display: grid;  grid-template-columns: 200px 1fr;   grid-template-rows: auto 1fr auto;   grid-template-areas: apply(    "header header"    "sidebar main"    "footer footer"   );  gap: 20px;  } `

  

  `.container {  display: grid;  grid-template-columns: 200px 1fr;   grid-template-rows: auto 1fr auto;   grid-template-areas:    "header header"    "sidebar main"    "footer footer";   gap: 20px;  } `

  Correct! 正确！

  

  `.container {  display: grid;  grid-template-columns: 200px 1fr;   grid-template-rows: auto 1fr auto;   grid-template-areas: set-areas;  gap: 20px;  } `

- 15.

  Which of the following is the correct way to work with the `grid-auto-flow` property?
  以下哪种方式是正确处理`网格-自动流`属性的方法？

  

  `.social-icons {  display: grid;  grid-template-columns: repeat(5, 1fr);  grid-auto-flow: set;  grid-auto-columns: 1fr; } `

  

  `.social-icons {  display: grid;  grid-template-columns: repeat(5, 1fr);  grid-auto-flow: allow;  grid-auto-columns: 1fr; } `

  

  `.social-icons {  display: grid;  grid-template-columns: repeat(5, 1fr);  grid-auto-flow: column;  grid-auto-columns: 1fr; } `

  Correct! 正确！

  

  `.social-icons {  display: grid;  grid-template-columns: repeat(5, 1fr);  grid-auto-flow: none;  grid-auto-columns: 1fr; } `

- 16.

  Which of the following is NOT a valid grid property?
  以下哪一项不是有效的网格属性？

  `grid-column`

  `grid-template-columns`

  `grid-set`

  Correct! 正确！

  `gap`

- 17.

  Which of these properties can be used to center items inside a grid element?
  这些属性中，哪些可以用来在网格元素内置中？

  `center-items`

  `align-items`

  Correct! 正确！

  `allow-items`

  `set-items`

- 18.

  Which of the following is a correct value to use with the `grid-auto-columns` property?
  以下哪一个值是正确的，适用于`网格-自动-列`属性？

  `grid-auto-columns: 1fr;`

  Correct! 正确！

  `grid-auto-columns: revert-grid;`

  `grid-auto-columns: set-content(20%);`

  `grid-auto-columns: unset-grid;`

- 19.

  What are grid tracks? 什么是网格轨道？

  Spaces between two adjacent grid lines.
  两条相邻网格线之间的空隙。

  Correct! 正确！

  Shorthand for rows and columns.
  行和列的简写。

  Lines along which you can animate movement of the grid items.
  沿着网格物体移动的线条。

  Lines on which each of the grid items begins and ends.
  每个网格物品起始和结束的线条。

- 20.

  Which of the following is the correct way to use the `minmax()` function?
  以下哪种方式是使用 `minmax（）` 函数的正确方式？

  

  `.container {  display: grid;  grid-template-columns: repeat(4, 1fr);  grid-auto-rows: minmax(150px, auto); } `

  Correct! 正确！

  

  `.container {  display: grid;  grid-template-columns: repeat(4, 1fr);  grid-auto-rows: minmax(apply); } `

  

  `.container {  display: grid;  grid-template-columns: repeat(4, 1fr);  grid-auto-rows: minmax(); } `

  

  `.container {  display: grid;  grid-template-columns: repeat(4, 1fr);  grid-auto-rows: minmax(set); } `

You have 18 out of 20 questions correct.
你20题中有18题答对。

## 三、认证

### 1、Build a Product Landing Page 构建产品登陆页

**A：action：**

- 当用户点击提交按钮时，表单数据会发送到这个action指向的URL
- 这是freeCodeCamp测试的要求

```
<form id="form" action="https://www.freecodecamp.org/email-submit">
```

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Product Landing Page</title>
    <link href="styles.css" rel="stylesheet">
  </head>

<body>
  <header id="header">
    <nav id="nav-bar">
      <a href="#video" class="nav-link">Video</a>
      <a href="#form" class="nav-link">Form</a>
      <a href="#submit" class="nav-link">Submit</a>
    </nav>
    <img id="header-img" src="https://www.bilibili.com" alt="blbl">
  </header>
    <video controls id="video" autoplay src="https://www.bilibili.com/video/example"></video>
    <form id="form" action="https://www.freecodecamp.org/email-submit" method="POST">
      <label for="name">Name:</label>
      <input type="text" id="name" name="name"placeholder="cccbbbaaa" required>
      <label for="email">Email:</label>
      <input type="email" id="email" name="email" placeholder="1123456@abc.com" required>
      <input type="submit" id="submit" value="Submit">
    </form>
    
</body>

</html>
```

#### （2）CSS

```CSS
#nav-bar{
  position: fixed;
  top: 0;             /* 距离顶部0像素 */
  left: 0;            /* 距离左侧0像素 */
  width: 100%;        /* 宽度100% */
  z-index: 1000;      /* 确保在最上层 */
  background: white;  /* 背景色，防止内容透出 */
  box-shadow: 0 2px 5px rgba(0,0,0,0.1); /* 添加阴影，增强视觉效果 */
}
@media only screen and (min-width:768px){
  *{
    font-size:1.2rem;
  }
}
form{
  display:flex;
  flex-wrap:wrap;
  justify-content: space-evenly; 
  align-items:center;
  
}

form > * {
      display: flex;
      justify-content: center;
      border-radius: 5px;
      margin:10px auto;
}
```

